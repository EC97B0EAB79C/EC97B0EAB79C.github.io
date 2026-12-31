---
title: Ollama Cheat Sheet
tags:
  - CheatSheet
---
[Ollama on GitHub](https://github.com/ollama/ollama)

## Install and Start

### Script

**Install Ollama**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

**Start the server**
```bash
ollama serve
```

### Docker

**Get the image**
```bash
docker pull ollama/ollama
```

**Start the server**
```bash
docker run -d --gpus=all -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
```

## Download a Model

**Download a model**
```bash
ollama pull llama3
```

**Download a model in the Docker container**
```bash
docker exec ollama ollama pull llama3
```
