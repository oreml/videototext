# Stream Translator GPT - Docker 化與 Web UI 改造方案 (V2 生產環境版)

## 目錄

1. [改進重點說明](#改進重點說明)
2. [系統架構](#系統架構)
3. [Docker 化配置 (GPU 支援)](#docker-化配置-gpu-支援)
4. [後端實作 (Multiprocessing)](#後端實作-multiprocessing)
5. [前端實作 (增量日誌)](#前端實作-增量日誌)
6. [部署流程](#部署流程)

## 改進重點說明

針對 V1 版本的潛在問題，本方案進行了以下修正：

1.  **任務控制**：從 `threading` 升級為 `multiprocessing`，支援 `terminate()` 強制終止任務，釋放 GPU 資源。
2.  **日誌系統**：
    *   在子進程層級重定向 `stdout` 和 `stderr`，解決 CLI 工具輸出捕獲問題。
    *   前端實作增量讀取 (Incremental Fetching)，大幅降低網路負載與 I/O 壓力。
3.  **環境建置**：
    *   Dockerfile 改以 `nvidia/cuda:12.2.2` 為基礎，完整支援 `faster-whisper` 的 GPU 加速需求。
    *   修正路徑依賴問題，確保模組導入正確。
4.  **安全性**：API Key 改為優先讀取後端環境變數，前端可留空。

## 系統架構

```
┌───────────────┐       ┌───────────────────┐       ┌─────────────────────────┐
│  Browser      │ <---> │  Flask Web Server │ <---> │  Redis (Optional)       │
│  (Incremental │  HTTP │  (Main Process)   │       │  (Task Queue/State)     │
│   Log View)   │   WS  └────────┬──────────┘       └─────────────────────────┘
└───────────────┘                │ Manage
                                 │
                        ┌────────▼──────────┐
                        │  Worker Process   │
                        │  (Multiprocessing)│
                        │  ┌──────────────┐ │
                        │  │  Translator  │ │
                        │  │     Core     │ │
                        │  └──────┬───────┘ │
                        └─────────┼─────────┘
                                  │ Redirects
                        ┌─────────▼─────────┐
                        │  Log File (.txt)  │
                        └───────────────────┘
```

## Docker 化配置 (GPU 支援)

### 1. Dockerfile (支援 CUDA)

為了支援 `faster-whisper` 的 GPU 加速，必須使用 NVIDIA 提供的基礎映像。

建立 `docker/Dockerfile`：

```dockerfile
# 使用支援 CUDA 12 的基礎映像 (確保與 host driver 相容，通常 11.8 或 12.x 通用性較好)
FROM nvidia/cuda:12.2.2-cudnn8-runtime-ubuntu22.04

# 設置非交互模式，避免 apt 卡住
ENV DEBIAN_FRONTEND=noninteractive
# 設置 Python 輸出不緩衝，讓日誌即時寫入
ENV PYTHONUNBUFFERED=1

# 設置工作目錄
WORKDIR /app

# 安裝 Python 3.11 及必要的系統工具
# ffmpeg 對於音訊處理是必須的
RUN apt-get update && apt-get install -y \
    python3.11 \
    python3-pip \
    python3.11-venv \
    ffmpeg \
    git \
    curl \
    && rm -rf /var/lib/apt/lists/*

# 建立軟連結，方便使用 python 命令
RUN ln -s /usr/bin/python3.11 /usr/bin/python

# 升級 pip
RUN python -m pip install --upgrade pip

# 安裝 PyTorch (需配合 CUDA 版本，這裡選用與 Docker 基礎映像匹配的版本)
# 注意：requirements.txt 裡可能沒指定 index-url，這裡手動指定以確保是 GPU 版
RUN pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121

# 複製依賴文件
COPY requirements.txt requirements-webui.txt ./

# 安裝專案依賴 (忽略 torch 相關錯誤因為上面已經裝了)
RUN pip install --no-cache-dir -r requirements.txt && \
    pip install --no-cache-dir -r requirements-webui.txt

# 複製專案文件
COPY . .

# 設置 PYTHONPATH 確保模組可以被正確引用
ENV PYTHONPATH=/app

# 暴露端口
EXPOSE 5000

# 啟動命令
CMD ["python", "webui/app.py"]
```

### 2. docker-compose.yml

```yaml
version: '3.8'

services:
  translator-webui:
    build:
      context: ..
      dockerfile: docker/Dockerfile
    container_name: stream-translator-webui
    ports:
      - "8080:5000"
    volumes:
      - ../data:/app/data
      - ../output:/app/output
      - ../models:/app/models
    environment:
      - FLASK_ENV=production
      # 建議在這裡配置預設 API Key
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - GOOGLE_API_KEY=${GOOGLE_API_KEY}
      - OPENROUTER_API_KEY=${OPENROUTER_API_KEY}
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    restart: unless-stopped
    ipc: host  # 對於多進程和 PyTorch dataloader 有時很重要
```

## 後端實作 (Multiprocessing)

核心邏輯修改：
1. 使用 `multiprocessing`。
2. 定義 `run_translator_process` 函數，在其中執行 `sys.stdout` 重定向。

建立 `webui/app.py`：

```python
import sys
import os
import multiprocessing
import time
import queue
import json
from datetime import datetime
from flask import Flask, render_template, request, jsonify
from flask_cors import CORS
from flask_socketio import SocketIO, emit

# 確保專案根目錄在 path 中
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__))))

# 引入核心功能
from stream_translator_gpt.translator import main as translator_main

app = Flask(__name__)
app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY', 'dev-secret')
CORS(app)
socketio = SocketIO(app, cors_allowed_origins="*", async_mode='eventlet')

# 全域任務狀態儲存 (實際生產可改用 Redis)
# 格式: { task_id: {'process': ProcessObj, 'info': dict} }
active_processes = {}
active_task_info = {}

def run_translator_process(config, log_file_path):
    """
    這是獨立進程的入口函數。
    負責重定向輸出並執行翻譯主邏輯。
    """
    # 1. 重定向 stdout 和 stderr 到文件
    # 使用 'w' 模式覆蓋，使用 buffering=1 (line buffered) 確保即時寫入
    try:
        with open(log_file_path, 'w', encoding='utf-8', buffering=1) as log_file:
            sys.stdout = log_file
            sys.stderr = log_file
            
            print(f"[{datetime.now()}] Process started. ID: {os.getpid()}")
            print(f"[{datetime.now()}] Config: {json.dumps(config, indent=2, default=str)}")
            print("-" * 50)
            
            try:
                # 執行翻譯主程式
                translator_main(**config)
                print(f"\n[{datetime.now()}] Task completed successfully.")
            except Exception as e:
                import traceback
                print(f"\n[{datetime.now()}] Task crashed with error:")
                traceback.print_exc()
    except Exception as e:
        # 如果連日誌檔都打不開，這是一個嚴重錯誤
        sys.__stderr__.write(f"Critical Error: Could not open log file {log_file_path}: {e}\n")

class TaskManager:
    def start_task(self, task_id, config, log_file_path):
        """啟動新的進程"""
        # 移除 Process 無法序列化的物件 (如果有)
        
        p = multiprocessing.Process(
            target=run_translator_process,
            args=(config, log_file_path),
            name=f"Process-{task_id}"
        )
        p.start()
        
        active_processes[task_id] = p
        return True

    def stop_task(self, task_id):
        """強制停止進程"""
        if task_id in active_processes:
            p = active_processes[task_id]
            if p.is_alive():
                p.terminate()  # 發送 SIGTERM
                p.join(timeout=2) # 等待資源釋放
                if p.is_alive():
                    p.kill() # 如果還沒死，發送 SIGKILL
            
            del active_processes[task_id]
            
            if task_id in active_task_info:
                active_task_info[task_id]['status'] = 'stopped'
            return True
        return False

    def cleanup_zombies(self):
        """定期清理已結束的進程狀態"""
        ended_tasks = []
        for task_id, p in active_processes.items():
            if not p.is_alive():
                ended_tasks.append(task_id)
        
        for task_id in ended_tasks:
            p = active_processes[task_id]
            p.join() # 釋放資源
            del active_processes[task_id]
            if task_id in active_task_info:
                # 檢查是正常結束還是錯誤結束，這裡簡單標記為 completed
                # 更精確的狀態需要讀取 log 或使用 shared value
                if active_task_info[task_id]['status'] == 'running':
                    active_task_info[task_id]['status'] = 'completed'

task_manager = TaskManager()

# --- Routes ---

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/api/tasks', methods=['POST'])
def create_task():
    data = request.json
    task_id = f"task_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
    
    # 處理 API Keys: 如果前端沒傳，則使用環境變數
    openai_key = data.get('openai_api_key') or os.environ.get('OPENAI_API_KEY', '')
    google_key = data.get('google_api_key') or os.environ.get('GOOGLE_API_KEY', '')
    openrouter_key = data.get('openrouter_api_key') or os.environ.get('OPENROUTER_API_KEY', '')

    output_file = f"/app/output/{task_id}.txt"

    # 構建配置
    config = {
        'url': data.get('url', ''),
        'model': data.get('model', 'small'),
        'language': data.get('language', 'auto'),
        'translation_prompt': data.get('translation_prompt', ''),
        'openai_api_key': openai_key,
        'google_api_key': google_key,
        'openrouter_api_key': openrouter_key,
        'openrouter_model': data.get('openrouter_model', 'openai/gpt-4o-mini'),
        'use_faster_whisper': data.get('use_faster_whisper', False),
        'use_simul_streaming': data.get('use_simul_streaming', False),
        'output_file_path': output_file, # 這個路徑主要給 translator 內部寫檔用 (如果有實作)
        'hide_transcribe_result': data.get('hide_transcribe_result', False),
        # 添加必要的預設值防止報錯
        'format': 'ba/wa*',
        'cookies': None,
        'input_proxy': None,
        'device_index': None,
        'device_recording_interval': 0.5,
        # ... 其他參數可根據需要補全
    }
    
    task_info = {
        'id': task_id,
        'name': data.get('name', task_id),
        'status': 'running',
        'config': {k: v for k, v in config.items() if 'key' not in k}, # 隱藏 Key
        'created_at': datetime.now().isoformat(),
        'log_path': output_file
    }
    
    active_task_info[task_id] = task_info
    task_manager.start_task(task_id, config, output_file)
    
    return jsonify(task_info), 201

@app.route('/api/tasks', methods=['GET'])
def list_tasks():
    # 觸發一次清理
    task_manager.cleanup_zombies()
    return jsonify({'tasks': list(active_task_info.values())})

@app.route('/api/tasks/<task_id>', methods=['DELETE'])
def delete_task(task_id):
    if task_manager.stop_task(task_id):
        return jsonify({'message': 'Task stopped'}), 200
    return jsonify({'error': 'Task not found or already stopped'}), 404

@app.route('/api/tasks/<task_id>/logs', methods=['GET'])
def get_task_logs(task_id):
    """
    增量獲取日誌
    Query Param: start (int) - 從第幾個字節開始讀取
    """
    if task_id not in active_task_info:
        return jsonify({'error': 'Task not found'}), 404
    
    log_path = active_task_info[task_id]['log_path']
    start_pos = int(request.args.get('start', 0))
    
    if not os.path.exists(log_path):
        return jsonify({'content': '', 'next_pos': 0, 'status': 'waiting'})
        
    try:
        with open(log_path, 'r', encoding='utf-8', errors='replace') as f:
            f.seek(0, 2) # 移動到文件末尾
            file_size = f.tell()
            
            if start_pos > file_size:
                start_pos = 0 # 文件可能被重置
            
            f.seek(start_pos)
            content = f.read()
            next_pos = f.tell()
            
        return jsonify({
            'content': content,
            'next_pos': next_pos,
            'status': active_task_info[task_id]['status']
        })
    except Exception as e:
        return jsonify({'error': str(e)}), 500

if __name__ == '__main__':
    # Multiprocessing 在 Windows/Mac 需要這個
    multiprocessing.set_start_method('spawn', force=True)
    
    os.makedirs('/app/output', exist_ok=True)
    os.makedirs('/app/data', exist_ok=True)
    
    # 使用 socketio.run 啟動
    socketio.run(app, host='0.0.0.0', port=5000, debug=False)
```

## 前端實作 (增量日誌)

修改 `webui/templates/index.html` 的 JavaScript 部分，實作高效的日誌輪詢。

```javascript
<script>
    // ... (前面的代碼)

    let currentLogPos = 0;
    let logPollInterval = null;

    async function viewResults(taskId) {
        currentTaskId = taskId;
        currentLogPos = 0; // 重置讀取位置
        document.getElementById('resultsContent').textContent = ''; // 清空顯示
        
        // 停止之前的輪詢
        if (logPollInterval) clearInterval(logPollInterval);
        
        // 立即讀取一次
        await fetchLogs();
        
        // 設置定期輪詢 (每 1 秒讀取一次增量)
        logPollInterval = setInterval(fetchLogs, 1000);
    }

    async function fetchLogs() {
        if (!currentTaskId) return;
        
        try {
            const response = await fetch(`/api/tasks/${currentTaskId}/logs?start=${currentLogPos}`);
            if (!response.ok) return;
            
            const data = await response.json();
            
            if (data.content) {
                const viewer = document.getElementById('resultsContent');
                // 附加內容而不是替換
                viewer.textContent += data.content;
                // 自動滾動到底部
                viewer.scrollTop = viewer.scrollHeight;
                // 更新讀取指針
                currentLogPos = data.next_pos;
            }
            
            // 如果任務已結束，可以考慮降低輪詢頻率或停止
            if (data.status !== 'running' && data.status !== 'waiting') {
                // 任務結束後再多讀幾次確保日誌完整，然後停止
                // 這裡簡化處理，暫不自動停止，讓用戶手動切換
            }
            
        } catch (error) {
            console.error('Log fetch error:', error);
        }
    }

    // 在切換任務或停止時清理 Interval
    function clearLogViewer() {
        if (logPollInterval) {
            clearInterval(logPollInterval);
            logPollInterval = null;
        }
        currentTaskId = null;
    }

    // ... (API Key 的 UI 修改建議)
</script>

<!-- API Key 輸入框修改 -->
<div class="form-group">
    <label>OpenAI API Key <small>(留空則使用系統預設)</small></label>
    <input type="password" id="openaiApiKey" placeholder="Env Var: OPENAI_API_KEY">
</div>
```

## 部署流程

### 1. 準備目錄

```bash
mkdir -p docker webui/templates webui/static output data models
```

### 2. 寫入文件

將上述內容分別寫入：
- `docker/Dockerfile`
- `docker/docker-compose.yml`
- `webui/app.py`
- `webui/templates/index.html`
- `requirements-webui.txt`

### 3. 啟動

```bash
docker-compose -f docker/docker-compose.yml up --build -d
```

### 4. 驗證

1.  **GPU 檢查**：查看容器日誌，確認 `faster-whisper` 是否成功載入 CUDA 庫。
2.  **任務終止**：在 Web UI 創建任務後點擊「停止」，確認後台 Python 進程是否真的消失（可進入容器使用 `ps aux` 查看）。
3.  **即時日誌**：創建任務後，日誌應該會一行一行地跳出來，而不是等任務結束才一次顯示。

---

**總結：**
這份 V2 方案通過引入 `multiprocessing` 解決了殭屍進程問題，通過 `sys.stdout` 重定向與增量讀取解決了日誌即時性與效能問題，並通過 `nvidia/cuda` 基礎映像解決了 GPU 依賴問題。這是一個更接近生產環境的可用方案。

