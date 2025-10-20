# manga-translator-ui 技术与结构审计（中文）

更新时间：2025-10-20
分支：audit-manga-translator-ui-structure-stack-docs

本审计聚焦于仓库内的“桌面 UI”与其所依赖的翻译核心，目标是梳理项目结构与技术栈，给出可执行的改进建议与后续任务排期。


一、项目概览
- 项目名称：Manga Image Translator（含桌面 UI）。
- 功能定位：对漫画/图片中的文本进行检测、OCR、机器翻译、去字修复与重新排版渲染，支持批量/本地/WS/API 等多种模式。
- UI 形态：
  - desktop-ui：基于 CustomTkinter（Tkinter 增强）的跨平台桌面 UI（主推）。
  - desktop_qt_ui：基于 PyQt6 的备选桌面 UI（实验/备用）。
- 引擎核心：manga_translator Python 包，负责检测/OCR/翻译/渲染/修复等完整工作流，可被 CLI、WS/API、桌面 UI 直接复用。
- 包管理：纯 Python 项目，无 package.json；依赖清单见 requirements_cpu.txt / requirements_gpu.txt。


二、主要技术栈（按功能层分组）
1) 语言与运行时
- Python 3.10+（建议）

2) 桌面 UI 层
- CustomTkinter（Tkinter 的现代皮肤/组件库），Pillow（图像显示/处理），threading/asyncio（异步/并发），logging（日志），python-dotenv（.env 管理）
- 备选：PyQt6（desktop_qt_ui）

3) 引擎与模型层（manga_translator）
- PyTorch/torchvision/torchaudio
- ONNX Runtime 或 ONNX Runtime GPU
- Transformers、ctranslate2、sentencepiece、timm、safetensors 等
- OCR：manga-ocr、自带 PaddleOCR 集成（仓库下 manga_translator/ocr/paddle_ocr）
- 图像处理：opencv-python、scikit-image、albumentations、kornia、Shapely、pyclipper 等

4) 服务/通信
- websockets、FastAPI/Starlette + Uvicorn（WS/API 模式）

5) 打包与更新
- PyInstaller（manga-translator-{cpu,gpu}.spec）
- tufup（增量更新仓库 update_repository/）


三、项目结构（精简树与关键说明）
- .
  - desktop-ui/  主桌面 UI（CustomTkinter）
    - main.py        应用入口（区分 UI 与 worker 模式）
    - app.py         UI 主窗体与控制器（App、AppController）
    - components/    UI 组件：画布、属性面板、工具栏、OCR/翻译对话框等
    - services/      UI 服务层：配置、翻译、文件、状态、日志、历史、拖拽、快捷键、导出、OCR、流程等
      - __init__.py  ServiceContainer（依赖注入/生命周期）、init_services/get_* 便捷函数
      - config_service.py  JSON 配置与 .env 管理（翻译器所需密钥）
      - translation_service.py  调用核心引擎（manga_translator）的包装
      - state_manager.py  UI 状态机（订阅通知）
      - log_service.py    结构化日志与近期日志缓存、导出等
      - workflow_service.py  文本模板导出/导入、翻译写回等
      - 其他：async_service、progress_manager、drag_drop、i18n、render_parameter 等
    - editor_frame.py / canvas_frame_new.py   编辑器与画布逻辑
    - translation_worker.py  独立进程工作器（避免阻塞 UI）
    - ui_components.py  可折叠面板、Toast 等
    - prompts.json / translations_cn.json  提示与本地化资源
    - README.md
  - desktop_qt_ui/  备选 PyQt6 桌面 UI（结构与 services 思路与 desktop-ui 相近）
  - manga_translator/  翻译核心（可独立运行）
    - __main__.py     CLI 入口（python -m manga_translator ...）
    - config.py       Pydantic 配置模型（Render/Upscale/Translator/Detector/OCR 等）
    - manga_translator.py  主工作流（检测→OCR→翻译→渲染→修复→保存）
    - translators/    多家翻译器（openai、gemini、groq、youdao、baidu、sakura、自定义 openai 兼容等）
    - detection/、ocr/、inpainting/、rendering/、colorization/、upscaling/
    - mode/           ws（WebSocket 客户端/服务逻辑）、share（API）
    - utils/          通用工具（日志、并发、路径、版面、调试等）
  - models/           模型目录（运行时自动下载）
  - examples/         示例与配置样例（config-example.json）
  - requirements_cpu.txt / requirements_gpu.txt  依赖清单（CPU/GPU 区分）
  - manga-translator-{cpu,gpu}.spec / updater.spec  打包配置
  - build_packages.py  构建与产物入库（tufup 更新仓库）
  - download_models.py  按需拉取 PaddleOCR 模型
  - README.md / README_CN.md  项目使用文档
  - update_repository/  TUF 更新仓库（targets/metadata）
  - .env（本地）        各翻译器密钥/参数；由 UI 写入或手工创建


