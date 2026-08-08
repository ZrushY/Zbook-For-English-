# LocalAI setup

This project can pair with [LocalAI](https://github.com/mudler/LocalAI) as a self-hosted, OpenAI-compatible inference backend — e.g. for grading free-text answers or generating extra practice sentences without calling an external API.

## Run with Docker Compose (recommended)

```bash
docker compose up -d
```

This starts LocalAI on `http://localhost:8080`, an OpenAI-compatible endpoint. Drop GGUF model files into `./localai-models` (created on first run) — LocalAI picks them up automatically.

## Run without Docker

```bash
curl https://localai.io/install.sh | sh
local-ai run
```

See the [official install docs](https://localai.io/basics/getting_started/) for other options (binary release, Kubernetes, source build).

## Verify it's running

```bash
curl http://localhost:8080/v1/models
```

## Using it from this app

The workbook (`index.html`) is a static PWA with no backend calls today. To use LocalAI, call its OpenAI-compatible endpoint from client code, e.g.:

```js
fetch('http://localhost:8080/v1/chat/completions', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    model: 'MODEL_NAME',
    messages: [{ role: 'user', content: 'Check this sentence for grammar errors: ...' }]
  })
});
```

Replace `MODEL_NAME` with a model you've loaded into `./localai-models`.
