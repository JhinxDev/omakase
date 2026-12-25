<p align="center">
  <img src="docs/images/omakase-icon.svg" width="88" height="88" alt="Omakase icon" />
</p>

<h1 align="center">Omakase</h1>

<p align="center">
  <strong>A stateless, Bring-Your-Own-Key (BYOK) anime sommelier. お任せ ("I'll leave it to the chef.")</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-FF3B5C?style=flat-square" alt="MIT License" /></a>
  <a href="https://github.com/JhinxDev/omakase/releases/latest"><img src="https://img.shields.io/github/v/release/JhinxDev/omakase?style=flat-square&color=7C5CFF" alt="Latest Release" /></a>
  <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square" alt="Python 3.10+" /></a>
  <a href="https://github.com/JhinxDev/omakase/actions/workflows/ci.yml"><img src="https://github.com/JhinxDev/omakase/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI" /></a>
  <a href="https://github.com/JhinxDev/omakase/pkgs/container/omakase"><img src="https://img.shields.io/badge/ghcr.io-jhinxdev%2Fomakase-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Container" /></a>
</p>

<p align="center">
  <a href="https://omakase.jhinx.dev">Try the Public Counter</a> ·
  <a href="#run-it-yourself">Run It Yourself</a> ·
  <a href="#mcp-server">MCP Server</a> ·
  <a href="https://jhinx.dev/projects/omakase">Case Study</a> ·
  <a href="https://github.com/JhinxDev/omakase-plus">Omakase Plus</a> ·
  <a href="https://jhinx.dev">jhinx.dev</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

