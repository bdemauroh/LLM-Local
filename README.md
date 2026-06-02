# LLM-Local

I watched a Youtube video with great suggestions on running LLM-Local with Docker, as the Youtube was very generic in the outputs, I created this tutorial to help anyone trying to replacate what they showed there.

# Local LLM Setup Guide

## vLLM + Docker + FP8 on NVIDIA GPU

> **Based on:** *“THIS is the REAL DEAL for local LLMs”* [YouTube](https://youtu.be/3XCunZqvVDA?is=1Nj4A90BbkjgZabb)
> **Target:** Windows + NVIDIA GPU (GTX 5070 Ti or similar)

-----

## 🎯 What You’ll End Up With

- A local LLM server running **Qwen2.5-Coder 32B (FP8)**
- **True parallel requests** — not queued like LM Studio/Ollama
- **OpenAI-compatible API** at `http://localhost:8000`
- **5,000+ tokens/second** throughput at scale
- Works with any tool: Open WebUI, Cursor, Continue.dev, etc.

## ⚖️ Why This Setup vs Ollama / LM Studio

|Tool     |Concurrent Requests|Notes                       |
|---------|-------------------|----------------------------|
|LM Studio|❌ 1 only           |Queues everything           |
|Ollama   |⚠️ Limited          |Better but not true parallel|
|**vLLM** |✅ 256+             |True GPU saturation         |


> **FP8 on Blackwell cards** (like your 5070 Ti) gives ~2x speed vs standard quantization.

-----

## 📋 Prerequisites

**Hardware:**

- NVIDIA GPU with 16GB+ VRAM (GTX 5070 Ti, RTX 4090, etc.)
- 32GB+ RAM recommended
- 50GB+ free disk space (model is ~20GB)

**Software needed:**

- Windows 10/11 with WSL2
- Docker Desktop
- NVIDIA drivers (latest)

-----

## Step 1 — Verify Your NVIDIA Drivers

Open **PowerShell** and run:

```powershell
nvidia-smi
```

You should see your GPU listed with a **CUDA version >= 12.0**.

> Look for `CUDA Version` in the top-right of the output.
> If missing, download the latest driver from: <https://www.nvidia.com/en-us/drivers/>

-----

## Step 2 — Install WSL2

Open **PowerShell as Administrator** and run:

```powershell
wsl --install
```

This installs Ubuntu by default. **Restart your computer** when prompted.

After restart, open **Ubuntu** from the Start Menu and set up your Linux username and password.

Verify WSL2 is active:

```powershell
wsl --status
```

You should see: `Default Version: 2`

-----

## Step 3 — Install Docker Desktop

1. Download from: <https://www.docker.com/products/docker-desktop/>
1. Run the installer — during setup make sure to:
- ✅ Check **“Use WSL2 instead of Hyper-V”**
- ✅ Check **“Add Docker to PATH”**
1. After install, open Docker Desktop and wait for it to start (the whale icon in the taskbar turns solid when ready)
1. In Docker Desktop **Settings → Resources → WSL Integration**:
- Enable integration with your Ubuntu distro
- Click **Apply & Restart**
1. Verify in PowerShell:

```powershell
docker --version
docker run hello-world
```

-----

## Step 4 — Install NVIDIA Container Toolkit

> This is what allows Docker containers to access your GPU.

Open the **Ubuntu terminal (WSL2)** and run these commands one by one:

**Add the NVIDIA repository key:**

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey \
  | sudo gpg --dearmor -o \
  /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
```

**Add the repository:**

```bash
curl -s -L \
  https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
  | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
```

**Install the toolkit:**

```bash
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
```

**Configure Docker to use it:**

```bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

**✅ Test it (important — run this and check the output):**

```bash
docker run --rm --gpus all nvidia/cuda:12.0-base nvidia-smi
```

> If you see your GPU name in the output, you’re ready for the next step.

-----

## Step 5 — Run vLLM with FP8 Model

This single command downloads and runs everything:

```bash
docker run --gpus all \
  -p 8000:8000 \
  --ipc=host \
  vllm/vllm-openai:latest \
  --model Qwen/Qwen2.5-Coder-32B-Instruct-FP8 \
  --max-model-len 8192 \
  --enable-chunked-prefill \
  --max-num-seqs 256
```

**What each flag does:**

|Flag                      |Purpose                                   |
|--------------------------|------------------------------------------|
|`--gpus all`              |Gives Docker access to your GPU           |
|`-p 8000:8000`            |Exposes the API on localhost:8000         |
|`--ipc=host`              |Required for shared memory (vLLM needs it)|
|`--model ...FP8`          |Loads the FP8 quantized model             |
|`--max-model-len 8192`    |Context window size                       |
|`--enable-chunked-prefill`|Better memory efficiency                  |
|`--max-num-seqs 256`      |Allows up to 256 concurrent requests      |


> **First run:** The model (~20GB) downloads automatically from HuggingFace. This takes 10–30 minutes. Wait until you see:
> 
> ```
> INFO: Application startup complete.
> INFO: Uvicorn running on http://0.0.0.0:8000
> ```

-----

## Step 6 — Test Your Server

Open a **new terminal** (keep the vLLM terminal running) and test:

**Basic request:**

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen/Qwen2.5-Coder-32B-Instruct-FP8",
    "messages": [{"role": "user", "content": "Write a hello world in Python"}]
  }'
