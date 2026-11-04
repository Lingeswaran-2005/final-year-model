# Qwen3-8B Model Server

Local Qwen3-8B fine-tuned model server using llama.cpp and Docker.

## Requirements

- Docker Desktop
- 16 GB RAM recommended
- Internet connection for initial downloads

## 1. Download the Base Model

Install Hugging Face CLI:

```bash
pip install -U huggingface_hub
```

Download the Q4_K_M model:

```bash
hf download Qwen/Qwen3-8B-GGUF Qwen3-8B-Q4_K_M.gguf --local-dir models
```

## 2. Prepare the LoRA Adapter

Convert your Hugging Face PEFT adapter into GGUF format using llama.cpp's `convert_lora_to_gguf.py`.

Place the converted adapter at:

```text
adapter/adapter.gguf
```

## 3. Project Structure

```text
Qwen-Server/
├── Dockerfile
├── compose.yaml
├── models/
│   └── Qwen3-8B-Q4_K_M.gguf
└── adapter/
    └── adapter.gguf
```

Both model files must be present before starting the application.

## 4. Run Using Docker

Open a terminal in the project directory and execute:

```bash
docker compose up --build
```

To run in the background:

```bash
docker compose up -d --build
```

The model server will be available at:

```text
http://localhost:8000
```

## 5. Test the Model

Check the loaded model:

```bash
curl http://localhost:8000/v1/models
```

Chat completion endpoint:

```text
POST http://localhost:8000/v1/chat/completions
```

Example JSON:

```json
{
  "model": "local-model",
  "messages": [
    {
      "role": "user",
      "content": "Explain DNS."
    }
  ],
  "temperature": 0,
  "max_tokens": 512,
  "stream": false
}
```

Use the model ID returned by `/v1/models` if it differs from `local-model`.

## 6. Docker Commands

| Operation | Command |
|---|---|
| Start | `docker compose up` |
| Build and start | `docker compose up --build` |
| Background execution | `docker compose up -d` |
| Stop | `docker compose down` |
| View logs | `docker compose logs -f` |
| Restart | `docker compose restart` |