**Omakase** is a stateless, Bring-Your-Own-Key (BYOK) anime sommelier. It pairs your scored watch history with a short description of your taste, then asks a model you choose to prepare a focused tasting menu with a reason for every pick. You can run it yourself, including with a local Ollama or LM Studio model, or use the public counter with your own key. Built by a solo developer; report edge cases or bugs on [GitHub Issues](https://github.com/JhinxDev/omakase/issues).

![Omakase Midnight Izakaya Atelier counter](docs/images/omakase-counter-v2.png)

The web counter uses a Midnight Izakaya Atelier (`#0B0A0C` charcoal lacquer, `#E2A35E` lantern amber, and `#E05A47` vermilion seal) interface with self-hosted `Fraunces` display and `Geist` UI typography. There are no user accounts, no database, and no stored provider keys: every web menu runs purely on the key and history you bring for that request. For a self-hosted anime, movie, and TV library, see [Omakase Plus](https://github.com/JhinxDev/omakase-plus) and its [setup guide](https://omakase-plus.jhinx.dev/docs/quickstart).

![Omakase recommendation menu cards with cover art and metadata chips](docs/images/omakase-results-v2.png)

## What makes it different

Most recommendation systems know what is popular. Omakase tries to understand why a story worked for you.

It combines:

- your AniList history or MyAnimeList export;
- the scores and statuses already in that history;
- optional notes about themes, moods, characters, and patterns you value;
- an unwatched candidate pool;
- a model selected and paid for by you.

The result is a short tasting menu instead of an endless popularity feed. Each recommendation includes a predicted fit, an explanation, a title from your history that helped shape the match, and (when matched in AniList or MyAnimeList) a full banner backdrop, anime poster artwork, format, episode count, studio, and genre badges.

## Public counter

The counter has three explicit steps: choose a model provider, add watch history, and shape the menu. You can return to an earlier step before requesting a menu.

The hosted site supports request-local keys for OpenAI, Anthropic, Gemini, DeepSeek, OpenRouter, and owner-approved OpenWebUI instances. Paste your key to query the provider's live `/models` endpoint (or browse OpenRouter's public catalog anytime), filter by speed/reasoning/free tier, or enter any custom model ID directly. Every menu request runs as a background job, so slower reasoning models can finish without holding one proxy request open. OpenWebUI asks for the instance URL and the exact model ID shown there. Choose the provider explicitly: several provider keys share similar prefixes, so Omakase routes exclusively to the provider you select.

Everything stays request-local. Your provider key, history, and taste notes are never written to disk, logs, cookies, or a database, and the key input is cleared as soon as the menu arrives. Your history and notes are sent only to the provider you select so it can generate the menu (that provider's own data policy applies).

The hosted counter accepts a public AniList username or a MyAnimeList XML export. Local model addresses (such as localhost Ollama or LM Studio) are intentionally disabled on the hosted instance because a public server cannot safely reach models running on your machine.

Set `OMAKASE_SOURCE_COMMIT` to the exact 40-character Git commit for every build and deploy. The image label and `/api/health` expose that value so the running public artifact can be checked against its source.

## Run it yourself

Self-hosting unlocks local Ollama, LM Studio, and OpenWebUI instances as well as all supported cloud providers.

```bash
pip install "git+https://github.com/JhinxDev/omakase.git"

# Create a starter taste profile
omakase init

# Use local Ollama with your AniList history
omakase recommend -u your-anilist-handle

# Or open the browser interface
omakase web
```

Install from source when developing:

```bash
git clone https://github.com/JhinxDev/omakase
cd omakase
pip install -e .
```

## Choose a model

The command line supports local and cloud backends. Cloud credentials can use `OMAKASE_API_KEY` or the provider-specific environment variable.

```bash
# OpenAI
export OMAKASE_API_KEY=your-key
omakase recommend -u your-handle --llm-type openai --mode pro

# Anthropic
export OMAKASE_API_KEY=your-key
omakase recommend -u your-handle --llm-type anthropic --mode pro

# Gemini
export OMAKASE_API_KEY=your-key
omakase recommend -u your-handle --llm-type gemini

# DeepSeek
export OMAKASE_API_KEY=your-key
omakase recommend -u your-handle --llm-type deepseek --mode pro

# OpenWebUI
export OMAKASE_API_KEY=your-openwebui-key
omakase recommend -u your-handle --llm-type openwebui \
  --llm-url https://models.example.com --model llama3.1:8b
```

Supported backends include Ollama, LM Studio, OpenWebUI, OpenAI, Anthropic, Gemini, DeepSeek, OpenRouter, Groq, and Together. Use `--model` to override a preset.

## The pipeline

```text
taste notes + scored history + unwatched candidates
                         |
                         v
                  selected model
                         |
                         v
       ranked picks + reasoning + history pairing
```

Omakase keeps its extension points small. Source adapters normalize watch history and candidates. Model adapters handle provider protocols. The recommendation engine builds one prompt and returns the same structured result to the terminal, JSON output, MCP client, or browser interface.

## Commands

| Command | Purpose |
| --- | --- |
| `omakase recommend -u <user>` | Prepare a recommendation menu |
| `omakase models --llm-type <provider>` | Discover live models for a provider |
| `omakase web` | Start the browser interface |
| `omakase mcp` | Run the stdio MCP server for AI agents |
| `omakase init` | Create a starter taste profile |
| `omakase sources` | List available history sources |
| `omakase backends` | List available model backends |

Run `omakase recommend --help` for all options. See [CONTRIBUTING.md](CONTRIBUTING.md) for development and extension guidance.

## MCP server

Run `omakase mcp` to expose four zero-dependency stdio tools (`omakase_list_sources`, `omakase_list_backends`, `omakase_list_models`, and `omakase_recommend`) to any MCP-compatible client:

```json
{
  "mcpServers": {
    "omakase": {
      "command": "omakase",
      "args": ["mcp"],
      "env": {
        "OMAKASE_API_KEY": "your-provider-key"
      }
    }
  }
}
```

## Hosted deployment

Pull the prebuilt GHCR container image (`ghcr.io/jhinxdev/omakase:latest`) or build locally with Compose. The stack runs Omakase as a stateless BYOK container on port `8765` with zero database volumes or stored user secrets. To enable one or more OpenWebUI instances on the hosted counter, set `OMAKASE_OPENWEBUI_ALLOWED_ORIGINS` to a comma-separated list of exact HTTPS origins (for example, `https://models.example.com`):

```bash
docker compose up -d
# Or build from local source:
OMAKASE_SOURCE_COMMIT=$(git rev-parse HEAD) docker compose up -d --build
```

## Scope

This public repository is strictly the stateless Bring-Your-Own-Key recommendation engine, CLI, web counter, and stdio MCP server. For a full self-hosted anime, movie, and TV media hub with web/tvOS/iOS players, see [Omakase Plus](https://github.com/JhinxDev/omakase-plus), which runs as a separate application and is not connected to this hosted demo.

## License

MIT. See [LICENSE](LICENSE).