```

**Check available models:**

```bash
curl http://localhost:8000/v1/models
```

-----

## Step 7 — Add a Chat UI (Open WebUI)

Run this to get a ChatGPT-style interface in your browser:

```bash
docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  -e OPENAI_API_BASE_URL=http://host.docker.internal:8000/v1 \
  ghcr.io/open-webui/open-webui:main
```

Then open your browser at: **<http://localhost:3000>**

Create an account (local only, no internet needed) and start chatting.

-----

## Step 8 — Use With Code Editors

The API is **OpenAI-compatible**, so it works anywhere:

### Cursor (AI code editor)

```
Settings → Models → Add Model
Base URL: http://localhost:8000/v1
API Key:  local
Model:    Qwen/Qwen2.5-Coder-32B-Instruct-FP8
```

### Continue.dev (VS Code extension)

Edit `config.json`:

```json
{
  "models": [{
    "title": "Local Qwen Coder",
    "provider": "openai",
    "model": "Qwen/Qwen2.5-Coder-32B-Instruct-FP8",
    "apiBase": "http://localhost:8000/v1",
    "apiKey": "local"
  }]
}
```

### Python (any OpenAI client)

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="local")
response = client.chat.completions.create(
    model="Qwen/Qwen2.5-Coder-32B-Instruct-FP8",
    messages=[{"role": "user", "content": "Hello!"}]
)
print(response.choices[0].message.content)
```

-----

## Step 9 — Docker Compose (Persistent Setup)

Create a file called `docker-compose.yml`:

```yaml
version: "3.8"
services:
  vllm:
    image: vllm/vllm-openai:latest
    ports:
      - "8000:8000"
    ipc: host
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    command: >
      --model Qwen/Qwen2.5-Coder-32B-Instruct-FP8
      --max-model-len 8192
      --enable-chunked-prefill
      --max-num-seqs 256

  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    ports:
      - "3000:8080"
    volumes:
      - open-webui:/app/backend/data
    environment:
      - OPENAI_API_BASE_URL=http://vllm:8000/v1
    depends_on:
      - vllm
    restart: always

volumes:
  open-webui:
```

**Start everything:**

```bash
docker compose up -d
```

**Stop everything:**

```bash
docker compose down
```

-----

## 💡 About FP8 Quantization

|Format |Bits |Type                      |Speed             |
|-------|-----|--------------------------|------------------|
|BF16   |16   |Floating point            |Baseline          |
|INT8   |8    |Integer (static)          |~1.5x             |
|**FP8**|**8**|**Floating point (fluid)**|**~2x**           |
|FP4    |4    |Floating point            |~3x+ (coming soon)|

The GTX 5070 Ti (**Blackwell architecture**) has dedicated tensor cores that process FP8 natively — that’s why the video achieves **5,800 tokens/second** with 256 concurrent users.

-----

## 🔧 Troubleshooting

**`nvidia-smi` not found in WSL2**

> WSL2 shares drivers with Windows — no separate Linux install needed. Make sure NVIDIA drivers are installed on Windows first.

**`could not select device driver` error**

> You skipped Step 4. Run the NVIDIA Container Toolkit install again.

**Out of memory / CUDA OOM error**

> Reduce `--max-model-len` to `4096` or lower, or try a smaller model:
> 
> ```
> Qwen/Qwen2.5-Coder-7B-Instruct-FP8
> ```

**Model download very slow**

> Normal — 20GB takes time. Pre-download with:
> 
> ```bash
> pip install huggingface_hub
> huggingface-cli download Qwen/Qwen2.5-Coder-32B-Instruct-FP8
> ```

**Server starts but no response**

> Check the vLLM terminal for errors. Make sure port `8000` is not used by another app.

-----

## ⚡ Quick Reference

```bash
# Start vLLM server
docker run --gpus all -p 8000:8000 --ipc=host vllm/vllm-openai:latest \
  --model Qwen/Qwen2.5-Coder-32B-Instruct-FP8 --max-num-seqs 256

# Check running containers
docker ps

# Stop a container
docker stop <container_id>

# View container logs
docker logs <container_id>

# Remove all stopped containers
docker container prune

# Monitor GPU usage (WSL2)
watch -n 1 nvidia-smi
```
