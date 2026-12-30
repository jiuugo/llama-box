# llama-box

This is my personal configuration and Docker Compose setup for running local LLMs with [`llama.cpp`](https://github.com/ggml-org/llama.cpp) server.

It is tailored for an **AMD Radeon RX 9070 XT** running on **Linux** (tested on Fedora Linux), using a Vulkan or ROCm container image and custom model presets.

---

## Features

- **AMD GPU Acceleration**: Select Vulkan or ROCm through `LLAMA_BACKEND`.
- **Model Presets**: Pre-configured context sizes, quantization, KV cache settings, and vision/MTP draft specs in [`models.ini`](./models.ini).
- **External Model Storage**: Keeps heavy GGUF files outside the git repository via a configurable `.env` file.
- **SELinux Compatible**: Volume mounts configured with `:ro,Z` for Fedora/RHEL compatibility.

---

## Quick Start

### 1. Configure the models directory

Copy the example environment file and set the path where you store your `.gguf` models on your host machine:

```bash
cp .env.example .env
```

Edit `.env`:

```bash
MODELS_PATH=/path/to/your/models
LLAMA_API_KEY=NOAPIKEY
LLAMA_BACKEND=vulkan
```

Use the same API key in clients that connect to llama.cpp.

To switch GPU backends, set `LLAMA_BACKEND` to `vulkan` or `rocm` in `.env` and run `docker compose up -d llama-server`. If the setting is omitted, Compose uses Vulkan.

### 2. Start the server

Compose creates a default network automatically. Validate the configuration and start the server.

```bash
docker compose config --quiet
docker compose up -d
```

The server is available on the host at `http://127.0.0.1:9931`.

### 3. Check logs

```bash
docker compose logs -f
```

### Optional Open WebUI integration

To connect Open WebUI from a separate Compose project, create the shared network once with `docker network create llama-inference`. Uncomment both `networks` blocks in [`compose.yml`](./compose.yml), attach Open WebUI to the same external network, and run `docker compose up -d` in each project.

In Open WebUI, set the OpenAI-compatible base URL to `http://llama-server:9931/v1` and use the API key from `.env`.

---

## Stopping the Server

```bash
docker compose down
```
