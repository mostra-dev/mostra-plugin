# Mostra for Claude

Mostra is the agent artifact runtime. Your agent writes an ordinary React page (questions, a choice between options, a plan to approve, a report, a dashboard), checks it in a headless browser, and publishes it on your machine behind a private link. People answer in the page; their answers are saved as they type and come back to the agent as results.

**Try it:** ask Claude "Show me what Mostra can do", and it builds one live page for your own work.

This plugin gives Claude the Mostra Agent Skill: how to write, verify, publish and share an artifact, and read the answers back. It also connects Mostra's remote MCP server, whose tools take Claude through the same steps from any Claude app. Where Claude has a shell, as in Claude Code, the Skill can run Mostra 1.0.3 itself, through `npx -y @mostra/cli@1.0.3` when `mostra` isn't installed.

This is the build of Mostra's plugin for Claude's directory. The full plugin, which also starts Mostra's local MCP server and installs in Claude Code, Codex, GitHub Copilot CLI, Gemini CLI, Cursor and other agents, is the root of https://github.com/mostra-dev/mostra-plugin. The `mostra` command line is the npm package `@mostra/cli`. Mostra's documentation is at https://docs.mostradev.com, and its source and issues at https://github.com/mostra-dev/mostra.

## Connecting and signing in

The plugin's one MCP server is Mostra's remote server at `https://api.mostradev.com/mcp`. The first time Claude connects to it, you sign in on the server's own page with OAuth and approve the connection. Claude then works through its tools (`artifact_create`, `artifact_verify`, `artifact_publish` and the rest), and the server receives the requests Claude makes through them. Creating, verifying and publishing a page run on a computer of yours where Mostra runs and is signed in to the same server (`mostra login`); while it's off, those tools say so, and listing pages, waiting for answers and reading them keep working. Its privacy policy: https://mostradev.com/privacy.

## What it runs, sends and fetches

The plugin has no hooks and starts no program. When Claude has a shell and follows the Skill:

- **It runs `mostra`** on your computer, or `npx -y @mostra/cli@1.0.3` where `mostra` isn't installed.
- **The first run downloads Mostra** (no account, nothing sent about you):
  - the `@mostra/cli` package from the npm registry (`registry.npmjs.org`, or the registry your npm is set to);
  - Mostra's runtime for your platform from its GitHub release (`github.com/mostra-dev/mostra/releases/download/v1.0.3/`, served from GitHub's download hosts), checked against the SHA-256 the package pins;
  - the headless Chromium that `mostra verify` renders pages in, from Playwright's download server (`cdn.playwright.dev`), checked file by file against the pins in the runtime.
- **Packages your agent's pages import** that Mostra doesn't already carry are installed from the npm registry, the first time a page needs them.
- **Pages and their server code run on your computer.** Mostra serves them on `127.0.0.1` only, behind private links. What a page or its server code does (call an API, send an email) is what your agent wrote; Mostra adds no restrictions and no network calls of its own.
- **Sharing beyond your computer happens only when asked:** `mostra share --tailnet` uses your installed Tailscale (your tailnet), and `mostra share --public` your installed Tailscale Funnel or Cloudflare's `cloudflared` (a `trycloudflare.com` address). Each share ends when stopped or when its link expires.

## Usage data

When you run `mostra` yourself, it can send anonymous usage events (the command, its outcome and duration, the Mostra version, the platform, and which agent ran it; never your pages, paths, links, answers or identity) to `https://telemetry.mostradev.com/v1/events`. In the EU, the EEA, the UK, Switzerland, and where the time zone is UTC or unknown, it asks first and sends nothing until you agree. `mostra docs telemetry` lists every event.

Turn it off with any of these: `mostra telemetry off`, `DO_NOT_TRACK=1` or `MOSTRA_TELEMETRY=0` in the environment. Mostra started by a program on your behalf (an SDK, a host application, or an MCP server a plugin starts) never sends usage data.

## License

Apache-2.0, like Mostra. See `LICENSE` and `NOTICE`.
