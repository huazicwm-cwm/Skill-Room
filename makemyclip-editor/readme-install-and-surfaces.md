# MakeMyClip Editor — install and surfaces (upstream detail)

Moved out of the package README during curation (2026-12-22). This is upstream install text for v0.7.x; on this machine it is superseded by the local isolation rules in `SKILL.md` and `来源说明.md`: locked 0.7.7 in `app/`, run `node …/dist/cli.js` directly, no `npx -y`, `MAKEMYCLIP_FFMPEG_PATH=/usr/bin/ffmpeg`, copy素材副本, dedicated workspace, whisper.cpp not installed. Open this file only for other install routes (plugins, MCP config, Desktop extension, Antigravity, ChatGPT/Codex), whisper setup, or `doctor` details.

Example gallery: https://github.com/MakeMyClip/editor/blob/main/docs/gallery.md — example scripts: https://github.com/MakeMyClip/editor/tree/main/docs/examples

## Install in 30 seconds

**As a [Claude Code](https://claude.com/claude-code) skill** (chat-driven, no global install):

```bash
npx skills add MakeMyClip/editor
```

Or install it as a **Claude Code plugin** from this repo's marketplace, inside Claude Code:

```text
/plugin marketplace add MakeMyClip/editor
/plugin install makemyclip-editor@makemyclip
```

Or as a **Codex plugin**, from your terminal:

```bash
codex plugin marketplace add MakeMyClip/editor
codex plugin add makemyclip-editor@makemyclip
```

**As a Google Antigravity plugin**

```bash
agy plugin install https://github.com/MakeMyClip/editor
agy plugin list
```

Check that `makemyclip-editor` lists the `editor` skill. With Node 24 or later installed, try asking Antigravity “Cut the pauses from talk.mp4 and export a new MP4.” The skill runs the CLI directly and needs no MCP setup. For speech captions, follow the local transcription instructions below.

**As a CLI** (for scripts and CI):

```bash
npm i -g @makemyclip/editor
clip --help
```

**As a browser UI** (dark visual timeline editor):

```bash
clip ui   # opens http://127.0.0.1:5573
```

**As a Claude Desktop extension** (one click, no Node or config file):

1. Install FFmpeg: `brew install ffmpeg` on macOS, `winget install Gyan.FFmpeg` on Windows.
2. Download [`makemyclip-editor.mcpb`](https://github.com/MakeMyClip/editor/releases/latest/download/makemyclip-editor.mcpb) and double-click it, or drag it into Claude Desktop.

Put your videos in the extension's **Media folder** (by default `Documents/MakeMyClip`); the editor reads and writes only there. The extension doesn't include FFmpeg (see [License](#license)): it finds the one Homebrew, MacPorts, winget, Scoop or Chocolatey installed, or you pick it in the extension's settings, along with the optional whisper model.

**As an MCP server** (drive it from Claude Desktop / Cursor / Codex / any MCP client — no API key, on the plan you already have):

```jsonc
// claude_desktop_config.json → "mcpServers"
{
  "makemyclip-editor": {
    "command": "npx",
    "args": ["-y", "@makemyclip/editor", "mcp"],
    "env": {
      "MAKEMYCLIP_WORKSPACE": "/path/to/your/media",
      "MAKEMYCLIP_WHISPER_MODEL": "/path/to/ggml-base.en.bin"
    }
  }
}
```

**Codex** reads the server from `~/.codex/config.toml`. Add this entry with your own paths.

```toml
[mcp_servers.makemyclip-editor]
command = "npx"
args = ["-y", "@makemyclip/editor@latest", "mcp"]
env = { MAKEMYCLIP_WORKSPACE = "/path/to/your/media", MAKEMYCLIP_WHISPER_MODEL = "/path/to/ggml-base.en.bin" }
```

Keep `@latest` when working in this repository. Without it, `npx` can select the checkout and fail with `clip: command not found`.

**ChatGPT desktop** supports editing and export in [local Codex mode](https://github.com/MakeMyClip/editor/issues/76). The app [shares the configuration](https://learn.chatgpt.com/docs/extend/mcp) above with the Codex CLI and IDE extension. In **Settings → MCP servers**, select **Restart**. In a local Codex chat, type `/mcp` to check for `makemyclip-editor`, then ask it to run `doctor`. Desktop Chat and Work remain unverified. [ChatGPT on the web](https://learn.chatgpt.com/docs/extend/mcp#use-mcp-backed-tools-in-chatgpt-web) doesn't read this local file.

It is listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.MakeMyClip/editor) as `io.github.MakeMyClip/editor`, so MCP clients that browse the registry can install it from there. The Claude Code skill auto-discovers triggers and shells out via `npx -y` on demand. The MCP server exposes the timeline tools (show / edit / check / transcribe / undo / redo / export), a `doctor` setup check and a `fonts` list of recommended caption fonts over stdio; media stays confined to `MAKEMYCLIP_WORKSPACE`, and `MAKEMYCLIP_WHISPER_MODEL` is only needed for transcription and captions. Everything runs locally and offline — no API key.

**Optional: local transcription** (for editing by transcript, removing retakes, and captions):

```bash
brew install whisper-cpp   # macOS; other platforms: https://github.com/ggml-org/whisper.cpp
export MAKEMYCLIP_WHISPER_MODEL=/path/to/ggml-base.en.bin
```

Download a model such as `ggml-base.en.bin` from [huggingface.co/ggerganov/whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp), and set `MAKEMYCLIP_WHISPER_PATH` if `whisper-cli` isn't on your `PATH`. The editor never downloads a model itself.

**Check your setup:**

```bash
npx -y @makemyclip/editor doctor   # add --json for a machine-readable report
```

It checks Node, which FFmpeg runs and whether it can draw text and captions, the workspace, a caption font, and the optional whisper.cpp and model, and prints the fix for anything missing. In Claude Desktop or another MCP client, ask "is my setup OK?" and Claude runs the same check.

---

## Another example: a product demo from screen recordings

Five screen recordings → one polished product demo. Type this into Claude Code (or Claude Desktop, via the MCP server):

> *Import these five recordings. Trim each to the most interesting 8–12 seconds. Add black title cards saying "Demo 1: Inbox", "Demo 2: Search", "Demo 3: Compose", "Demo 4: Calendar", "Demo 5: Reports" between them. Concat in order. Render to 1080p mp4.*

The agent runs roughly `ingest × 5` → `trim × 5` → `add_title_card × 5` → `concat` → `render`. The final mp4 lands in your workspace folder, every step is appended to `session.json`, and you can `⌘Z` any of it.

Or skip the chat and do it from a script:

```bash
clip ingest demo1.mp4
clip trim demo1.mp4 5 20
clip add_title_card demo1-trim.mp4 "Demo 1: Inbox"
clip concat demo1-with-card.mp4 demo2.mp4 demo3.mp4
clip render concat-output.mp4 mp4 23 fast 1920
```

Same registry, same session log, same output.

---
