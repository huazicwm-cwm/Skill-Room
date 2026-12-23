# TrendRadar README (English) — detail

AI/MCP analysis, Cherry Studio and other MCP client configs, HTTPS reverse-proxy and SSH-tunnel remote access, MCP FAQ, related projects, star history, and license. The MCP Inspector tool list here (14 tools) is older than the current 31 tools and 5 resources stated in the main README.

Curated companion to `README-EN.md` in this directory; open the main file first for current defaults and breaking changes.

---

## ✨ AI Analysis

TrendRadar v3.0.0 added **MCP (Model Context Protocol)** based AI analysis feature, allowing natural language conversations with news data for deep analysis. **Starting with mcp-v4.2.0, MCP also supports historical web search queries, on-demand live web search, and DeepSeek Fetch article reading** (31 MCP tools & 5 config resources).


### ⚠️ Important Notice Before Use


**Local News Data + Optional Live Web Search**

- Hotlist and RSS analysis queries your **locally accumulated news data** stored under `output/` (`news/`, `rss/`, and `search/` SQLite databases);
- When a DeepSeek API Key is configured, your AI client can also run on-demand web searches via `live_web_search` and fetch full Markdown article content via `read_article` (DeepSeek Fetch).


#### Usage Instructions:

1. **Built-in Test Data**: The `output` directory includes one week of trending news data from **December 21-27, 2025** for quick feature testing

2. **Query Limitations**:
   - ✅ Only query data within available date range (Dec 21-27, 7 days total)
   - ❌ Cannot query real-time news or future dates

