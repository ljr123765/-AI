[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# Code Magic

在电脑上挑选、部署和使用本地 GGUF 模型，也可以把同一套对话工作台连接到兼容 OpenAI 的服务。模型、人设和对话记录保存在本机。

![Code Magic 模型库与设备概览](docs/library.png)

[架构与完整目录](docs/ARCHITECTURE.md) · [数据库表结构](src-tauri/schema.sql) · [在线目录协议](docs/catalog-api.md) · [目录示例](examples/catalog.v1.json)

## 从第一条对话开始

1. 打开 **模型库**，查看处理器、显卡、可用内存和模型所在磁盘。**2 GiB 以内** 可以筛选小文件。中文可先试 Qwen3.5 0.8B 或 DeepSeek R1 1.5B，快速测试可选 SmolLM2 135M。
2. 点击 **一键部署**。按钮显示下载体积，卡片另列预计内存。下载期间可查看字节数、速度和预计剩余时间。暂停或退出后会保留断点。服务器若不支持范围请求，或无法确认文件身份，程序会重新下载。
3. 点击 **开始对话**，从顶部选择模型和人设。首次部署或使用本地模型时，程序按平台获取固定版本的 [llama.cpp](https://github.com/ggml-org/llama.cpp/releases/tag/b13726)，核验 SHA-256 后解压。权重和对应核心已就绪时，关闭搜索与更新检查即可离线对话。

内置 19 个系列的 63 个 GGUF 版本，包含千问、DeepSeek、Llama、Gemma、GLM、Mistral、Phi、GPT-OSS、Kimi 和 MiniMax 等。部分模型仅开放权重，授权各异。本版支持文本对话，不含多模态投影器。大型分片模型可能需要数百 GiB 空间。收录不保证每个模型都能在当前机器运行。

适配度和推荐根据当前可用内存、显存、上下文与磁盘空间估算。能力圆点是选型参考，未做统一基准测试。加载失败时可缩短上下文、将 GPU 层数设为 0 或选择更小的权重。**添加模型** 支持选择已有 GGUF 或填写 HTTPS 直链，请使用可信来源并尽量填写 SHA-256。

## 连接自己的模型库

在 **模型库 → 在线模型库** 中填写可信的 HTTPS 地址，点击 **同步目录**。可选开启启动时同步，默认关闭。程序会读取 v1 JSON，追加新模型，保留本地配置，等你主动点击部署才下载权重。可以先托管[千问示例](examples/catalog.v1.json)，再让服务端返回相同结构。开发环境允许使用本机回环 HTTP 地址。

目前交付桌面程序和目录客户端。远程管理后台、Android、iOS、手机调用电脑算力和手机端推理留待后续开发。

## API 和工作台

在 **API 服务商 → 添加服务商** 填写基础地址、可选密钥和模型 ID。可使用 `https://api.openai.com/v1`、`http://127.0.0.1:11434/v1`，也可以配置 DeepSeek、vLLM、LM Studio 或兼容代理。远程接口要求 HTTPS，HTTP 仅限回环地址。更换地址会清除旧密钥。

连接测试请求 `GET /models`，对话使用流式 `POST /chat/completions`。服务商若不提供模型发现，可手工填写 ID。其他原生协议需要兼容网关。

- 支持会话分组和搜索、Markdown、代码复制、重新生成。编辑旧问题并重发会替换后续消息。同时只运行一条生成任务。
- 参数依次按全局、模型、人设、会话覆盖。未勾选的字段沿用上层值。GPU 层、线程、Flash Attention、Top-K 和重复惩罚仅应用于内置推理。
- 支持思考模式的本地模板默认关闭此选项，以免在输出正文前耗尽额度。
- 省电模式限制线程和上下文。全速模式在自动线程设置下使用全部逻辑线程。首字耗时从发送对话请求开始计算，不计模型加载和搜索。缺少用量时，速度以 ≈ 标记估算值。

## 隐私与迁移

| 操作 | 数据流向 |
| --- | --- |
| 本地对话 | 私有推理服务仅监听 127.0.0.1，使用临时令牌，绕过代理。首次获取文件需要联网。 |
| API 对话 | 所选服务商收到提示词和保留的对话上下文。从本地切到远程也可能发送之前的消息。 |
| 联网搜索 | 默认将最新问题前 256 个字符发给相应语言的维基百科。可改用启用 JSON 的 [SearXNG](https://docs.searxng.org/dev/search_api.html)。最多四条摘要参与回答，参考链接可单独核查。 |
| 更新检查 | 默认关闭。填写 GitHub 的 `owner/name` 后可比较最新发布版本，升级由用户决定。 |

SQLite 文件为 `code-magic.sqlite3`。API 密钥由 AES-256-GCM 加密，主密钥由 Windows 凭据管理器、macOS 钥匙串或 Linux Secret Service 保存。系统凭据库不可用时无法保存新密钥。对话和普通设置为明文，请勿在 URL、代理设置或消息里放入密钥。

**先备份再恢复。** 在 **设置 → 隐私与数据** 导出 JSON。文件包含对话、配置和本地路径，不含 API 密钥、模型文件和推理核心。导入会替换当前数据并清除旧密钥。迁移时请另行复制权重，检查路径并重新填写密钥。导入上限为 128 MiB。

## 桌面平台

安装版无需用户预装 Python、Node.js、CUDA Toolkit 或命令行包管理器。使用系统 WebView 和显卡驱动，初次使用可能需要联网。Windows 上游推理包可能需要 [Microsoft Visual C++ 运行库](https://learn.microsoft.com/zh-cn/cpp/windows/latest-supported-vc-redist)。

| 系统 | CI 产物 | 自动获取的推理包 |
| --- | --- | --- |
| Windows | x64 NSIS 安装包，WebView2 | x64、ARM64，CPU 或 Vulkan |
| macOS | Apple 芯片 DMG，系统 WebKit | ARM64，CPU 或 Metal |
| Linux | x64 DEB，GTK 3 与 WebKitGTK 4.1 | 兼容 Ubuntu 的 x64、ARM64，CPU 或 Vulkan |

默认 GPU 层数为 0。Windows 和 Linux 在非零配置下检测 Vulkan 加载器。Intel Mac 需要手动准备核心。离线部署可把可信的 `llama-server` 及配套动态库直接放进数据目录下的 `runtime/`，Windows 文件名为 `llama-server.exe`。手动核心优先。

数据目录分别为 Windows 的 `%LOCALAPPDATA%\app.codemagic.desktop`、macOS 的 `~/Library/Application Support/app.codemagic.desktop` 和 Linux 的 `$XDG_DATA_HOME/app.codemagic.desktop`，Linux 通常位于 `~/.local/share/`。

**设置 → 常规** 可即时切换三种语言，配置登录自启、托盘和快捷键。托盘与快捷键可用性取决于系统环境。**外观** 支持浅色、深色和液体玻璃，以及主题导入导出。**存储与网络** 支持目录、代理、并发数和共享限速。代理留空时外部请求使用系统配置。

## 开发与构建

开发者需安装 [Node.js 24](https://nodejs.org/)、[Rust stable](https://rustup.rs/) 和对应的 [Tauri 2 平台工具](https://v2.tauri.app/start/prerequisites/)。Windows 建议使用 MSVC，macOS 使用 Xcode 命令行工具，Ubuntu 依赖见 [CI](.github/workflows/build.yml)。

```sh
npm ci
npm run desktop
```

在目标系统上运行检查和对应打包命令。

```sh
npm test
npm run build
cargo test --manifest-path src-tauri/Cargo.toml --locked
npm run bundle -- --bundles nsis  # Windows
npm run bundle -- --bundles dmg   # macOS
npm run bundle -- --bundles deb   # Linux
```

默认产物位于 `src-tauri/target/release/bundle/`。GitHub Actions 保留测试包 14 天，不自动签名、公证或发布。运行 `npm run dev` 可在浏览器预览界面，预览使用示例硬件，真实下载、系统集成和推理需要桌面端。请勿在预览中输入真实密钥。

## 许可

Code Magic 源代码使用 [MIT 许可](LICENSE)。依赖、[llama.cpp](https://github.com/ggml-org/llama.cpp) 和各模型权重遵循各自的许可。分发前请核对对应条款。