四、入口与路由/状态/服务设计
- 入口：
  - 桌面 UI：python desktop-ui/main.py
    - 默认启动 UI；当以 --run-as-worker 参数执行时进入 worker（translation_worker）模式。
  - CLI：python -m manga_translator local ...
  - WS/API：manga_translator/mode/ws.py、share.py

- 路由：非 Web 项目，无前端路由；UI 通过 AppController 管理多 View（MainView、EditorView）。

- 状态管理：
  - desktop-ui/services/state_manager.py 提供枚举化状态键、订阅通知、批量更新等；
  - ServiceContainer 在 init_services 中注册 log/state/config/progress/file/translation/ocr/shortcut/drag_drop 等服务，按“基础→后台重量级→UI线程延迟”三阶段初始化。

- 服务层：
  - config_service 管理 JSON 配置与 .env（翻译器密钥）；提供校验/补全。
  - translation_service/translation_worker 负责调用核心引擎，支持高质量批量/单文件两种策略，避免 UI 阻塞。
  - workflow_service 提供“翻译写回原文”“基于模板导出/导入”能力（含 MANGA_TEMPLATE_PATH、UI 选择模板等）。
  - log_service 统一日志落盘与最近日志缓存，可导出、清理、设置级别。


五、依赖与版本（重点库）
- 核心：
  - torch/torchvision/torchaudio（从官方/extra-index）
  - onnxruntime==1.20.1（CPU）/ onnxruntime-gpu==1.20.1（GPU）
  - transformers、timm、ctranslate2、sentencepiece、manga-ocr
  - opencv-python==4.12.0.88、scikit-image、albumentations、kornia、Shapely、pyclipper
- UI：
  - customtkinter、Pillow、PyQt6（备选）
- 通信：
  - websockets、httpx（CPU: 0.28.1 pinned；GPU: 未锁版本）、fastapi、starlette、uvicorn
- 其他：python-dotenv、loguru（核心日志）、rich、deepl、groq、open_clip_torch、xformers、tufup

潜在风险/注意点：
- httpx 版本锁定不一致（CPU 固定 0.28.1，GPU 未固定）→ 建议统一锁定版本，减少行为差异。
- xformers 与 torch 版本匹配敏感；UI 主入口已通过 XFORMERS_FORCE_DISABLE_TRITON 规避打包问题，但仍建议在发行流程中固定 torch/xformers 组合。
- pydantic 未锁主版本；当前代码风格兼容 v1，需确认 v2 行为变化（如迁移计划则需专门任务）。
- 同时依赖 google-generativeai 与 google-genai（CPU 文件）→ 可能重复/冗余，建议统一。
- git+https 源（pydensecrf）→ 构建环境需能访问 GitHub，CI 需缓存依赖。


六、本地运行与构建
1) 桌面 UI（CustomTkinter）
- 推荐环境：Python 3.10+，Windows/macOS/Linux
- 安装：
  - CPU 版：pip install -r requirements_cpu.txt
  - GPU 版：pip install -r requirements_gpu.txt（先按 https://pytorch.org/get-started/locally/ 安装匹配 CUDA 的 torch）
- 启动：
  - python desktop-ui/main.py
- 首次运行：模型会按需下载至 ./models；在 UI 的“翻译器配置/.env”区填写各厂商 API Key。

2) CLI 引擎
- python -m manga_translator local -v -i <图片或目录路径>
- 结果默认输出到 <path>-translated（或自定义 --dest, --format 等）。

3) WebSocket / API 模式
- 参考 README_CN.md「网页模式/API模式」章节。

4) 打包分发
- 打包：
  - python build_packages.py <版本号> --build cpu|gpu|both
  - 产物与 updater.exe 同放入 dist/manga-translator-{cpu|gpu}/，并写入 build_info.json
- 发布更新（tufup 仓库）：
  - python build_packages.py <版本号> --skip-build --update-repo
  - 首次需 --create-keys 初始化 keys/（不要入库）。

环境变量与配置（.env）：
- 通用：
  - XFORMERS_FORCE_DISABLE_TRITON=1（main.py 写死）
  - MANGA_TEMPLATE_PATH（模板路径，可选）
  - OPENAI_FALLBACK_MODEL（可选）
