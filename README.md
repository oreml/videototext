# Stream Translator GPT - OpenRouter 版本

## 專案來源

本專案是基於 [stream-translator-gpt](https://github.com/ionic-bond/stream-translator-gpt) 所改裝的版本，主要增加了對 [OpenRouter](https://openrouter.ai/) 的支援，讓使用者可以透過統一的 API 接口訪問多種大型語言模型進行翻譯。

**原始專案：** https://github.com/ionic-bond/stream-translator-gpt

## 專案功能

本專案是一個即時語音轉錄與翻譯工具，主要功能包括：

### 🎤 多種輸入來源
- **直播串流**：使用 yt-dlp 從 YouTube、Twitch 等平台提取音訊
- **本地檔案**：支援本地音訊/影片檔案
- **麥克風輸入**：即時從電腦麥克風錄製音訊

### 🚀 高效能語音轉錄
- **Whisper**：OpenAI 官方 Whisper 模型（預設）
- **Faster-Whisper**：使用 CTranslate2 加速，速度提升 4-5 倍
- **SimulStreaming**：即時串流轉錄，降低延遲
- **OpenAI Transcription API**：雲端轉錄服務，無需本地模型

### 🌐 多種翻譯服務
- **OpenRouter API**：統一接口訪問多種 LLM（GPT-4、Claude、Gemini 等）
- **OpenAI GPT API**：直接使用 OpenAI 的 GPT 模型
- **Google Gemini API**：使用 Google 的 Gemini 模型

### 🎯 智能音訊處理
- **VAD（語音活動檢測）**：使用 Silero-VAD 進行動態閾值音訊切片
- **自動語言檢測**：自動識別音訊語言
- **多種過濾器**：emoji_filter、japanese_stream_filter 等

### 📤 多種輸出方式
- **終端顯示**：即時在終端顯示轉錄和翻譯結果
- **檔案保存**：將結果保存到文字檔案
- **社交媒體整合**：支援 Discord、Telegram、Cqhttp 等平台

### ⚡ 進階功能
- **並行/串行翻譯**：可選擇並行（快速）或串行（上下文連貫）翻譯模式
- **API Key 輪換**：支援多個 API Key 自動輪換使用
- **代理支援**：支援 HTTP/HTTPS/SOCKS 代理
- **重試機制**：翻譯失敗時自動重試

## OpenRouter 翻譯功能使用說明

### 簡介

OpenRouter 是一個統一的 API 接口，讓您可以訪問多種大型語言模型（LLM）進行翻譯。本工具已整合 OpenRouter 支援，您可以使用各種模型如 GPT-4、Claude、Gemini 等進行翻譯。

## 什麼是 OpenRouter？

OpenRouter 是一個聚合多種 AI 模型的服務平台，提供統一的 API 接口。透過 OpenRouter，您可以：

- 使用多種不同的 AI 模型（OpenAI、Anthropic、Google 等）
- 比較不同模型的翻譯效果
- 選擇最適合您需求的模型和價格

## 準備工作

### 1. 取得 OpenRouter API Key

1. 前往 [OpenRouter 官網](https://openrouter.ai/)
2. 註冊帳號並登入
3. 前往 [API Keys 頁面](https://openrouter.ai/keys) 建立新的 API Key
4. 複製您的 API Key（格式類似：`sk-or-v1-xxxxxxxxxxxxx`）

### 2. 查看可用模型

前往 [OpenRouter 模型列表](https://openrouter.ai/models) 查看所有可用的模型及其價格。

### 3. 準備語音轉文字模型（Whisper）

本工具使用 Whisper 進行語音轉文字，**首次使用時會自動下載模型**。以下是不同轉錄選項的詳細說明：

#### 3.1 標準 Whisper（預設）

**特點：**
- 使用 OpenAI 官方 Whisper 模型
- 首次使用時自動下載模型
- 模型儲存位置：`~/.cache/whisper/`（Windows: `C:\Users\{用戶名}\.cache\whisper\`）

**可用模型大小：**
- `tiny` - 約 39 MB（最快，準確度較低）
- `tiny.en` - 約 39 MB（僅英語）
- `base` - 約 74 MB
- `base.en` - 約 74 MB（僅英語）
- `small` - 約 244 MB（預設）
- `small.en` - 約 244 MB（僅英語）
- `medium` - 約 769 MB
- `medium.en` - 約 769 MB（僅英語）
- `large` - 約 1550 MB（最準確，但最慢）

**使用範例：**
```bash
python translator.py {網址} \
  --model large \
  --language ja \
  --translation_prompt "翻譯以下日語為繁體中文" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx
```

#### 3.2 Faster-Whisper（推薦，速度更快）

**特點：**
- 使用 CTranslate2 加速的 Whisper 實現
- **速度比標準 Whisper 快 4-5 倍**
- 記憶體使用更少
- 首次使用時自動下載模型
- 模型儲存位置：`~/.cache/huggingface/hub/`（Windows: `C:\Users\{用戶名}\.cache\huggingface\hub\`）

**系統需求：**
- 需要安裝 CUDA（如果有 NVIDIA GPU）
- 需要安裝 cuDNN（如果使用 GPU）

**使用範例：**
```bash
python translator.py {網址} \
  --model large \
  --language ja \
  --use_faster_whisper \
  --translation_prompt "翻譯以下日語為繁體中文" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx
```

**首次使用注意事項：**
- 首次執行時會自動下載模型，請確保網路連線穩定
- 下載時間取決於模型大小和網路速度（large 模型約 1.5 GB）
- 下載完成後，模型會快取在本地，之後使用無需重新下載

#### 3.3 SimulStreaming（即時串流轉錄）

**特點：**
- 支援即時串流轉錄，延遲更低
- 可以與 Faster-Whisper 結合使用
- 首次使用時自動下載模型

**使用範例：**
```bash
# 使用 SimulStreaming（標準 Whisper）
python translator.py {網址} \
  --model large \
  --language ja \
  --use_simul_streaming \
  --translation_prompt "翻譯以下日語為繁體中文" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx

# 使用 SimulStreaming + Faster-Whisper（推薦，最快）
python translator.py {網址} \
  --model large \
  --language ja \
  --use_simul_streaming \
  --use_faster_whisper \
  --translation_prompt "翻譯以下日語為繁體中文" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx
```

#### 3.4 OpenAI Transcription API（無需下載模型）

**特點：**
- 使用 OpenAI 的雲端 API，無需本地模型
- 無需下載任何模型檔案
- 需要 OpenAI API Key
- 需要穩定的網路連線

**使用範例：**
```bash
python translator.py {網址} \
  --language ja \
  --use_openai_transcription_api \
  --openai_api_key sk-xxxxxxxxxxxxx \
  --translation_prompt "翻譯以下日語為繁體中文" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx
```

### 4. 模型下載相關說明

#### 4.1 模型下載位置

不同選項的模型儲存位置：

| 選項 | 模型位置 |
|------|---------|
| 標準 Whisper | `~/.cache/whisper/` 或 `C:\Users\{用戶名}\.cache\whisper\` |
| Faster-Whisper | `~/.cache/huggingface/hub/` 或 `C:\Users\{用戶名}\.cache\huggingface\hub\` |
| SimulStreaming | `~/.cache/whisper/` 或 `C:\Users\{用戶名}\.cache\whisper\` |
| OpenAI API | 無需下載（使用雲端服務） |

#### 4.2 模型檔案大小參考

| 模型 | 檔案大小 | 建議用途 |
|------|---------|---------|
| tiny | ~39 MB | 快速測試，準確度較低 |
| base | ~74 MB | 輕量使用，速度較快 |
| small | ~244 MB | **預設選項**，平衡速度和準確度 |
| medium | ~769 MB | 較高準確度，需要更多記憶體 |
| large | ~1550 MB | 最高準確度，需要大量記憶體和時間 |

#### 4.3 首次使用注意事項

1. **網路連線**：首次使用時需要下載模型，請確保網路連線穩定
2. **磁碟空間**：確保有足夠的磁碟空間（large 模型需要約 1.5 GB）
3. **下載時間**：根據模型大小和網路速度，下載可能需要幾分鐘到半小時
4. **自動下載**：模型會在首次使用時自動下載，無需手動操作
5. **快取機制**：下載後的模型會快取在本地，之後使用無需重新下載

#### 4.4 清理模型快取

如果磁碟空間不足，可以刪除模型快取：

**Windows:**
```powershell
# 刪除 Whisper 模型快取
Remove-Item -Recurse -Force "$env:USERPROFILE\.cache\whisper"

# 刪除 Faster-Whisper 模型快取
Remove-Item -Recurse -Force "$env:USERPROFILE\.cache\huggingface"
```

**Linux/Mac:**
```bash
# 刪除 Whisper 模型快取
rm -rf ~/.cache/whisper

# 刪除 Faster-Whisper 模型快取
rm -rf ~/.cache/huggingface
```

#### 4.5 選擇合適的轉錄選項

**速度優先：**
```bash
--use_faster_whisper --model small
```
或
```bash
--use_simul_streaming --use_faster_whisper --model small
```

**準確度優先：**
```bash
--model large
```
或
```bash
--use_faster_whisper --model large
```

**無本地資源限制：**
```bash
--use_openai_transcription_api
```
（需要 OpenAI API Key，無需下載模型）

## 基本使用方法

### 基本語法

```bash
python translator.py {輸入來源} \
  --model {whisper模型} \
  --language {原始語言} \
  --translation_prompt "翻譯提示詞" \
  --openrouter_api_key {你的_OpenRouter_API_密鑰} \
  --openrouter_model {模型名稱}
```

### 參數說明

- `--openrouter_api_key`: OpenRouter API 密鑰（必需）
- `--openrouter_model`: 要使用的模型名稱（可選，預設：`openai/gpt-4o-mini`）
- `--openrouter_base_url`: 自定義 API 端點（可選，預設：`https://openrouter.ai/api/v1`）

## 使用範例

### 範例 1：使用 GPT-4o-mini 翻譯日語直播（標準 Whisper）

```bash
python translator.py https://www.youtube.com/watch?v=xxxxx \
  --model large \
  --language ja \
  --translation_prompt "翻譯以下日語為繁體中文，只輸出譯文，不要輸出原文，在一行內輸出" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx \
  --openrouter_model openai/gpt-4o-mini
```

**注意：** 首次使用時會自動下載 `large` 模型（約 1.5 GB），請確保網路連線穩定。

### 範例 2：使用 Claude 3 Haiku 翻譯英語（Faster-Whisper，推薦）

```bash
python translator.py https://www.youtube.com/watch?v=xxxxx \
  --model large \
  --language en \
  --use_faster_whisper \
  --translation_prompt "翻譯以下英語為繁體中文，只輸出譯文，不要輸出原文，在一行內輸出" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx \
  --openrouter_model anthropic/claude-3-haiku
```

**注意：** 使用 `--use_faster_whisper` 時，首次使用會自動下載模型到 HuggingFace 快取目錄。速度比標準 Whisper 快 4-5 倍。

### 範例 3：使用 Gemini Pro 翻譯韓語（SimulStreaming + Faster-Whisper，最快）

```bash
python translator.py https://www.youtube.com/watch?v=xxxxx \
  --model large \
  --language ko \
  --use_simul_streaming \
  --use_faster_whisper \
  --translation_prompt "翻譯以下韓語為繁體中文，只輸出譯文，不要輸出原文，在一行內輸出" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx \
  --openrouter_model google/gemini-pro
```

**注意：** 此組合提供最低延遲和最快速度，適合即時翻譯場景。首次使用會下載模型。

### 範例 4：使用本地音訊檔案

```bash
python translator.py ./audio.mp3 \
  --model large \
  --language en \
  --translation_prompt "翻譯以下英語為繁體中文，只輸出譯文，不要輸出原文，在一行內輸出" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx \
  --openrouter_model openai/gpt-4o-mini
```

### 範例 5：使用電腦麥克風輸入

```bash
python translator.py device \
  --model large \
  --language en \
  --translation_prompt "翻譯以下英語為繁體中文，只輸出譯文，不要輸出原文，在一行內輸出" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx \
  --openrouter_model openai/gpt-4o-mini
```

## 常用模型推薦

### 經濟實惠型（適合大量使用）

- `openai/gpt-4o-mini` - OpenAI 的輕量級模型，速度快、價格低
- `anthropic/claude-3-haiku` - Anthropic 的快速模型，品質好
- `google/gemini-pro` - Google 的模型，支援多種語言

### 高品質型（適合重要內容）

- `openai/gpt-4o` - OpenAI 的最新模型，品質最高
- `anthropic/claude-3-sonnet` - Anthropic 的高品質模型
- `anthropic/claude-3-opus` - Anthropic 的最高品質模型（價格較高）

### 查看完整模型列表

前往 [OpenRouter 模型列表](https://openrouter.ai/models) 查看所有可用模型及其價格。

## 進階功能

### 1. 多個 API Key 輪換

如果您有多個 OpenRouter API Key，可以用逗號分隔，系統會自動輪換使用：

```bash
python translator.py {網址} \
  --model large \
  --language ja \
  --translation_prompt "翻譯以下日語為繁體中文" \
  --openrouter_api_key "sk-or-v1-key1,sk-or-v1-key2,sk-or-v1-key3" \
  --openrouter_model openai/gpt-4o-mini
```

### 2. 使用自定義端點

如果您使用自託管的 OpenRouter 服務或需要自定義端點：

```bash
python translator.py {網址} \
  --model large \
  --language ja \
  --translation_prompt "翻譯以下日語為繁體中文" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx \
  --openrouter_model openai/gpt-4o-mini \
  --openrouter_base_url https://your-custom-endpoint.com/api/v1
```

### 3. 隱藏原始轉錄結果

只顯示翻譯結果，隱藏原始轉錄：

```bash
python translator.py {網址} \
  --model large \
  --language ja \
  --translation_prompt "翻譯以下日語為繁體中文" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx \
  --openrouter_model openai/gpt-4o-mini \
  --hide_transcribe_result
```

### 4. 保存結果到檔案

將翻譯結果保存到檔案：

```bash
python translator.py {網址} \
  --model large \
  --language ja \
  --translation_prompt "翻譯以下日語為繁體中文" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx \
  --openrouter_model openai/gpt-4o-mini \
  --output_file_path ./翻譯結果.txt
```

### 5. 使用上下文歷史

啟用翻譯上下文歷史，讓翻譯更連貫（串行模式）：

```bash
python translator.py {網址} \
  --model large \
  --language ja \
  --translation_prompt "翻譯以下日語為繁體中文" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx \
  --openrouter_model openai/gpt-4o-mini \
  --translation_history_size 3
```

## 優先級順序

當您同時提供多個 API Key 時，系統會按以下優先級選擇：

1. **OpenRouter**（如果提供了 `--openrouter_api_key`）
2. **Gemini**（如果提供了 `--google_api_key`）
3. **GPT**（如果提供了 `--openai_api_key`）

## 翻譯提示詞建議

### 基本格式

```
翻譯以下{原始語言}為{目標語言}，只輸出譯文，不要輸出原文，在一行內輸出
```

### 範例

- **日語轉繁體中文**：
  ```
  翻譯以下日語為繁體中文，只輸出譯文，不要輸出原文，在一行內輸出
  ```

- **英語轉繁體中文**：
  ```
  翻譯以下英語為繁體中文，只輸出譯文，不要輸出原文，在一行內輸出
  ```

- **韓語轉繁體中文**：
  ```
  翻譯以下韓語為繁體中文，只輸出譯文，不要輸出原文，在一行內輸出
  ```

### 進階提示詞

如果您需要更特定的翻譯風格：

```
將以下日語翻譯成繁體中文，使用口語化、自然的表達方式，只輸出譯文
```

```
翻譯以下英語為繁體中文，保持專業術語的準確性，只輸出譯文
```

## 常見問題

### Q1: OpenRouter 和直接使用 OpenAI/Gemini API 有什麼區別？

**A:** OpenRouter 提供統一的接口訪問多種模型，您可以：
- 輕鬆切換不同模型
- 比較不同模型的翻譯效果
- 使用一個 API Key 訪問多種服務

### Q2: 如何選擇適合的模型？

**A:** 
- **預算有限**：使用 `openai/gpt-4o-mini` 或 `anthropic/claude-3-haiku`
- **需要高品質**：使用 `openai/gpt-4o` 或 `anthropic/claude-3-sonnet`
- **需要特定語言支援**：查看 [OpenRouter 模型列表](https://openrouter.ai/models) 中每個模型的語言支援

### Q3: 如何查看使用量和費用？

**A:** 前往 [OpenRouter Dashboard](https://openrouter.ai/activity) 查看您的使用量和費用。

### Q4: 翻譯速度慢怎麼辦？

**A:** 
- 使用更快的模型（如 `gpt-4o-mini` 或 `claude-3-haiku`）
- 減少 `--translation_history_size`（設為 0 使用並行模式）
- 檢查網路連線狀況

### Q5: 如何處理翻譯錯誤？

**A:**
- 調整翻譯提示詞，使其更明確
- 嘗試不同的模型
- 使用 `--retry_if_translation_fails` 參數啟用重試

### Q6: 使用 `--use_faster_whisper` 需要下載模型嗎？

**A:** 是的，首次使用 Faster-Whisper 時會自動下載模型。模型會儲存在 `~/.cache/huggingface/hub/` 目錄（Windows: `C:\Users\{用戶名}\.cache\huggingface\hub\`）。下載完成後會自動快取，之後使用無需重新下載。

### Q7: 模型下載需要多久？

**A:** 下載時間取決於模型大小和網路速度：
- `tiny` 模型：約 1-2 分鐘
- `small` 模型：約 3-5 分鐘
- `medium` 模型：約 10-15 分鐘
- `large` 模型：約 20-30 分鐘（約 1.5 GB）

### Q8: 如何選擇轉錄選項？

**A:** 
- **速度優先**：使用 `--use_faster_whisper` 或 `--use_simul_streaming --use_faster_whisper`
- **準確度優先**：使用 `--model large`（不加速）
- **無本地資源**：使用 `--use_openai_transcription_api`（需要 OpenAI API Key）
- **平衡選擇**：使用 `--use_faster_whisper --model medium`

### Q9: 模型下載失敗怎麼辦？

**A:**
- 檢查網路連線是否穩定
- 確保有足夠的磁碟空間
- 檢查防火牆設定是否阻擋下載
- 可以手動刪除快取目錄後重新下載
- 如果持續失敗，可以考慮使用 `--use_openai_transcription_api`

### Q10: 可以指定模型下載位置嗎？

**A:** 目前模型下載位置由各庫自動管理：
- Whisper 使用環境變數 `XDG_CACHE_HOME` 或預設 `~/.cache/whisper`
- Faster-Whisper 使用 HuggingFace 的快取機制，位置在 `~/.cache/huggingface/`

如果需要自定義位置，可以設定環境變數或建立符號連結。

## 完整命令範例

### 日語直播翻譯（完整配置，使用 Faster-Whisper）

```bash
python translator.py https://www.youtube.com/watch?v=xxxxx \
  --model large \
  --language ja \
  --use_faster_whisper \
  --translation_prompt "翻譯以下日語為繁體中文，只輸出譯文，不要輸出原文，在一行內輸出" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx \
  --openrouter_model openai/gpt-4o-mini \
  --translation_history_size 2 \
  --hide_transcribe_result \
  --output_file_path ./翻譯結果.txt \
  --output_timestamps
```

**說明：**
- `--use_faster_whisper`：使用加速版 Whisper，速度更快
- 首次使用會自動下載 `large` 模型（約 1.5 GB）
- 模型會快取在本地，之後使用無需重新下載

### 英語麥克風輸入翻譯（使用 SimulStreaming，最低延遲）

```bash
python translator.py device \
  --model medium \
  --language en \
  --use_simul_streaming \
  --use_faster_whisper \
  --translation_prompt "翻譯以下英語為繁體中文，只輸出譯文，不要輸出原文，在一行內輸出" \
  --openrouter_api_key sk-or-v1-xxxxxxxxxxxxx \
  --openrouter_model anthropic/claude-3-haiku \
  --translation_timeout 15
```

**說明：**
- `--use_simul_streaming`：啟用即時串流轉錄，降低延遲
- `--use_faster_whisper`：使用加速版 Whisper，提升速度
- 此組合適合即時語音翻譯場景
- 首次使用會自動下載 `medium` 模型（約 769 MB）

## 相關資源

- [OpenRouter 官網](https://openrouter.ai/)
- [OpenRouter 模型列表](https://openrouter.ai/models)
- [OpenRouter API 文檔](https://openrouter.ai/docs)
- [OpenRouter 價格表](https://openrouter.ai/models)
- [專案 GitHub](https://github.com/ionic-bond/stream-translator-gpt)

## 注意事項

1. **API Key 安全**：請妥善保管您的 API Key，不要分享給他人
2. **費用控制**：注意 OpenRouter 的使用費用，建議設定使用上限
3. **網路連線**：確保網路連線穩定，避免翻譯中斷
4. **模型選擇**：不同模型有不同的價格和品質，請根據需求選擇

---

**最後更新**：2025年12月3日

