[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# Code Magic

A desktop workspace for local GGUF models and OpenAI-compatible chat services. Keep your conversations, personas and model settings on this computer. Choose where each conversation runs.

![The Code Magic model library showing hardware estimates and model cards](docs/library.png)

[Architecture and source map](docs/ARCHITECTURE.md) · [SQLite schema](src-tauri/schema.sql) · [Model catalog](src/catalog.ts) · [Catalog v1 contract](docs/catalog-api.md)

## First conversation

The bundled catalog contains 63 GGUF variants across 19 families. It includes Qwen, DeepSeek, Llama, Gemma, Mistral, GLM, Phi, GPT-OSS, Kimi and MiniMax. Licenses and supported tasks vary. This is a text chat client. Large split models can require hundreds of GiB. The catalog is curated and cannot guarantee that every architecture runs on a particular device.

1. **Choose a local model.** Open **Model library** and compare available memory, download size and estimated requirements. For a quick setup check, try SmolLM2 135M, about 101 MiB. **Add model** lets you select an existing `.gguf` file or enter a direct HTTPS download URL.
2. **Start a chat.** Click **Deploy** to fetch the weights. The card shows bytes transferred, total size, speed and estimated time left. **Start chat** opens the model. Deployment and the first local request both check for a pinned [llama.cpp build](https://github.com/ggml-org/llama.cpp/releases/tag/b13726) and verify the SHA-256 digest before extraction. Once the model and matching runtime are on disk, local chat works offline with search and update checks disabled.
3. **Adjust the session.** Choose a persona or edit the prompt and sampling settings for this conversation. Overrides apply in order from global defaults to model, persona and session. Quiet mode caps threads and context. Full speed uses all available threads when thread selection is automatic. One response runs at a time.

Thinking mode is off by default on local templates that support it to preserve the output budget. Group and search conversations, copy highlighted code or regenerate a response. Editing and resending an earlier message replaces the subsequent turns.

The library ranks up to two suitable models using available RAM, GPU memory, disk space and context length. Fit labels and capability scores are estimates. For a failed load, try a smaller model, a shorter context or zero GPU layers. First-token latency starts at the chat request, after loading and search. Throughput can be estimated when the service omits token counts.

## Add models from a backend

Select **Online catalog**, enter a trusted HTTPS URL and click **Sync catalog**. Sync on launch is optional and off by default. The app requests a versioned JSON document and merges unseen IDs and hashes. It fetches weights only on request. The [example](examples/catalog.v1.json) adds a separate Qwen2.5 0.5B model. The same contract works with a static JSON file or a future service. A hosted backend, mobile apps and phone-to-PC inference are outside this desktop release.

## Connect a service

Open **API providers → Add provider** and enter a base URL, API key if required, and model IDs. Use the API prefix, for example `https://api.openai.com/v1` or `http://127.0.0.1:11434/v1`. Remote services require HTTPS. Plain HTTP is limited to loopback. Changing the base URL clears the previously saved key.

The connection test calls `GET /models`. Chat uses `POST /chat/completions` with streaming. A gateway that omits model discovery may still accept manually entered model IDs. A service with a different native protocol needs an OpenAI-compatible adapter. GPU layers, threads, Flash Attention, Top-K and repeat penalty apply to the built-in local runtime.

## Privacy and migration

| Action | Data flow |
| --- | --- |
| Local chat | A private `llama-server` listens on `127.0.0.1` with a per-process token. Local chat requests bypass proxies. |
| API chat | The selected endpoint receives the prompt and retained conversation context. Switching a local session to a remote provider can send earlier messages. |
| Web search | Search sends up to 256 characters of the latest question to Wikipedia by default, even for a local model. For broader results, configure a [SearXNG endpoint](https://docs.searxng.org/dev/search_api.html) with JSON enabled. Up to four snippets enter the model context. Check the source links before relying on an answer. |
| Update checks | Off by default. Set a GitHub repository as `owner/name` and enable checks to compare the latest release tag. Installation remains manual. |

SQLite stores the library, settings, themes and chat history in `code-magic.sqlite3`. Only provider API keys receive AES-256-GCM encryption. The master key lives in Windows Credential Manager, macOS Keychain or the Linux Secret Service. An unavailable credential store prevents saving new keys. Keep secrets out of URLs, proxy settings and messages.

**Back up before restoring.** Use **Settings → Privacy & data** to export a JSON backup. It contains readable conversations, settings and file paths. It excludes provider keys, GGUF weights and runtime files. Restoring replaces the current data and clears saved API keys. Copy weights separately, check model paths and re-enter keys. The desktop JSON importer accepts files up to 128 MiB.

## Desktop requirements

Installed builds need no Python, Node.js, CUDA Toolkit or command-line package manager for inference. They use the system webview and graphics drivers. An initial internet connection may be required for WebView2, model weights and each new runtime variant.

| Platform | CI package | Automatic runtime selection |
| --- | --- | --- |
| Windows | x64 NSIS installer, WebView2 | x64 and ARM64, CPU or Vulkan |
| macOS | Apple silicon DMG, system WebKit | ARM64, CPU or Metal |
| Linux | x64 DEB, GTK 3 and WebKitGTK 4.1 | Ubuntu-compatible x64 and ARM64, CPU or Vulkan |

Windows llama.cpp builds include companion DLLs and may need the [Microsoft Visual C++ runtime](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist). A blank network proxy uses the system settings for remote requests.

GPU layers default to `0`. On Windows and Linux, a nonzero setting selects the Vulkan build when the loader is detected. A compatible GPU driver is still required. Intel Macs have no automatic runtime download.

The data directory is `%LOCALAPPDATA%\app.codemagic.desktop` on Windows, `~/Library/Application Support/app.codemagic.desktop` on macOS and `$XDG_DATA_HOME/app.codemagic.desktop` on Linux, normally `~/.local/share/app.codemagic.desktop`. For offline setup, place a trusted compatible `llama-server` executable (`llama-server.exe` on Windows) and its companion libraries directly in `runtime/` there. This manual override takes priority over verified downloads.

Under **Settings → General**, switch instantly between English, Simplified Chinese and Traditional Chinese. You can configure login startup, tray behavior and a global shortcut. Tray and shortcut support depend on the desktop environment. **Appearance** customizes Light, Dark and Liquid Glass.

**Storage & network** controls the download directory, proxy, concurrency and shared speed limit. Paused downloads retain partial files. If the server lacks range support or the file cannot be identified by a digest or validator, the transfer starts over.

## Build from source

Install [Node.js 24 with npm](https://nodejs.org/en/download), [stable Rust](https://rustup.rs/) and the [Tauri 2 prerequisites](https://v2.tauri.app/start/prerequisites/) for your system. Windows builds use MSVC C++ tools, macOS uses Xcode command-line tools, and the [CI workflow](.github/workflows/build.yml) lists Ubuntu development packages.

From the repository root, start the desktop application with

```sh
npm ci
npm run desktop
```

Run the checks and create an installer with the bundle target for your machine.

```sh
npm test
npm run build
cargo test --manifest-path src-tauri/Cargo.toml --locked

npm run bundle -- --bundles nsis  # Windows
npm run bundle -- --bundles dmg   # macOS
npm run bundle -- --bundles deb   # Linux
```

Packages appear under `src-tauri/target/release/bundle/`. GitHub Actions retains test installers as artifacts for 14 days. It does not sign, notarize or publish a release.

`npm run dev` serves a browser preview at `http://127.0.0.1:1420`. Native inference, protected storage, system integration and real downloads require the desktop application. Use the desktop build to test providers and never enter credentials into a preview.

## License

Code Magic source is available under the [MIT License](LICENSE). The [llama.cpp project](https://github.com/ggml-org/llama.cpp), other dependencies and individual model weights retain their own licenses. Use trusted weights, verify custom download digests and review each model's terms before redistribution.
