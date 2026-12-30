# Ares-V1.01

A personal voice/AI assistant powered by **LiveKit Agents**, OpenAI, Google plugins, Silero VAD, Mem0 memory, and web search tooling.

## Files

- `agent.py` — Main LiveKit agent entrypoint
- `prompts.py` — System and assistant prompt definitions
- `tools.py` — Custom assistant tools and integrations
- `requirements.txt` — Python dependencies
- `Dockerfile` / `start.sh` — Container build and startup scripts

## Local Setup

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Configure your required API keys and LiveKit credentials in a local `.env` file (never commit secrets), then run:

```bash
bash start.sh
```

## Docker

```bash
docker build -t ares-v1-01 .
docker run --env-file .env ares-v1-01
```