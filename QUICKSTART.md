# Lilac Quickstart Guide

This is a fixed fork of [databricks/lilac](https://github.com/databricks/lilac) that resolves Docker build issues.

## Quick Start with Docker

### 1. Clone the fixed fork

```bash
git clone https://github.com/xdotli/lilac.git
cd lilac
git checkout fix/dockerfile-zlib-dependency
```

### 2. Build the Docker image

```bash
docker build -t lilac:local .
```

### 3. Run with OpenAI embeddings (recommended)

```bash
docker run -d \
  --name lilac-server \
  -p 5432:80 \
  -e OPENAI_API_KEY=your_openai_api_key_here \
  lilac:local
```

### 4. Run without OpenAI (uses local embeddings)

```bash
docker run -d \
  --name lilac-server \
  -p 5432:80 \
  lilac:local
```

### 5. Access the UI

Open http://localhost:5432 in your browser.

## Persistent Data

To persist your datasets and configurations, mount a volume:

```bash
docker run -d \
  --name lilac-server \
  -p 5432:80 \
  -e OPENAI_API_KEY=your_openai_api_key_here \
  -v $(pwd)/lilac_data:/data \
  -e LILAC_DATA_PATH=/data \
  lilac:local
```

## Container Management

```bash
# Stop the container
docker stop lilac-server

# Start it again
docker start lilac-server

# View logs
docker logs lilac-server

# Remove container
docker rm lilac-server
```

## What was fixed

The original Dockerfile was missing `zlib1g-dev` which is required to compile the `zlib-state` package (a dependency of `ir-datasets` used by FlagEmbedding). Without it, the build fails with:

```
fatal error: zlib.h: No such file or directory
```

## Embedding Options

Lilac supports multiple embedding providers. In Settings, you can choose:

- **gte-small** (default) - Local embedding, no API key needed
- **gte-base** - Larger local embedding
- **openai** - OpenAI text-embedding-ada-002 (requires OPENAI_API_KEY)
- **cohere** - Cohere embeddings (requires COHERE_API_KEY)
- **jina-v2-small/base** - Jina embeddings
- **sbert** - Sentence-BERT local embeddings

## Environment Variables

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | OpenAI API key for embeddings |
| `COHERE_API_KEY` | Cohere API key for embeddings |
| `LILAC_DATA_PATH` | Path to store data (default: /data) |
| `HF_TOKEN` | HuggingFace token for private datasets |

## Tested Features

- Docker build and run
- OpenAI embeddings (text-embedding-ada-002)
- Web UI dataset management
- Concepts (sentiment, toxicity, etc.)
- Signals (language detection, PII, NER, etc.)