- 翻译器相关（摘自 translators/keys.py）：
  - OPENAI_API_KEY、OPENAI_MODEL、OPENAI_API_BASE、OPENAI_HTTP_PROXY、OPENAI_GLOSSARY_PATH
  - BAIDU_APP_ID、BAIDU_SECRET_KEY
  - YOUDAO_APP_KEY、YOUDAO_SECRET_KEY
  - DEEPL_AUTH_KEY
  - GEMINI_API_KEY、GEMINI_MODEL
  - GROQ_API_KEY、GROQ_MODEL
  - DEEPSEEK_API_KEY、DEEPSEEK_API_BASE、DEEPSEEK_MODEL
  - SAKURA_API_BASE、SAKURA_VERSION、SAKURA_DICT_PATH
  - TOGETHER_API_KEY、TOGETHER_VL_MODEL
  - CUSTOM_OPENAI_API_KEY、CUSTOM_OPENAI_API_BASE、CUSTOM_OPENAI_MODEL、CUSTOM_OPENAI_MODEL_CONF


七、代码内 TODO/FIXME/潜在问题（摘录）
- manga_translator/__main__.py：TODO 动态按需导入以降低 web(-server) 模式内存占用。
- manga_translator/config.py：TODO/refactor；语言校验、链式翻译器构造等仍有待精炼。
- manga_translator/manga_translator.py：
  - TODO: Pass ctx to logger hook（日志上下文传递）。
  - 处有“BUG FIX”注释的逻辑分支（batch 失败时继续）需要回归测试覆盖。
- inpainting/sd_hack.py：存在 hack 逻辑（分片注意力/CLIP forward 注入），与上游版本变动相关性强，需在版本升级时重点回归。
- requirements 差异/重复：
  - httpx 在 CPU/GPU 两清单不一致；
  - 同时存在 google-generativeai 与 google-genai（核对是否都需要）。


八、改进建议（优先级/预估工作量）
P0（本季度必须）：
- 依赖统一与可复现构建（S）
  - 对 CPU/GPU requirements 进行统一与版本锁定（httpx、openai、transformers、xformers/torch 组合）；
  - 引入/完善 constraints.txt 或 uv/poetry/pip-tools 方案，保证 CI 与本地一致。
- 打包流程与产物校验（S）
  - 在 CI 上执行 PyInstaller 打包 Smoke Test；比对 dist/ 产物中 build_info.json 与 VERSION；
  - 对 Windows/macOS/Linux 三平台分别做最小运行自测（无显卡亦可）。

P1（高优先）：
- UI/引擎日志与诊断提升（M）
  - 完成 TODO: logger hook 的上下文传递；
  - 在 UI 添加“导出诊断包”（日志+配置+环境+版本）。
- 翻译器密钥校验与体验（S）
  - config_service 中不同厂商的校验规则补全；错误提示与 UI 交互优化；
  - .env 缺失时自动创建并给出示例。
- 模板导出/导入稳定性（S）
  - workflow_service 的模板解析与导入路径在边界条件（空行/非法占位符/单条多段响应）已有日志，但建议补充单元测试。

P2（中期）：
- Pydantic v2 兼容评估与迁移（M）
- desktop-ui 与 desktop_qt_ui 的服务层复用（M~L）
  - 提取共用 service 到独立包/模块，降低双 UI 维护成本。
- 性能/稳健性
  - openai/高质量翻译批量拆分与回退模型逻辑已较完善，但建议补充 E2E 压测与异常网络环境演练（M）。

P3（长期）：
- 模型/算法升级轨迹规划（L）
  - 检测/修复/渲染模块与上游库的版本策略与回归基线；
  - 提供可选的更小模型与“轻量模式”。


九、运行/构建可行性验证说明
- 本环境未实际安装依赖与运行打包（CI 将在合并后验证）。
- 依据代码结构与已有 README_CN.md 指引，已确认：
  - 桌面 UI 的入口/worker/服务层职责清晰；
  - CLI/WS/API 模式均有可执行入口；
  - 打包 spec/构建脚本与 tufup 更新仓库齐备，流程完整。


十、附：快速命令与参考
- 安装（CPU）：pip install -r requirements_cpu.txt
- 启动 UI：python desktop-ui/main.py
- CLI 批量：python -m manga_translator local -v -i ./examples
- 打包 CPU：python build_packages.py 1.4.0 --build cpu
- 发布更新：python build_packages.py 1.4.0 --skip-build --update-repo


结语
本仓库已具备完整的“UI + 引擎 + 打包/更新”闭环。建议优先完成依赖统一与基本回归测试，随后推进日志/诊断与密钥校验体验的优化，再规划中期的技术债迁移与双 UI 共用服务的抽象化，以降低长期维护成本。
