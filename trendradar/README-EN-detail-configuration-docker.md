# TrendRadar Docker and MCP deployment — detail

Detail for `README-EN-detail-configuration.md` §6. Images, config-file division, environment overrides, report paths, and MCP authentication live there; this file keeps command sequences and standalone-container forms.

## Directory layout required for Docker

```text
current directory/
├── config/
│   ├── config.yaml                 # Core config (required)
│   ├── frequency_words.txt         # Keyword config (required)
│   ├── timeline.yaml               # Timeline config
│   ├── ai_analysis_prompt.txt      # AI analysis prompt (optional)
│   ├── ai_translation_prompt.txt   # AI translation prompt (optional)
│   ├── ai_interests.txt            # AI interest filtering config (optional)
│   ├── ai_filter/                  # AI filter prompts
│   │   ├── prompt.txt
│   │   ├── extract_prompt.txt
│   │   └── update_tags_prompt.txt
│   └── custom/                     # User custom config (optional)
│       ├── ai/                     # Custom AI prompts
│       └── keyword/                # Custom keyword files
└── docker/
    ├── .env                        # Sensitive info + Docker-specific config
    └── docker-compose.yml          # Docker Compose orchestration file
```

## docker compose (recommended)

```bash
git clone https://github.com/sansan0/TrendRadar.git
cd TrendRadar

docker compose pull
docker compose up -d                  # all: trendradar + trendradar-mcp
docker compose up -d trendradar       # push only (after: docker compose pull trendradar)
docker compose up -d trendradar-mcp   # MCP AI analysis only (after: docker compose pull trendradar-mcp)

docker logs -f trendradar
docker logs -f trendradar-mcp
docker ps | grep trendradar
docker compose stop trendradar
docker compose stop trendradar-mcp
```

Most users need only `trendradar`; add `trendradar-mcp` for ChatGPT/Gemini-style AI dialogue analysis. The services are independent.

Update: `docker compose pull && docker compose up -d`, or manually `docker pull wantcat/trendradar:latest` and `docker pull wantcat/trendradar-mcp:latest`, then `docker compose down && docker compose up -d`.

Environment overrides not taking effect (common on NAS): edit `docker/.env` or set variables in the NAS/Synology Docker UI, then `docker compose up -d` to restart.

## Local build (developer option)

```bash
git clone https://github.com/sansan0/TrendRadar.git
cd TrendRadar
vim config/config.yaml
vim config/frequency_words.txt
cd docker
cp docker-compose-build.yml docker-compose.yml
docker compose build            # or: build trendradar / build trendradar-mcp
docker compose up -d            # or the single service
```

Default build architecture is `amd64`; for `arm64` (Apple Silicon, Raspberry Pi) run `export DOCKER_ARCH=arm64` before `docker compose build`.

## Service management

```bash
docker exec -it trendradar python manage.py status
docker exec -it trendradar python manage.py run        # crawl once, manually
docker exec -it trendradar python manage.py logs
docker exec -it trendradar python manage.py config
docker exec -it trendradar python manage.py files
docker exec -it trendradar python manage.py start_webserver
docker exec -it trendradar python manage.py stop_webserver
docker exec -it trendradar python manage.py webserver_status
docker exec -it trendradar python manage.py help
docker restart trendradar
docker stop trendradar
docker rm trendradar            # keeps data
```

Report access beyond the main file's summary: history by directory (`http://localhost:8080/2025-xx-xx/` or `/html/2025-xx-xx/`); direct file access via `open ./output/index.html` (macOS), `start ./output/index.html` (Windows), or `xdg-open ./output/index.html` (Linux); dated archives open directly, e.g. `output/html/2025-xx-xx/当日汇总.html`.

Troubleshooting: `docker inspect trendradar`, `docker logs --tail 100 trendradar`, `docker exec -it trendradar /bin/bash`, `docker exec -it trendradar ls -la /app/config/`.

## MCP service standalone

Architecture: `trendradar` (scheduled fetch + push) and `trendradar-mcp` (127.0.0.1:3333, AI analysis API) share `config/` and `output/` read-only.

Standalone container (ensure `config/` and `output/` exist in the current directory, with config files and news data, first):

```bash
# Linux/Mac
docker run -d --name trendradar-mcp \
  -p 127.0.0.1:3333:3333 \
  -v $(pwd)/config:/app/config:ro \
  -v $(pwd)/output:/app/output:ro \
  -e TZ=Asia/Shanghai \
  wantcat/trendradar-mcp:latest
```

```powershell
# Windows PowerShell
docker run -d --name trendradar-mcp `
  -p 127.0.0.1:3333:3333 `
  -v ${PWD}/config:/app/config:ro `
  -v ${PWD}/output:/app/output:ro `
  -e TZ=Asia/Shanghai `
  wantcat/trendradar-mcp:latest
```

Remote access, authentication, and the 401 verification are covered in the main file §6; Nginx/SSH-tunnel examples are in `mcp_doc/MCP_USER_GUIDE.md` (远程访问 section) and `README-EN-detail-mcp-related.md` anchors `#https-reverse-proxy`, `#ssh-tunnel`. Logs: `docker logs -f trendradar-mcp`.

Client JSON for `streamableHttp` support (Cherry Studio GUI steps are in the main file):

```json
{
  "mcpServers": {
    "trendradar": {
      "url": "http://127.0.0.1:3333/mcp",
      "type": "streamableHttp"
    }
  }
}
```

These local examples assume authentication is disabled; if enabled, configure the Bearer token / custom Authorization header in the client.
