# Can a Storage Server Run Private AI Without a GPU?

This guide walks through setting up Ollama and Open WebUI on an Unraid server to test CPU-only inference performance. The setup uses an Intel Core i7-14700 with 126 GiB of RAM and no NVIDIA GPU.

## Prerequisites

*   **Host:** X15 running Unraid 7.3.2
*   **Hardware:** Intel(R) Core(TM) i7-14700, 126 GiB RAM (4 x 32 GiB DDR4 3200 MT/s), Intel UHD Graphics 770
*   **Software:** Docker 29.5.3, Docker Compose 5.8.1
*   **Storage:** `ssd` ZFS pool available for model storage
*   **Network:** Static IP or known hostname for the X15

## Step 1: Verify Host Environment

Check the CPU, RAM, and GPU status to confirm the hardware configuration.

**Run on: X15**

```bash
lscpu | grep "Model name"
free -h
lspci | grep -E 'VGA|Display'
```

## Step 2: Prepare App Data Directory

Create the directory structure for the application data on the `ssd` pool.

**Run on: X15**

```bash
mkdir -p /mnt/user/appdata/labdash/ollama-openwebui-l009
```

## Step 3: Write Compose File

Create the `compose.yaml` file in the appdata directory. This file defines the Ollama and Open WebUI services, pinning specific versions and mounting the data volumes to the `ssd` pool.

**Run on: X15**

```bash
cat > /mnt/user/appdata/labdash/ollama-openwebui-l009/compose.yaml << 'EOF'
services:
  ollama:
    image: ollama/ollama:0.40.22
    container_name: labdash-ollama
    restart: unless-stopped
    ports:
    - 11434:11434
    environment:
    - TZ=America/Halifax
    - OLLAMA_CONTEXT_LENGTH=16384
    volumes:
    - /mnt/ssd/appdata/labdash/ollama-openwebui-l009/ollama:/root/.ollama
    labels:
      labdash: '1'
      labdash.recipe: ollama-openwebui-l009
      labdash.job: ccc2710717
  open-webui:
    image: ghcr.io/open-webui/open-webui:v0.14.0
    container_name: labdash-open-webui
    restart: unless-stopped
    ports:
    - 3000:8080
    environment:
    - TZ=America/Halifax
    - OLLAMA_BASE_URL=http://ollama:11434
    volumes:
    - /mnt/ssd/appdata/labdash/ollama-openwebui-l009/open-webui:/app/backend/data
    depends_on:
    - ollama
    labels:
      labdash: '1'
      labdash.recipe: ollama-openwebui-l009
      labdash.job: ccc2710717
EOF
```

## Step 4: Start Containers

Start the services using Docker Compose. This will pull the images and start the containers.

**Run on: X15**

```bash
cd /mnt/user/appdata/labdash/ollama-openwebui-l009
docker compose -p labdash-ollama-openwebui-l009 up -d
```

![Unraid Docker tab](../../files/can-a-storage-server-run-private-ai-without-a-gpu/images/l009-unraid-docker-tab.png)

## Step 5: Pull Models

Pull the required models into the Ollama container. This step may take some time depending on the model size and network speed.

**Run on: X15**

```bash
docker exec labdash-ollama ollama pull llama3.2:3b
```

**Run on: X15**

```bash
docker exec labdash-ollama ollama pull gpt-oss:20b
```

**Run on: X15**

```bash
docker exec labdash-ollama ollama pull qwen3:8b
```

**Run on: X15**

```bash
docker exec labdash-ollama ollama pull qwen3:32b
```

## Step 6: Verify Services

Check that the containers are running and the services are responding.

**Run on: X15**

```bash
cd /mnt/user/appdata/labdash/ollama-openwebui-l009
docker compose -p labdash-ollama-openwebui-l009 ps
```

**Run on: X15**

```bash
curl -fsS http://localhost:11434/api/version
```

**Run on: X15**

```bash
curl -fsS -o /dev/null http://localhost:3000/health
```

![Open WebUI first run setup](../../files/can-a-storage-server-run-private-ai-without-a-gpu/images/l009-openwebui-first-run.png)

## Performance Results

The following table summarizes the measured speeds for each model running on CPU-only inference.

| Model | Size in RAM | Prompt tok/s | Eval tok/s | Load time | Context (tokens) |
|---|---|---|---|---|---|
| llama3.2:3b | 3.8 GB | 175.49 | 19.26 | 3.047 s | 16384 |
| qwen3:8b | 7.4 GB | 67.98 | 8.08 | 6.552 s | 16384 |
| gpt-oss:20b | 13.1 GB | 95.57 | 11.27 | 15.107 s | 16384 |
| qwen3:32b | 23.2 GB | 15.68 | 1.93 | 27.636 s | 16384 |

### Small Model Performance

The `llama3.2:3b` model runs efficiently on CPU, achieving an evaluation rate of approximately 19 tokens per second.

![Small model eval rate](../../files/can-a-storage-server-run-private-ai-without-a-gpu/images/l009-small-model-eval-rate.png)

### 8 Billion Parameter Model

The `qwen3:8b` model shows a lower evaluation rate compared to the 3B model, typical for larger dense models on CPU.

![8B model typing](../../files/can-a-storage-server-run-private-ai-without-a-gpu/images/l009-8b-typing.png)

### Large Dense Model

The `qwen3:32b` model is significantly slower, with an evaluation rate of approximately 1.93 tokens per second.

![Dense model typing](../../files/can-a-storage-server-run-private-ai-without-a-gpu/images/l009-dense-typing.png)

### GPT-OSS 20B Performance

The `gpt-oss:20b` model offers a balance between size and speed, achieving an evaluation rate of approximately 11.27 tokens per second.

![GPT-OSS typing](../../files/can-a-storage-server-run-private-ai-without-a-gpu/images/l009-gpt-oss-typing.png)

### Long Document Test

When processing a long document, such as a lease agreement, the time to first word can be substantial. In this test, the first word appeared after 89.2 seconds.

![Lease upload wait](../../files/can-a-storage-server-run-private-ai-without-a-gpu/images/l009-lease-upload-wait.png)

## Versions

*   Ollama: 0.40.22
*   Open WebUI: v0.14.0
*   Docker Compose: 5.8.1
*   Docker: 29.5.3
*   Unraid: 7.3.2

## Hardware

*   CPU: Intel(R) Core(TM) i7-14700
*   RAM: 126 GiB (4 x 32 GiB DDR4 3200 MT/s)
*   GPU: Intel UHD Graphics 770 (CPU-only inference)
