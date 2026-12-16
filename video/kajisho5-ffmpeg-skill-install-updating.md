# ffmpeg-skill — install, updating, troubleshooting


## Install

Install routes; each is spelled out below the table. Directory-listing status changes — check before relying on it.

| Route | For | Command or link |
|---|---|---|
| npm | Claude Code, Cursor, Codex skills folders | `npx ffmpeg-skill` ([npmjs.com/package/ffmpeg-skill](https://www.npmjs.com/package/ffmpeg-skill)) |
| Claude Code plugin | Claude Code 2.1.275 or later (2.1.69 to 2.1.274: the two commands below) | `/plugin install ffmpeg-skill --marketplace kajisho5/ffmpeg-skill` |
| Codex plugin | Codex CLI | `codex plugin marketplace add kajisho5/ffmpeg-skill --sparse .claude-plugin`, then `codex plugin add ffmpeg-skill@ffmpeg-skill` |
| Gemini CLI extension | Gemini CLI | `gemini extensions install https://github.com/kajisho5/ffmpeg-skill` |
| MCP server | clients without a shell | `npx -y ffmpeg-skill mcp` (see the contract/MCP/doctor detail file) |
| MCP Registry | clients that install from the registry | `io.github.kajisho5/ffmpeg-skill` ([entry](https://registry.modelcontextprotocol.io/v0/servers/io.github.kajisho5%2Fffmpeg-skill/versions/latest)); the release workflow publishes a new version there after npm, and a failed registry step leaves the entry on the previous version |
| GitHub release | a pinned copy | [releases](https://github.com/kajisho5/ffmpeg-skill/releases) |

Directory listings, as last recorded in this document: not listed yet. The Claude plugin directory accepts a plugin that ships scripts or programs only from an organization Anthropic has marked Verified, and there is no way to ask for that yet, so the submission is on hold (the tools are Python files; a text-only build would install nothing that runs). The Cursor Marketplace, the Gemini CLI extension gallery and Glama are submitted and waiting on their review or crawl. This table gains a row when a listing goes live; until then the routes above are the whole list.

```bash
npx ffmpeg-skill              # Claude Code   → ~/.claude/skills/ffmpeg-skill
npx ffmpeg-skill --cursor     # Cursor        → ~/.cursor/skills/ffmpeg-skill
npx ffmpeg-skill --codex      # Codex         → ~/.agents/skills/ffmpeg-skill (Cursor reads this location too)
npx ffmpeg-skill --all        # all three
npx ffmpeg-skill setup        # every agent found on this machine, plus FFmpeg when missing, then doctor
npx ffmpeg-skill --project    # this project  → ./.claude/skills/ffmpeg-skill
npx ffmpeg-skill --dir ./my-skills
npx ffmpeg-skill --uninstall  # remove from the selected targets (--codex also clears the older ~/.codex/skills location)
```

As a Claude Code plugin (no Node needed, updates with `claude plugin update`). This repository is its own plugin marketplace:

```bash
/plugin install ffmpeg-skill --marketplace kajisho5/ffmpeg-skill      # in Claude Code 2.1.275 or later
claude plugin marketplace add kajisho5/ffmpeg-skill --sparse .claude-plugin   # 2.1.69 to 2.1.274: add the marketplace,
claude plugin install ffmpeg-skill@ffmpeg-skill                               # then install from it
```

The same repository installs as a plugin in two more hosts (checked against Codex CLI 0.167 and Gemini CLI 0.68):

```bash
codex plugin marketplace add kajisho5/ffmpeg-skill --sparse .claude-plugin   # Codex: add the marketplace,
codex plugin add ffmpeg-skill@ffmpeg-skill                                   # then the plugin
gemini extensions install https://github.com/kajisho5/ffmpeg-skill   # Gemini CLI (clones the whole repository, see below)
```

An agent-agnostic marketplace at [`.agents/plugins/marketplace.json`](kajisho5__ffmpeg-skill/.agents/plugins/marketplace.json) points at the same release-built `plugin` branch directory as the Claude marketplace. Codex can add it without a sparse checkout of `.claude-plugin` (checked against Codex CLI 0.171.0):

```bash
codex plugin marketplace add kajisho5/ffmpeg-skill
codex plugin add ffmpeg-skill@ffmpeg-skill
```

Those hosts find a plugin's skill only at `skills/ffmpeg-skill/SKILL.md`, a generated copy of the root `SKILL.md` (`.github/scripts/build_plugin_skill.py`; a test fails when it is stale). A Cursor plugin manifest (`.cursor-plugin/plugin.json`) is in the repository for the Cursor Marketplace; it follows Cursor's reference and has not been through their review yet. The Codex manifest is [`.codex-plugin/plugin.json`](kajisho5__ffmpeg-skill/.codex-plugin/plugin.json); Claude and Cursor manifests are unchanged.

The plugin namespaces the skill as `ffmpeg-skill:ffmpeg-skill`. The manifests are [.claude-plugin/plugin.json](kajisho5__ffmpeg-skill/.claude-plugin/plugin.json), whose version follows every release automatically, and [.claude-plugin/marketplace.json](kajisho5__ffmpeg-skill/.claude-plugin/marketplace.json) (and the matching [`.agents/plugins/marketplace.json`](kajisho5__ffmpeg-skill/.agents/plugins/marketplace.json)), which name the `ffmpeg-skill/` directory of the `plugin` branch: the 2.7 MB a running skill reads, rebuilt by every release, and not the 28 MB repository. `--sparse .claude-plugin` keeps the Claude marketplace checkout small as well (measured at 3.4.0: 1.1 MB instead of 50 MB in Claude Code 2.1.322, 2.2 MB instead of 66 MB in Codex 0.167); without it the install is the same and only that checkout is larger. A `git-subdir` source needs Claude Code 2.1.69 or later (2.1.288 or later where git is older than 2.39, such as Ubuntu 22.04, by Claude Code's changelog; not run here); on anything older, update Claude Code or use `npx ffmpeg-skill`. Before 2.17.1 the README's one-line `claude plugin install kajisho5/ffmpeg-skill` could not work, because there was no marketplace file.

Gemini CLI is the exception to that size: `gemini extensions install` with a repository URL clones the default branch, so that install is the whole repository (about 28 MB: tests, evals, the demo gallery), not the plugin branch. It works, and it is the only route here that copies more than the skill needs.

Without Node: clone this repository and copy `SKILL.md`, `package.json`, `LICENSE`, `scripts/`, `templates/`, `mcp/`, `references/` and the one file `docs/contract.md` into your agent's skills directory. That is the set `npx ffmpeg-skill` installs, plus `references/process-pitfalls.md`, a maintainer diary the package leaves out. Do not copy the rest of `docs/`: in a clone it is about 14 MB of demo-gallery GIFs that no tool reads. Without `templates/` no `--template` renders, and without `package.json` the contract reports its version as unknown.

After installing:

```bash
npx ffmpeg-skill doctor           # every required FFmpeg component present?
npx ffmpeg-skill contract --json  # what the agent framework will see
```

FFmpeg itself:

| OS | Command |
|----|---------|
| macOS | `brew install ffmpeg-full`, then put it on `PATH` (below). The plain `ffmpeg` formula lacks the subtitles, drawtext and zscale filters |
| Ubuntu / Debian | `sudo apt install ffmpeg` |
| Windows | `winget install Gyan.FFmpeg` |

**On macOS, `ffmpeg-full` is keg-only:** Homebrew installs it without linking it, so after `brew install ffmpeg-full` the `ffmpeg` on `PATH` is still the lean `ffmpeg` formula (often present as a dependency of another formula), or no `ffmpeg` at all. **If the `ffmpeg` on `PATH` is Homebrew's lean formula, the skill uses the `ffmpeg-full` of the same Homebrew prefix by itself** (`ffmpeg` and `ffprobe` both, from `opt/ffmpeg-full/bin`; `doctor` says so, and `doctor --json` gives `ffmpeg_path` / `ffmpeg_source`); any other `ffmpeg` on `PATH` (a tap build, MacPorts, a static download) is used as it is. With no `ffmpeg` on `PATH` at all, or to make the whole shell use it, do one of two things:

- **Put it first on `PATH`.** Add `export PATH="$(brew --prefix ffmpeg-full)/bin:$PATH"` to your shell profile. `brew --prefix ffmpeg-full` is the stable `opt/` path, so this survives upgrades, but it only reaches processes started from a shell that read the profile.
- **Link it over the lean formula:** `brew unlink ffmpeg 2>/dev/null; brew link --overwrite --force ffmpeg-full`. Every process finds this one, but `brew doctor` warns about a linked keg-only formula, and an upgrade of the lean `ffmpeg` has been seen to link the lean build back on top without a message. After upgrading, check that `command -v ffmpeg` still resolves into `ffmpeg-full`, and re-run the link if it doesn't.

### Updating

Releases are frequent (often several a week). Use the update method that matches how you installed the skill.

```bash
grep '"version"' ~/.claude/skills/ffmpeg-skill/package.json   # the version installed (Cursor: ~/.cursor/skills, Codex: ~/.agents/skills)
npm view ffmpeg-skill version                                  # the latest release
npx ffmpeg-skill@latest setup                                   # install or refresh for each detected agent home; if FFmpeg is missing, may run the system package manager
npx ffmpeg-skill@latest setup --preview                         # list skill destinations and the FFmpeg action; do not install or run doctor
npx ffmpeg-skill@latest setup --no-ffmpeg                       # install the skill without a package manager; still runs doctor (nonzero if FFmpeg is missing)
npx ffmpeg-skill@latest --cursor                                # one home agent without setup (also --claude, --codex); skips doctor
npx ffmpeg-skill@latest --project                               # run from the same project directory
npx ffmpeg-skill@latest --dir ./my-skills                        # use the same parent directory as before
```

On managed machines, start with `setup --preview` to see the selected skill directories and
the package-manager action, if any. It checks whether `ffmpeg -version` runs but does not
write skill files, run a package manager, or run `doctor`. Add `--no-ffmpeg` to preview an
installation that will not use a package manager. `npx` itself can fetch the npm package before
the preview starts. To check an already installed or unpacked package offline, run
`node /path/to/ffmpeg-skill/bin/install.js setup --preview`. Once approved, omit `--preview`
to perform the installation.

For plugin and extension installs:

| Host | Update | Uninstall |
|---|---|---|
| Claude Code | Run `claude plugin marketplace update ffmpeg-skill`, then `claude plugin update ffmpeg-skill@ffmpeg-skill`. Restart Claude Code to apply the update. | Run `claude plugin uninstall ffmpeg-skill@ffmpeg-skill`. |
| Codex CLI | On 0.167.0, run `codex plugin marketplace upgrade ffmpeg-skill`. When the configured marketplace yields an upgraded root, Codex attempts to refresh the cache for the existing configured plugin installation. | Run `codex plugin remove ffmpeg-skill@ffmpeg-skill`. |
| Gemini CLI | Run `gemini extensions update ffmpeg-skill` to pull changes from the source. | Run `gemini extensions uninstall ffmpeg-skill`. Restart the Gemini CLI session after either change. |

For a Claude Code project or local install, add the matching `--scope project` or `--scope local` to both `claude plugin update` and `claude plugin uninstall`. Before Claude Code 2.1.281, `plugin update` defaults to user scope when the flag is omitted.

On Codex CLI 0.167.0, if the marketplace is already current but the cached plugin is still old,
rerun `codex plugin add ffmpeg-skill@ffmpeg-skill` after the release reaches the `plugin` branch.
This refreshes the cache without a separate uninstall and sets the plugin to enabled in your Codex user config.

A copy made by hand (see "Without Node" above) is updated by copying the same files again from a newer clone or release, replacing the old ones.

`npx ffmpeg-skill@4.1.3` installs that exact version, for a setup that should not move. What changed between two versions is in [CHANGELOG.md](kajisho5__ffmpeg-skill/CHANGELOG.md), one short section per release. Within 4.x an update does not break a call to one of the 12 stable tools (see the requirements/development detail file).

### Troubleshooting an installed copy

Run these checks in the environment that runs the skill, not just in a separate shell. Run the first command from the directory that holds the installed copy's `scripts/`: the skill's own directory for a copy made by `npx ffmpeg-skill`, a Claude Code plugin or a copy by hand, and the plugin's top directory (the one that contains `skills/`) for the Codex plugin:

```bash
python3 scripts/_contract.py doctor --json  # from the directory that holds scripts/
npx ffmpeg-skill doctor --json              # checks the invoked npm package, not a plugin copy
```

- **It works in my terminal but not in my agent.** Compare `ffmpeg_path` and `ffprobe_path` against the binaries seen by the agent (a copy older than 3.13.0 does not report them: update it first, see [Updating](#updating)). Use both binaries from the same build, and restart the host after changing the PATH it inherits. If the direct Python command fails, check `python3 --version` (3.10 or newer); on Windows, use `python` or `py -3` if `python3` is unavailable.
- **A specific tool won't run.** In the installed copy's report, look under `tools` (for example, `tools.stabilize`) for that tool's `usable` status and any `fix` message. See the README Quick start for how to interpret the overall status.
- **The agent still uses an older version.** Use the installed copy's `version` in the report, then follow [Updating](#updating) for that installation route. A newer version reported by the npm command doesn't establish that the agent's own copy was updated.

