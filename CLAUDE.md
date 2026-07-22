# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## What this is

**Portkey CLI** (`portkey`) — a zero-dependency-heavy Node.js CLI that wires up AI coding
agents (**Claude Code**, **OpenAI Codex**, and **Cursor** for skills) to the
[Portkey](https://portkey.ai) AI gateway. It configures gateway routing, adds MCP servers, and
syncs team "skills" (Portkey Prompt Partials → local `SKILL.md` files).

The published npm package is named `portkey`; the binary is `portkey` (see `package.json` `bin`).
Users typically run it via `npx portkey`.

## Tech stack & conventions

- **Runtime:** Node.js `>=18.11.0`, native ESM (`"type": "module"` in `package.json`). Every
  import uses explicit `.js` extensions and `node:` prefixes for built-ins (`node:fs`, `node:path`, etc.).
- **Dependencies:** exactly one runtime dep — [`@clack/prompts`](https://github.com/bombshell-dev/clack)
  (imported as `import * as p from "@clack/prompts"`) for the interactive TUI. Dev dep: `vitest`.
  **Keep the dependency footprint minimal** — prefer Node built-ins and `fetch` (global, Node 18+)
  over adding packages.
- **No build step / no TypeScript.** Source runs directly. Do not introduce a bundler or transpiler.
- **No linter/formatter config** is checked in. Match the surrounding style: 2-space indent, double
  quotes, semicolons, and the aligned-column comment banners (`// ── Section ──`) used throughout.
- **HTTP:** use the global `fetch`. Network calls go through `fetchJSON`/helpers in `src/api.js`,
  which apply a 10s `AbortController` timeout and normalize Portkey/OpenAI error shapes.

## Repository layout

```
src/
  index.js                     # Entry point (#!/usr/bin/env node): arg parsing, routing, help, interactive picker
  utils.js                     # Shared helpers: colors/logging, JSON+settings I/O, path detection, config discovery
  api.js                       # All Portkey REST calls (providers, configs, models, MCP, skills) + connectivity test
  commands/claude-code/        # One module per command area (name is historical — also handles Codex/Cursor)
    setup.js                   # `setup` wizard — the largest/most important file; orchestrates everything
    skills.js                  # `skills sync` / `skills list` (+ exported helpers used by setup.js)
    mcp.js                     # `mcp add` / `mcp list` / `mcp remove`
    status.js                  # `status` — one-screen summary
    discover.js                # `discover`/`diagnose` — full layered config audit
    verify.js                  # `verify` — live gateway connectivity test (--probe-mcp for MCP URLs)
    uninstall.js               # `uninstall` — remove all Portkey config
    codex-config-toml.js       # Codex config.toml writers (model_provider / [model_providers.*] blocks)
    codex-mcp-toml.js          # Codex config.toml MCP writers ([mcp_servers.*] tables) + path helpers
tests/                         # vitest suite, mirrors src/ layout
  api.test.js, utils.test.js, index.test.js
  commands/{codex-config,codex-mcp,skills}.test.js
.github/workflows/publish.yml  # npm publish on GitHub Release (runs `npm ci && npm test` first)
```

**Note on the `claude-code/` directory name:** it is historical. Modules there handle **all three
agents** (Claude Code, Codex, Cursor), not just Claude Code. Don't be misled by the path.

## How commands flow

`src/index.js` is the single entry point:

1. `parseArgs(argv)` — hand-rolled flag parser (a `switch` over `raw` args). Returns a flat `args`
   object. It supports: top-level namespaces (`claude-code`, `mcp`, `skills`), bare subcommands
   (`setup`, `status`, `verify`, …) that default to the `claude-code` namespace, legacy `--setup`
   style flags (v1 backwards-compat), and option flags. **Unknown options exit with code 1.**
2. `main()` resolves the interactive picker (when no command given), applies default subcommands,
   then routes via nested `switch (args.command)` → `switch (args.subcommand)` to a `doX(args)` handler.
3. Each handler lives in `src/commands/claude-code/*.js` and is `async`, taking the parsed `args`.

**When adding a command or flag:** update the parser in `index.js`, the router in `main()`, AND
`showHelp()` (the help text is maintained by hand and tested in `tests/index.test.js`).

## Key architectural facts

- **`args` is one flat object** threaded everywhere. Behavior flags that matter across handlers:
  `--yes`/`-y` (non-interactive — auto-selects everything), `--dry-run` (preview, no writes),
  `--global`, `--skip-mcp`, `--skip-skills`, `--agent`, `--location`.
- **`src/api.js` return contract:** fetch functions return `{ data, error }` (or `{ content, error }`
  / `{ ok, ... }`) — they **never throw**; callers check `error`. Preserve this pattern.
- **Portkey 403 / permission errors:** `isLikelyPortkeyApiKeyPermissionError(msg)` +
  `portkeyApiKeyPermissionNoteBody(feature)` in `utils.js` produce user-facing hints about which
  dashboard permission toggles to enable. Wire these in whenever a new Portkey API call is added.
- **Config discovery:** `readExistingConfig()` walks project-local → project-shared → global settings
  and reverse-engineers mode/provider/config from `ANTHROPIC_CUSTOM_HEADERS`. `findProjectRoot()`
  walks up looking for `.git` (or `.claude`).
- **API-key resolution order** (used by `skills`, `mcp`, etc.):
  `args.portkeyKey` → `PORTKEY_API_KEY` → `ANTHROPIC_AUTH_TOKEN` → saved config → prompt.

### Where config gets written (important, easy to get wrong)

**Claude Code** (gateway) writes `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN`,
`ANTHROPIC_CUSTOM_HEADERS` (and optional model/alias env vars) to one of:
- `env` → shell rc file (`detectShellRc()` picks zsh/bash/fish/nu/pwsh) via a fenced
  `# ── Portkey + Claude Code ──` … `# ── End Portkey + Claude Code ──` block.
- `global` → `~/.claude/settings.json`
- `project-shared` → `.claude/settings.json` (committed)
- `project-local` → `.claude/settings.local.json` (gitignored)

**Claude Code MCP** has three scopes, all JSON (see the block comment in `utils.js`):
- `local` → `~/.claude.json` under `projects["/abs/path"].mcpServers` (private, this repo)
- `project` → `.mcp.json` at repo root (team-shared, committed)
- `user` → `~/.claude.json` root `mcpServers` (private, all projects)

**Codex** writes TOML to `.codex/config.toml` (project) or `~/.codex/config.toml` (global):
- gateway → `model_provider` + `[model_providers.portkey]` (`base_url`, `env_key = "PORTKEY_API_KEY"`,
  `wire_api` = `chat` (Chat Completions) or `responses` (OpenAI Responses API)).
- MCP → `[mcp_servers.*]` tables with `env_http_headers`. `PORTKEY_API_KEY` is exported to the shell rc.

**Skills** are written as `<skillsDir>/<slug>/SKILL.md`, where `skillsDir` per agent is:
`.claude/skills`, `.cursor/skills`, and `.agents/skills` (**Codex reads `.agents/skills`, not
`.codex/skills`**) — project-local or `~/...` when `--global`. See `AGENT_SKILLS_DIRS` in `utils.js`.

- **Idempotent writes:** file writers strip their own previously-written fenced/tagged block before
  re-writing (see `writeShellRc`, `writeCodexPortkeyBundle`, `writeCodexMcpServersToml`). Keep new
  writers idempotent the same way.
- **MCP URLs** are always the Portkey MCP gateway (`api.` → `mcp.` host swap + `/<slug>/mcp`), never
  the upstream server's own URL. Auth is always `x-portkey-api-key` (never `Authorization`).

## Development workflow

```bash
npm install            # install deps (only @clack/prompts + vitest)
npm test               # vitest run — run this before committing
npm run test:watch     # vitest watch mode

# Run the CLI locally:
node src/index.js --help
node src/index.js setup --dry-run          # preview a setup without writing
npm start -- status                        # via package script
```

- **Testing:** [Vitest](https://vitest.dev). Tests are **pure/offline** — they exercise arg parsing,
  pure helpers (`mask`, `normalizeProvider`, `sortModels`, path/settings helpers), and TOML/JSON
  writers against `os.tmpdir()`. **No network and no interactive prompts in tests.** New pure logic
  (parsers, formatters, path/scope resolution, file writers) should get a unit test; mirror the
  `tests/` layout. `prepublishOnly` runs `npm test`, so a failing suite blocks publish.
- Prefer extracting testable pure functions (like the existing exported helpers) over burying logic
  inside interactive flows.

## Conventions to follow when editing

- **Output:** use the logging helpers from `utils.js` — `ok`/`err`/`warn`/`info`/`dim` and the `c`
  color object — plus `@clack/prompts` (`p.intro`, `p.note`, `p.select`, `p.multiselect`, `p.confirm`,
  `p.spinner`). Always handle `p.isCancel(...)` and exit gracefully (`p.outro("Cancelled.")`).
- **Respect `--yes` and `--dry-run`** in any new interactive flow: `--yes` must skip all prompts with
  sensible defaults; `--dry-run` must preview and write nothing.
- **Never log full secrets** — use `mask()` for API keys in any user-facing output.
- **Cross-platform:** shell-rc and path logic already branches for fish/nu/pwsh and Windows. Preserve
  those branches when touching shell/rc/path code.
- Keep help text (`showHelp` in `index.js`) and this file in sync with new commands/flags.

## Release

Publishing is automated: creating a GitHub **Release** triggers `.github/workflows/publish.yml`,
which runs `npm ci`, `npm test`, then `npm publish --provenance --access public`. Bump the `version`
in `package.json` before releasing (it's read at runtime via `VERSION` in `utils.js` and shown in
help/output and config block headers).