3. **Getting Latest Data**:
   - Test data is for quick experience only, **recommend deploying the project yourself** to get real-time data
   - Follow [Quick Start](README-EN-detail-features-deployment-channels.md#-quick-start) to deploy and run the project
   - After accumulating news data for at least 1 day, you can query the latest trending topics

---

### 1. Quick Deployment

Cherry Studio provides GUI config interface, 5-minute quick deployment, complex parts are one-click install.

**Illustrated Deployment Tutorial**: Now updated to my WeChat Official Account (see [Support Project](README-EN-detail-history-community.md#-support-project)), reply "mcp" to get

**Detailed Deployment Tutorial**: [README-Cherry-Studio.md](README-Cherry-Studio.md)

**Deployment Mode Description**:
- **STDIO Mode (Recommended)**: One-time configuration, no need to reconfigure later. The **illustrated deployment tutorial** only demonstrates this mode's configuration.
- **HTTP Mode (Alternative)**: If STDIO mode configuration encounters issues, you can use HTTP mode. This mode's configuration is basically the same as STDIO, but only requires copy-pasting one line, less error-prone. The only thing to note is that you need to manually start the service before each use. For details, refer to the HTTP mode section at the bottom of [README-Cherry-Studio.md](README-Cherry-Studio.md).

### 2. Learning to Talk with AI

**Detailed Conversation Tutorial**: [README-MCP-FAQ.md](README-MCP-FAQ.md)

**Question Effect**:

> 💡 **Tip**: Actually not recommended to ask multiple questions at once. If your chosen AI model cannot even sequentially call as shown below, suggest switching models.

<img src="/_image/ai4.png" alt="MCP usage effect" width="600">

<br>

## 🔌 MCP Clients

TrendRadar MCP service supports standard Model Context Protocol (MCP), can connect to various AI clients supporting MCP for smart analysis.

### Supported Clients

**Note**:
- Replace `/path/to/TrendRadar` with your actual project path
- Windows paths use double backslashes: `C:\\Users\\YourName\\TrendRadar`
- Remember to restart after saving

<details>
<summary><b>👉 Click to expand: Cursor</b></summary>

#### Method 1: HTTP Mode

1. **Start HTTP Service**:
   ```bash
   # Windows
   start-http.bat

   # Mac/Linux
   ./start-http.sh
   ```

2. **Configure Cursor**:

   **Project Level Config** (Recommended):
   Create `.cursor/mcp.json` in project root:
   ```json
   {
     "mcpServers": {
       "trendradar": {
         "url": "http://localhost:3333/mcp",
         "description": "TrendRadar News Trending Aggregation Analysis"
       }
     }
   }
   ```

   **Global Config**:
   Create `~/.cursor/mcp.json` in user directory (same content)

3. **Usage Steps**:
   - Restart Cursor after saving config
   - Check connected tools in chat interface "Available Tools"
   - Start using: `Search today's "AI" related news`

#### Method 2: STDIO Mode (Recommended)

Create `.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "trendradar": {
      "command": "uv",
      "args": [
        "--directory",
        "/path/to/TrendRadar",
        "run",
        "python",
        "-m",
        "mcp_server.server"
      ]
    }
  }
}
```

</details>

<details>
<summary><b>👉 Click to expand: VSCode (Cline/Continue)</b></summary>

#### Cline Configuration

Add in Cline's MCP settings:

**HTTP Mode**:
```json
{
  "trendradar": {
    "url": "http://localhost:3333/mcp",
    "type": "streamableHttp",
    "autoApprove": [],
    "disabled": false
  }
}
```

**STDIO Mode** (Recommended):
```json
{
  "trendradar": {
    "command": "uv",
    "args": [
      "--directory",
      "/path/to/TrendRadar",
      "run",
      "python",
      "-m",
      "mcp_server.server"
    ],
    "type": "stdio",
    "disabled": false
  }
}
```

#### Continue Configuration

Edit `~/.continue/config.json`:
```json
{
  "experimental": {
    "modelContextProtocolServers": [
      {
        "transport": {
          "type": "stdio",
          "command": "uv",
          "args": [
            "--directory",
            "/path/to/TrendRadar",
            "run",
            "python",
            "-m",
            "mcp_server.server"
          ]
        }
      }
    ]
  }
}
```

**Usage Examples**:
```
Analyze recent 7 days "Tesla" popularity trend
Generate today's trending summary report
Search "Bitcoin" related news and analyze sentiment
```

</details>

<details>
<summary><b>👉 Click to expand: MCP Inspector</b> (Debug Tool)</summary>
<br>

MCP Inspector is the official debug tool for testing MCP connections:

#### Usage Steps

1. **Start TrendRadar HTTP Service**:
   ```bash
   # Windows
   start-http.bat

   # Mac/Linux
   ./start-http.sh
   ```

2. **Start MCP Inspector**:
   ```bash
   npx @modelcontextprotocol/inspector
   ```

3. **Connect in Browser**:
   - Visit: `http://localhost:3333/mcp`
   - Test "Ping Server" function to verify connection
   - Check "List Tools" returns the current tools (the list below is from an older release; the current server has 31 tools and 5 config resources, see `README-EN.md`):
     - Date Parsing: resolve_date_range
     - Basic Query: get_latest_news, get_news_by_date, get_trending_topics
     - Smart Search: search_news, search_related_news_history
     - Advanced Analysis: analyze_topic_trend, analyze_data_insights, analyze_sentiment, find_similar_news, generate_summary_report
     - System Management: get_current_config, get_system_status, trigger_crawl

</details>

<details>
<summary><b>👉 Click to expand: Other MCP-Compatible Clients</b></summary>
<br>

Any client supporting Model Context Protocol can connect to TrendRadar:

#### HTTP Mode

The startup scripts and `uv run trendradar-mcp --transport http` listen on `http://127.0.0.1:3333/mcp` by default. To listen on all IPv4 interfaces, explicitly add `--host 0.0.0.0`. For remote access, configure `MCP_HTTP_TOKEN` and an [HTTPS reverse proxy](mcp_doc/MCP_USER_GUIDE.md#远程访问). The stdio transport is unaffected.

**Basic Config Template**:
```json
{
  "name": "trendradar",
  "url": "http://localhost:3333/mcp",
  "type": "http",
  "description": "News Trending Aggregation Analysis"
}
```

#### STDIO Mode (Recommended)

**Basic Config Template**:
```json
{
  "name": "trendradar",
  "command": "uv",
  "args": [
    "--directory",
    "/path/to/TrendRadar",
    "run",
    "python",
    "-m",
    "mcp_server.server"
  ],
  "type": "stdio"
}
```

**Notes**:
- Replace `/path/to/TrendRadar` with actual project path
- Windows paths use backslash escape: `C:\\Users\\...`
- Ensure project dependencies installed (ran setup script)

</details>

### MCP Remote Access

#### HTTPS Reverse Proxy

**1. Enable authentication on the server.** Use TrendRadar MCP 5.0.0 or later. Generate a token with `python -c "import secrets; print(secrets.token_urlsafe(32))"`. Keep it out of source control.

If you run from source, set `MCP_HTTP_TOKEN` in the project root’s `.env` and restart the HTTP service. For Docker Compose, update the image and Compose file, then replace the entire placeholder below in `docker/.env` with the generated token.

```dotenv
MCP_HOST=127.0.0.1
MCP_PORT=3333
MCP_HTTP_TOKEN=<your-random-token>
```

For Docker Compose, run `docker compose up -d --force-recreate trendradar-mcp` from the `docker` directory. For either setup, test the service on the server without a token. Replace `3333` if you changed the port.

```bash
curl -i --max-time 5 http://127.0.0.1:3333/mcp
```

Verify that an unauthenticated request returns `401` and `WWW-Authenticate: Bearer` before exposing the service. Older images may ignore the variable.

**2. Forward requests through Nginx on the same host.** Add this location to an HTTPS `server` block with a valid certificate. Match the upstream port to `MCP_PORT`. Run `nginx -t` and reload Nginx after the check passes.

```nginx
location = /mcp {
    proxy_pass http://127.0.0.1:3333;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Authorization $http_authorization;
    proxy_buffering off;
    proxy_read_timeout 3600s;
}
```

**3. Connect the client.** Choose Streamable HTTP and replace the domain in `https://mcp.example.com/mcp` with yours. Send `Authorization: Bearer <token>` on every request. In a dedicated Bearer Token field, enter only the token. List the tools and try a read-only query.

#### SSH Tunnel

If your client can only accept a URL and you trust the local users on both machines, skip the HTTPS setup. Keep MCP on the VPS loopback address with no HTTP token or public proxy. Replace the SSH username and host, run the command below on the client machine and keep SSH connected. Use `http://127.0.0.1:13333/mcp` in your client.

```bash
ssh -N -L 127.0.0.1:13333:127.0.0.1:3333 user@your-vps
```

### Common Questions

<details>
<summary><b>👉 Click to expand: Q1: HTTP Service Cannot Start?</b></summary>
<br>

**Check Steps**:
1. Confirm port 3333 is not occupied:
   ```bash
   # Windows
   netstat -ano | findstr :3333

   # Mac/Linux
   lsof -i :3333
   ```

2. Check if project dependencies installed:
   ```bash
   # Re-run install script
   # Windows: setup-windows.bat or setup-windows-en.bat
   # Mac/Linux: ./setup-mac.sh
   ```

3. View detailed error logs:
   ```bash
   uv run python -m mcp_server.server --transport http --port 3333
   ```
4. Try custom port:
   ```bash
   uv run python -m mcp_server.server --transport http --port 33333
   ```

</details>

<details>
<summary><b>👉 Click to expand: Q2: Client Cannot Connect to MCP Service?</b></summary>
<br>

**Solutions**:

1. **STDIO Mode**:
   - Confirm UV path correct (run `which uv` or `where uv`)
   - Confirm project path correct and no Chinese characters
   - Check client error logs

2. **HTTP Mode**:
   - Confirm service started (visit `http://localhost:3333/mcp`)
   - Check firewall settings
   - Try using 127.0.0.1 instead of localhost

3. **General Checks**:
   - Restart client application
   - Check MCP service logs
   - Use MCP Inspector to test connection

</details>

<details>
<summary><b>👉 Click to expand: Q3: Tool Call Failed or Returns Error?</b></summary>
<br>

**Possible Reasons**:

1. **Data Does Not Exist**:
   - Confirm crawler has run (have output directory data)
   - Check query date range has data
   - Check available dates in output directory

2. **Parameter Error**:
   - Check date format: `YYYY-MM-DD`
   - Confirm correct platform ID: `zhihu`, `weibo`, etc.
   - See parameter descriptions in tool docs

3. **Config Issues**:
   - Confirm `config/config.yaml` exists
   - Confirm `config/frequency_words.txt` exists
   - Check config file format is correct

</details>

<br>

## 📚 Related Projects

> **4 Related Articles** (Chinese):

- [Comment here for mobile Q&A by project author](https://mp.weixin.qq.com/s/KYEPfTPVzZNWFclZh4am_g)
- [Breaking 1000 stars in 2 months - My GitHub project promotion experience](https://mp.weixin.qq.com/s/jzn0vLiQFX408opcfpPPxQ)
- [Important notes for running this project via GitHub fork](https://mp.weixin.qq.com/s/C8evK-U7onG1sTTdwdW2zg)
- [How to write WeChat Official Account or news articles based on this project](https://mp.weixin.qq.com/s/8ghyfDAtQZjLrnWTQabYOQ)

> **AI Development**:
- If you have niche requirements, you can develop based on my project yourself, even with zero programming experience
- All my open-source projects use my own **AI-assisted software** to improve development efficiency, this tool is now open-source
- **Core Function**: Quickly filter project code to feed AI, you just need to add personal requirements
- **Project Address**: https://github.com/sansan0/ai-code-context-helper

### Other Projects

> 📍 Chairman Mao's Footprint Map - Interactive dynamic display of complete trajectory 1893-1976. Welcome comrades to contribute data

- https://github.com/sansan0/mao-map

> Bilibili Comment Data Visualization Analysis Software

- https://github.com/sansan0/bilibili-comment-analyzer


## Star History

<a href="https://www.star-history.com/?type=date&repos=sansan0%2Ftrendradar">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=sansan0/trendradar&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=sansan0/trendradar&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=sansan0/trendradar&type=date&legend=top-left" />
 </picture>
</a>

<br>

## 📄 License

GPL-3.0 License

---

<div align="center">

[🔝 Back to Top](README-EN.md)

</div>
