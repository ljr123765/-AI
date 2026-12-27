[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# Code Magic

在電腦上挑選、部署與使用本機 GGUF 模型，也能將同一套對話工作區連接至相容 OpenAI 的服務。模型、角色與對話記錄都儲存在本機。

![Code Magic 模型庫與裝置概覽](docs/library.png)

[架構與完整目錄](docs/ARCHITECTURE.md) · [資料庫結構](src-tauri/schema.sql) · [線上目錄規格](docs/catalog-api.md) · [目錄範例](examples/catalog.v1.json)

## 開始第一段對話

1. 開啟 **模型庫**，查看處理器、顯示卡、可用記憶體與模型所在磁碟。**2 GiB 以內** 可篩選小型檔案。中文可先試 Qwen3.5 0.8B 或 DeepSeek R1 1.5B，快速測試可選 SmolLM2 135M。
2. 點選 **一鍵部署**。按鈕顯示下載大小，卡片另列預估記憶體。下載期間可查看進度、速度與預估剩餘時間。暫停或結束程式後會保留進度。如果伺服器不支援範圍請求，或無法確認檔案身分，程式會重新下載。
3. 點選 **開始對話**，從上方選擇模型和角色。首次部署或使用本機模型時，程式依平台取得固定版本的 [llama.cpp](https://github.com/ggml-org/llama.cpp/releases/tag/b13726)，驗證 SHA-256 後解壓縮。權重與對應核心就緒後，關閉搜尋與更新檢查即可離線對話。

內建 19 個系列的 63 個 GGUF 版本，包含千問、DeepSeek、Llama、Gemma、GLM、Mistral、Phi、GPT-OSS、Kimi 與 MiniMax 等。部分模型僅開放權重，授權各異。本版支援文字對話，不含多模態投影器。大型分片模型可能需要數百 GiB 空間。收錄不代表每個模型都能在目前電腦上執行。

適配度和推薦依目前可用記憶體、顯示記憶體、上下文與磁碟空間估算。能力圓點是選型參考，未做統一的基準測試。載入失敗時可縮短上下文、將 GPU 層數設為 0 或選擇較小的權重。**新增模型** 支援選取已有的 GGUF 或填寫 HTTPS 連結，請使用可信任的來源並盡量提供 SHA-256。

## 連接自己的模型庫

在 **模型庫 → 線上模型庫** 填寫可信任的 HTTPS 網址，點選 **同步目錄**。可選擇啟動時同步，預設關閉。程式讀取 v1 JSON，加入新模型，保留本機設定，等你主動點選部署才下載權重。可先託管[千問範例](examples/catalog.v1.json)，再讓伺服器傳回相同結構。開發環境允許使用本機回送 HTTP 網址。

本版提供桌面程式與目錄用戶端。遠端管理後台、Android、iOS、手機使用電腦運算資源及手機端推論留待後續開發。

## API 與工作區

在 **API 服務商 → 新增服務商** 填寫基底網址、選填的金鑰與模型 ID。可使用 `https://api.openai.com/v1`、`http://127.0.0.1:11434/v1`，也能設定 DeepSeek、vLLM、LM Studio 或相容的代理服務。遠端介面要求 HTTPS，HTTP 僅限本機回送位址。更改網址會清除舊金鑰。

測試連線時請求 `GET /models`，對話使用串流 `POST /chat/completions`。服務商若未提供模型清單，可手動填寫 ID。其他原生通訊協定需要相容的閘道。

- 支援對話群組與搜尋、Markdown、程式碼複製及重新產生。編輯舊問題並重新傳送會取代後續訊息。同一時間只產生一則回覆。
- 參數依序由全域、模型、角色、對話覆寫。未勾選的欄位沿用上層值。GPU 層數、執行緒、Flash Attention、Top-K 與重複懲罰僅適用於內建推論。支援思考模式的範本預設關閉此選項，避免在回覆前耗盡額度。
- 省電模式限制執行緒與上下文。全速模式在自動設定下使用全部邏輯執行緒。首字耗時從送出對話請求開始計算，不計模型載入和搜尋。缺少用量時以 ≈ 標示預估速度。

## 隱私權與移轉

| 操作 | 資料流向 |
| --- | --- |
| 本機對話 | 私有推論服務僅監聽 127.0.0.1，使用暫時權杖，略過代理伺服器。首次取得檔案需要連網。 |
| API 對話 | 選取的服務商會收到提示詞和保留的對話上下文。從本機切換至遠端也可能傳送先前訊息。 |
| 網路搜尋 | 預設將最新問題的前 256 個字元傳給對應語言的維基百科。可改用啟用 JSON 的 [SearXNG](https://docs.searxng.org/dev/search_api.html)。最多四則摘要加入上下文，參考連結可個別查證。 |
| 更新檢查 | 預設關閉。填寫 GitHub 的 `owner/name` 後即可比較最新發行版本，升級由使用者決定。 |

SQLite 檔案為 `code-magic.sqlite3`。API 金鑰使用 AES-256-GCM 加密，主金鑰由 Windows 認證管理員、macOS 鑰匙圈或 Linux Secret Service 保管。系統憑證庫無法使用時，無法儲存新金鑰。對話與一般設定為明文，請勿在網址、代理設定或訊息中放入金鑰。

**還原前請先備份。** 在 **設定 → 隱私權與資料** 匯出 JSON。檔案包含對話、設定與本機路徑，不含 API 金鑰、模型檔案與推論核心。匯入會取代目前資料並清除舊金鑰。移轉時請另行複製權重，檢查路徑並重新填寫金鑰。匯入上限為 128 MiB。

## 桌面平台

安裝版無需預裝 Python、Node.js、CUDA Toolkit 或命令列套件管理器。使用系統 WebView 與顯示卡驅動程式，初次使用可能需要連網。Windows 上游推論套件可能需要 [Microsoft Visual C++ 執行階段](https://learn.microsoft.com/zh-tw/cpp/windows/latest-supported-vc-redist)。

| 系統 | CI 產物 | 自動取得的推論套件 |
| --- | --- | --- |
| Windows | x64 NSIS 安裝程式，WebView2 | x64、ARM64，CPU 或 Vulkan |
| macOS | Apple 晶片 DMG，系統 WebKit | ARM64，CPU 或 Metal |
| Linux | x64 DEB，GTK 3 與 WebKitGTK 4.1 | 相容 Ubuntu 的 x64、ARM64，CPU 或 Vulkan |

預設 GPU 層數為 0。Windows 和 Linux 在非零設定下偵測 Vulkan 載入器。Intel Mac 需要手動準備核心。離線部署可將可信任的 `llama-server` 及配套動態函式庫放入資料目錄下的 `runtime/`，Windows 檔名為 `llama-server.exe`。手動核心優先。

資料目錄分別為 Windows 的 `%LOCALAPPDATA%\app.codemagic.desktop`、macOS 的 `~/Library/Application Support/app.codemagic.desktop` 及 Linux 的 `$XDG_DATA_HOME/app.codemagic.desktop`，Linux 通常位於 `~/.local/share/`。

**設定 → 一般** 可即時切換三種語言，設定登入時自動啟動、系統匣和快速鍵。系統匣與快速鍵的可用性取決於桌面環境。**外觀** 支援淺色、深色、液態玻璃與佈景主題匯入匯出。**儲存與網路** 支援目錄、代理伺服器、同時下載數與共用限速。代理留空時外部請求使用系統設定。

## 開發與建置

開發者需安裝 [Node.js 24](https://nodejs.org/)、[Rust stable](https://rustup.rs/) 及對應的 [Tauri 2 平台工具](https://v2.tauri.app/start/prerequisites/)。Windows 建議使用 MSVC，macOS 使用 Xcode 命令列工具，Ubuntu 相依套件請參考 [CI](.github/workflows/build.yml)。

```sh
npm ci
npm run desktop
```

在目標系統上執行檢查與對應的封裝命令。

```sh
npm test
npm run build
cargo test --manifest-path src-tauri/Cargo.toml --locked
npm run bundle -- --bundles nsis  # Windows
npm run bundle -- --bundles dmg   # macOS
npm run bundle -- --bundles deb   # Linux
```

預設產物位於 `src-tauri/target/release/bundle/`。GitHub Actions 保留測試套件 14 天，不會自動簽署、公證或發行。執行 `npm run dev` 可在瀏覽器預覽介面，預覽使用範例硬體，實際下載、系統整合及推論需要桌面版。請勿在預覽中輸入真實金鑰。

## 授權

Code Magic 原始碼使用 [MIT 授權](LICENSE)。相依套件、[llama.cpp](https://github.com/ggml-org/llama.cpp) 和各模型權重遵循各自授權條款。散布前請確認相關條款。
