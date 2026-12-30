# Speakr 錄音整理 stack（rootless Podman Quadlet + 本機 GPU 語音辨識）

自架的錄音／會議筆記系統：本機 GPU 語音轉文字、說話者分辨、Ollama 摘要，全部跑在自己的機器上。

| 目錄 | 內容 |
|---|---|
| [`asr-server/`](asr-server/) | OpenAI 相容的語音轉文字服務（faster-whisper）：Breeze-ASR-25（台灣華語）、Breeze-ASR-26（台語）、Whisper large-v3；sherpa-onnx 說話者分辨；給 Speakr、LINE bot（Hermes）、Open WebUI 共用 |
| [`speakr/`](speakr/) | [Speakr](https://github.com/murtaza-nasir/speakr) 部署包與擴充：網址匯入（yt-dlp）、人名上網查證、校正姓名、繁中翻譯分頁、一鍵匯入 Obsidian、WhisperX A/B |

```
瀏覽器 ─ tailscale serve ─> Speakr (127.0.0.1:8899) ──/asr──> asr-server (127.0.0.1:8098, RTX 3090)
                              │                                   └─(選用 B)─> WhisperX (127.0.0.1:9010)
                              ├─ Ollama (127.0.0.1:11435) 摘要 / 翻譯 / 人名查證
                              └─ speakr-url 側車 (127.0.0.1:8897)：yt-dlp、查證、翻譯、Obsidian 匯出
```

## AI 流程（AI workflow）

```mermaid
flowchart TD
    IN["Recording, file or video link"]:::person --> SP["Speakr"]:::code
    SP --> ASR["Speech recognition on GPU<br/>Breeze-ASR-25 · Breeze-ASR-26 · Whisper large-v3"]:::local
    SP --> DI["Speaker diarization on CPU<br/>sherpa-onnx"]:::local
    ASR --> TR["Transcript with speakers"]:::code
    DI --> TR
    TR --> SUM["Ollama writes the summary"]:::local
    SUM --> N1["Ollama lists the names"]:::local
    N1 --> SX["SearXNG web search"]:::code
    SX --> N2{"Ollama compares<br/>names with results"}:::local
    N2 -- "confidence 0.8 or higher" --> FIX["Summary corrected,<br/>sources attached"]:::code
    N2 -- "not sure" --> KEEP["Left as is, listed for a person"]:::person
    FIX --> OB["Obsidian note"]:::person
    KEEP --> OB

    classDef local fill:#d9f2e3,stroke:#1a7f4b,color:#0b2e1c
    classDef claude fill:#fde3d3,stroke:#c4562a,color:#4a1d0a
    classDef person fill:#dbe9ff,stroke:#2f6fdb,color:#0c2450
    classDef code fill:#eceff3,stroke:#6b7685,color:#1c232c
```

綠色＝本機模型・藍色＝人・灰色＝程式或資料。人名查證和 Obsidian 匯出是選用功能；也可以改用 WhisperX 做 A/B 比較。

## 環境需求

- x86_64、NVIDIA GPU + 驅動 + nvidia-container-toolkit（CDI）
- Podman ≥ 4.4（Quadlet），systemd user session（`loginctl enable-linger`）
- 主機上的 Ollama；選用：Tailscale、SearXNG、obsidian-server
- 已在 Arch Linux 使用；Fedora 40+、RHEL 9.4+、Ubuntu 24.04、Debian 13 理論上可用（未測）

安裝步驟見各目錄的 README：先 `asr-server/`，再 `speakr/`。

```bash
git clone https://github.com/yoshikigo/speakr-stack ~/speakr-stack
cd ~/speakr-stack && git pull          # 之後更新
```

### 從 tar.gz 舊目錄搬過來

以前把 `asr-server.tar.gz` 解到 `~/asr/asr-server`、`speakr.tar.gz` 解到 `~/speakr` 的話：

```bash
cd ~/speakr-stack && ./migrate-from-tarball.sh
```

會檢查已安裝的 Quadlet / systemd unit 有沒有指到舊目錄（有就改成 `~/speakr-stack/...`，先備份）、把只有舊目錄才有的檔案複製進 repo、再把舊目錄移到 `~/.cache/speakr-stack-old/`（不刪）。不會停服務。

## 授權

本 repo 的程式與腳本：Apache-2.0（見 [LICENSE](LICENSE)）。

第三方元件各自的授權不變：Speakr 本體為 AGPL-3.0（本 repo 不含 Speakr 原始碼，但 `speakr/url-import/` 會在建置映像時修補 Speakr 的模板，產生的映像屬於 Speakr 的衍生作品，若對外提供服務需遵守 AGPL）；WhisperX 為 BSD-2；模型各有授權（Breeze-ASR 系列 Apache-2.0）。
