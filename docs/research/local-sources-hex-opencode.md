# Local sources: `hex` and `opencode` — design lessons for a Blood-native music app

> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.

Date: 2026-12-27

Pinned commits:

- `hex` (`/home/gec/Projects/Other/hex`): `ec4ba777da1fdaa561fd2d949194d80734dcf317` — `2026-12-27 07:48:28 +0000` — `fix(windows): share every dictation shortcut's key with other apps (#4528)`
- `opencode` (`/home/gec/Projects/Other/opencode`): `e80e6c1cda08c483f9f3bc867dd8d1b2ef88014c` — `2026-12-27 09:17:21 +0100` — `fix(core): resolve plugin permission reads in the session's location (#76421)`

## Answer

`hex` is a shipped, local, native-Rust voice appliance (Clap CLI + local HTTP control API + TS SDK + read-only MCP server + shipped `SKILL.md`), useful as a prior-art reference for an agent-first native audio app: one typed CLI surface with `--json`, stable exit codes and error codes, discovery-file + bearer-token local API, skills installed into coding agents' folders, and strict separation between read-only commands and mutating commands. Its audio stack is capture/transcription-focused (cpal capture, rodio tone/audition playback, fixture WAV for tests); it is not a synthesis engine and contains no DPCM. `opencode` shows what an app must do to be usable by OpenCode agents: document the CLI in `AGENTS.md`/a `SKILL.md` with a precise `description`, expose an optional MCP server, declare permissions (`allow`/`ask`/`deny` rules, per-action resources), make output structured and bounded, and keep discovery deterministic (config/skills/commands layering, loopback service registration). Design lessons are marked **[inference]**.

## Evidence — `hex`

### What it is and stack

- Local voice dictation for macOS, Windows and Linux; "hold the key, speak, and it pastes"; on-device model, optional authenticated local API and TypeScript SDK, OpenCode rewrite/output steps (`README.md:5-12`, `README.md:152-154`, `README.md:211-214`).
- Native Rust app: Cargo package `hex`, edition 2024, Clap CLI, `cpal` capture, `rodio` playback/tones, `hound`/`symphonia`/`opuscule` audio I/O, `rquickjs` for user TypeScript transformations, `rmcp` for the MCP server, `opencode-ai` for optional remote rewrite (`Cargo.toml:1-10`, `Cargo.toml:71-160`).
- Desktop UI is Rune; CLI and shared control host are compiled on all three OSes (`AGENTS.md:15-24`, `docs/cli.md:9-20`). README carries a "Built with OpenCode" badge (`README.md:3`).

### Audio input / output, devices, testability

- Capture is one open input stream delivering `Vec<f32>` chunks with a capture clock; stream can fail, stall (4 s `STREAM_STALL_TIMEOUT`), or reconfigure; stream ownership is centralized (`src/audio/stream.rs:1-18`, `src/audio/stream.rs:38-98`).
- Device listing handles OS differences and stand-ins (Linux sound-server sources vs ALSA, Bluetooth default avoidance, lid-closed built-in mic) declared in a structured `InputDevices` (`src/audio/devices.rs:1-45`, `src/audio/open.rs:1-27`).
- Opening a selected mic retries briefly before falling back; a saved-but-unopenable mic falls back to system default while retried with backoff (`src/audio/open.rs:62-75`).
- Audio output: `open_default_output_sink()` opens the system default via rodio; workaround comments record real-device constraints (fixed 50 ms buffer rejected by some Bluetooth devices; Windows avoids cpal's default handle) (`src/audio.rs:144-182`). Output can be disabled by tests or `HEX_NO_AUDIO` (`src/audio.rs:135-142`).
- Test/benchmark hook: `HEX_AUDIO_FIXTURE=<wav>` replaces every microphone, plays real-time in 10 ms chunks, loops, timestamps samples, skips device enumeration (`src/audio/fixture.rs:1-12`, `src/audio/fixture.rs:27-36`, `src/audio/fixture.rs:95-120`). Invariant: "Never play live audio or wake displays during automated tests" (`AGENTS.md:45-47`).
- Output content is limited to UI tones, onboarding key sounds, and "Try it" microphone/effects audition playback (`src/feedback.rs:11`, `src/feedback.rs:240-266`, `src/audio/hex_microphone.rs:1105-1130`). No DPCM, sequencer, synthesis graph, or general audio rendering was found (grep for `dpcm|synthes` in `src/` matched only text/speech synthesis comments).

### Agent-facing CLI contract

- "Meant for agents and scripts as much as people, so every command takes `--json`, is idempotent, and exits with a stable code" (`docs/cli.md:3-7`).
- Exit codes: 0 ran/no-op, 1 refused/failed, 2 usage, 3 not running, 4 no speech, 130 Ctrl-C (`docs/cli.md:612-621`). Meaningful error codes: `not-running`, `outdated`, `version-mismatch`, `unknown-setting`, `read-only`, `invalid-value`, `confirmation-required`, `not-found`, `busy`, `disabled`, `feature-off`, `not-installed`, `no-speech`, `unsupported`, `failed`, `internal` (`docs/cli.md:821-868`).
- Replies are versioned (`"version": 6`) and tagged by `status` (`done`, `error`, `settings`, `models`, …); `done.changed` distinguishes no-op from change (`docs/cli.md:705-736`). Status is a structured snapshot of listener/capture/meeting/model/features/permissions (`docs/cli.md:738-790`).
- Read-only commands read files directly and never launch the app; only `start`/`restart` launch (`docs/cli.md:23-27`, `AGENTS.md:36`). Human confirmation is CLI-side (`history clear --yes`); no confirmation field on the wire (`docs/cli.md:667-701`).
- Machine-readable settings surface mirrors persisted settings 1:1; a test enforces every persisted setting has a CLI key (`docs/cli.md:869-880`, `src/control/settings.rs:1200`).
- Local API: owner-only discovery file `local-api.json` (`port`, `token`, `apiVersion`, `pid`) + bearer-authenticated `POST /control` on loopback, versioned wire protocol (`docs/cli.md:624-666`, `src/local_api/discovery.rs:14-24`). Read-only MCP and history/meetings read commands dispatch before locks/GUI/permissions (`AGENTS.md:36`).

### Skills, MCP, and OpenCode integration

- Ships `skills/hex/SKILL.md` with `name` + long trigger-oriented `description`; documents check-what-is-installed first, read-only vs mutating commands, and explicit rules ("Do not clear history without an explicit request", "Never upload…") (`skills/hex/SKILL.md:1-4`, `skills/hex/SKILL.md:159-198`).
- Skill guide recommends CLI first for shell-capable agents and MCP only "for a client without one (Claude Desktop, Cursor)"; includes exact `opencode.json` MCP config (`skills/hex/SKILL.md:110-137`).
- Skills are installed into each agent's own folder (`~/.config/opencode/skills/hex`, `~/.claude/skills`, `~/.agents/skills`, Pi), never writing through symlinks; shipped skill text is embedded in the binary and must equal the site copy (`src/agent_install.rs:1-25`, `src/agent_install.rs:150-200`).
- Hex integrates as a client of an already-running OpenCode V2 HTTP service: reads `service.json`/`service-<channel>.json` in `~/.local/state/opencode`, enforces loopback-only URLs and owner-only permissions, authenticates with Basic `opencode`+password, never starts/searches for an OpenCode binary (`docs/opencode-compatibility.md:3-23`, `docs/opencode-compatibility.md:55-64`).
- `hex mcp` is a thin, read-only MCP stdio server (`rmcp`): tools `list_meetings`, `search_transcripts`, `get_transcript`, `get_meeting_notes`, `get_chapters`, resource `hex-meeting://<id>`; tool descriptions are prose with schema annotations in `INSTRUCTIONS` and `read_only_hint = true` (`src/meeting/mcp.rs:1-3`, `src/meeting/mcp.rs:30-33`, `src/meeting/mcp.rs:136-165`; `skills/hex/SKILL.md:134-137`).
- Live audio streaming API for other local apps: `POST /streams` (16 kHz mono f32le/s16le), owner token, chunked push, SSE partial/segment/final events, lease renewal, explicit finish (`docs/streams.md:1-50`, `docs/streams.md:52-110`).
- Embedded transcription service boundary: host owns microphone permission/capture; service owns models/inference; completed audio over localhost; model download never hidden inside a transcription call (`docs/specs/local-transcription-service.md:19-52`).

### Storage, resilience, permissions, testing, packaging

- Settings persist in `settings.json` under app support dir; invalid fields default in memory, original backed up owner-only as `settings.json.unreadable-<sha256>`, non-object/invalid JSON refuses saves until restart; schema stays backward compatible (`AGENTS.md:36`, `src/app_settings/persistence.rs:1-8`).
- User scripts (`~/.config/hex/hex.config.ts`) run in embedded QuickJS; `fetch`/`node:child_process` require approval pinned to content hash; AGENTS.md/`hex.d.ts` are app-owned and rewritten (`src/personal_commands/AGENTS.md:1-12`, `src/personal_commands/trust.rs:1-30`).
- Privacy invariants: captured audio not persisted by default; event logs exclude dictated text, URLs, window titles; history is the only text store with retention caps; deletions move folders to Trash, never `rm` (`AGENTS.md:38`).
- Testing/packaging: `scripts/check` runs fmt/clippy/code-shape/nextest; UI `--snap` scenes without runtime; `HEX_AUDIO_FIXTURE` for audio; per-OS installers/packages (DMG, Inno Setup, .deb/.rpm, Homebrew, AUR, Nix) (`AGENTS.md:47-70`, `README.md:186-209`, `packaging/`).

## Evidence — `opencode`

### How tools are defined and presented to agents

- Core tool architecture: each tool is one object with `name`, options, input/output schemas, and executable behavior; permission requests carry canonical invocation context; leaves own resolution/permission/side-effect ordering (`packages/core/src/tool/AGENTS.md:17-31`).
- Built-ins, plugins, and MCP register tools through `Tool.Service.transform`; namespace flattens names to `<namespace>_<tool>`; Code Mode enabled by default, `codemode: false` keeps tool native; latest valid registration wins and disposal restores earlier (`packages/core/src/tool/AGENTS.md:34-45`).
- Shell tool is the model of a strong tool contract: purpose sentence, OS/shell, "Prefer dedicated tools over shell commands", truncation behavior, timeout/background semantics, session ID env var (`packages/core/src/tool/plugin/shell.ts:53-65`); typed input fields with descriptive docs (`:78-95`); typed structured output including `exitCode`, `signal`, `truncated`, `fullOutputPath`, `wallTimeSeconds`, combined `output` ("no separate stdout or stderr fields") (`:105-130`). Generic output bounding is applied at session runner; full output saved to a file and path returned (`packages/core/src/tool/AGENTS.md:47-50`, `packages/core/src/tool/plugin/shell.ts:59-60`).
- Skill tool: description tells the model to load a skill only when the task matches its description; input is the skill ID; returns `{directory, content}` plus model text with base directory and file list (`packages/core/src/tool/plugin/skill.ts:15-27`, `packages/core/src/skill.ts:124-139`).

### Permissions/approval

- Permission model is ordered rules `{action, resource, effect: allow|deny|ask}`; layers are last-match-wins overrides (defaults → agent → session) plus saved-approval fallback that cannot override explicit deny/allow; default result when unmatched is `ask` (`packages/schema/src/permission.ts:64-71`, `packages/core/src/permission/policy.ts:91-160`).
- Replies are `once`, `always`, `reject`; `save` lists resources that "Allow always" may persist (`packages/schema/src/permission.ts:34-52`, `packages/core/src/permission.ts:308-340`). Unattended contexts (schedules) have explicit rules, otherwise deny (`packages/core/src/permission.ts:84-90`).
- Tool-level permission action names are namespaced for MCP (`<server>_<tool>` style via `namespace`/`name`), and MCP tool calls assert permission with server resource and save scope (`packages/core/src/tool/mcp.ts:26-31`, `packages/core/src/tool/mcp.ts:105-120`). Skills are filtered from the catalog by a `skill` permission on skill ID and assert permission when loaded (`packages/core/src/skill.ts:87-88`, `packages/core/src/tool/plugin/skill.ts:52-55`).
- Config `permissions` is an ordered ruleset; `snapshots` toggles undo/revert snapshots (`packages/schema/src/config.ts:63-74`).

### Skills, instructions, config discovery

- Config discovery layers system dir, global config dir, project `.opencode`, sibling `.claude`/`.agents`, and a per-project overlay under global config; config file names are `opencode.json`/`opencode.jsonc`; managed policy via macOS plist / Windows HKLM (`packages/core/src/config/discovery.ts:13-27`, `packages/core/src/config/discovery.ts:71-110`, `packages/core/src/config/discovery.ts:140-185`).
- Skills scan directories up to depth 6 for `SKILL.md` (or top-level `.md` files); frontmatter accepts `name`, `description`, `metadata`, `disable-model-invocation`; ID comes from folder name (`packages/core/src/config/plugin/skill-scan.ts:7-42`, `packages/core/src/config/plugin/skill-file.ts:8-17`, `packages/core/src/config/plugin/skill-file.ts:38-62`).
- Skill sources: `.opencode/skill` and `.opencode/skills` under each config dir, explicit paths, or HTTP URL skills with `index.json` and per-file size/digest verification, staged/cached with atomic swap (`packages/core/src/config/plugin/skill.ts:156-175`, `packages/core/src/skill/discovery.ts:91-172`). Compatibility plugin also reads `.claude/skills` and `.agents/skills` (`packages/core/src/config/plugin/skill.ts:272-310`).
- `AGENTS.md` (or `CLAUDE.md` when no `AGENTS.md` exists) is loaded from working directory and ancestors up to project root; instructions render as `Instructions from: <path>` blocks with update/removal diffs (`packages/core/src/instruction-discovery.ts:127-154`, `packages/core/src/session/cwd-instructions.ts:23-28`).
- Built-in OpenCode skill description is a dense "use when" enumeration of every OpenCode surface, showing how descriptions drive discovery (`packages/core/src/plugin/skill.ts:24`).
- Config schema exposes `skills` (paths/URLs), `instructions` (paths/URLs), `commands` (template, description, agent, model), `mcp.servers`, `plugins`, `references` (`packages/schema/src/config.ts:96-116`, `packages/schema/src/config/mcp.ts:14-21`, `packages/schema/src/config/command.ts:8-18`).

### MCP, plugins, custom tools

- MCP config supports local (`type: "local"`, `command: string[]`, optional `cwd`, `environment`, `disabled`, `codemode`, timeouts) and remote (`url`, headers, OAuth/identity) servers; `codemode` defaults true (`packages/schema/src/mcp.ts:26-40`, `packages/schema/src/mcp.ts:55-78`). MCP client supports tools, prompts, resources, OAuth, reconnect/resilience, Skill extension, bounded startup/catalog timeouts (`packages/core/src/mcp/client.ts:45-55`, `packages/core/src/mcp/index.ts:1-30`, `packages/core/src/tool/mcp.ts:26-31`).
- Custom tools in plugins use the same shape as built-ins: `ctx.tool.transform(tools => tools.add({name, options, description, input, output, execute}))`; plugin setup can register hooks across domains and return cleanup (`packages/plugin/src/README.md:1-20`, `packages/plugin/src/README.md:150-170`).
- Plugin packages can be declared in config (`plugins` entries are package string or `{package, options}`); TUI script plugins are directories with `plugin.toml` + `init.js`/`init.ts` in a confined JS VM, TypeScript TUI plugins via `@opencode/plugin/tui` (`packages/schema/src/config/plugin.ts:8-15`, `packages/cli-rs/docs/plugins.md:1-28`).

### CLI, service discovery, storage

- CLI `opencode run` supports `--format json` alongside default; session list supports `--format table|json`; `--continue`, `--session`, `--fork`, `--worktree`, `--model`, `--agent`, `--file`, `--title`, `--archived`, permission flags (`packages/cli/src/commands/commands.ts:420-478`).
- JSON output is JSONL events on stdout (`{type, timestamp, sessionID, ...data}`), including incremental text/tool parts and a final `type: "error"` record; non-JSON mode prints plain text and suppresses partial output when stdout is not a TTY (`packages/cli/src/run/noninteractive.ts:396-430`, `packages/cli/src/run/run.ts:226-241`).
- Background service registers itself with an owner-only (`0600`) atomically renamed registration file containing `id`, `version`, `url`, `pid`, `password`; it watches the file and shuts down if replaced (`packages/cli/src/services/service-registration.ts:15-60`); config writes use temp file + rename + `0600` (`packages/cli/src/services/service-config.ts:227-240`).
- Session data lives in SQLite via Drizzle, with session/message store abstractions (`packages/core/src/database/database.ts:1-20`, `packages/core/src/session/store.ts:49-70`).

## Design lessons **[inference]**

1. **Agent tool contract.** Provide one typed operation surface with stable machine schema, explicit version, and stable error codes; return structured `{status, changed, ...}` replies and keep errors as data (code + human message + hint). Follow `hex`'s exit-code table and OpenCode's preference for tools with input/output schemas and bounded output plus a full-output path. **[inference]**
2. **CLI + skill + optional MCP.** CLI first (agents have shells), a shipped `SKILL.md` with a trigger-rich description, and a read-only or narrow MCP wrapper for clients without shells. Install skills into OpenCode/Claude/Codex/Pi folders and ship the same text in-app and on the web, with tests keeping them identical. **[inference]**
3. **Discoverability.** Ship a project `AGENTS.md` and `SKILL.md`; make `--help`, `--json`, `completions`, and a `status --json` capability report the source of truth. A `--version`/version-mismatch error should tell the agent which binary to use. **[inference]**
4. **File-based project storage.** Keep music projects as inspectable files (JSON/Blood source plus rendered artifacts) with deterministic names/content, atomic owner-only writes, and explicit schema versions; put undo/iteration history as snapshots or append-only revisions the agent can diff. OpenCode's `snapshots` config and Hex's settings backup + Trash-instead-of-delete are precedents. **[inference]**
5. **Safe iteration/undo.** Separate read-only inspection/rendering from mutating operations; require explicit confirmation only for destructive/irreversible actions (like `--yes`), move deleted artifacts to Trash, and pin script trust to content hash like Hex's `hex.config.ts` approval. **[inference]**
6. **Headless/daemon behavior.** Keep a single owner of the audio engine/model with bounded queues; allow a headless local service and a loopback control API discovered via an owner-only file with bearer token, and make read-only commands work without the app running. **[inference]**
7. **Error/hint shape.** Short stable `code`, one-sentence cause, and a concrete next command (e.g., "run `hex model install`"); report "unsupported" explicitly on OSes rather than hiding commands; distinguish no-op (`changed: false`) from failure. **[inference]**
8. **Audio device lessons from hex.** Expect hot-unplug, stalls, sample-rate renegotiation, and Bluetooth quirks; wrap device listing in a structured capability object; retry open with bounded backoff; never assume the OS default is usable; provide a deterministic audio fixture and disable live output in tests. **[inference]**

## Conflicts / Not found

- No conflict found between the two sources; they address different layers (agent host vs agent-usable app).
- `hex` has no music synthesis, DPCM, sequencer, or general output-rendering path; output is UI tones/key sounds/audition playback only.
- OpenCode's `packages/core/src/plugin/skill/opencode.md` is the shipped in-repo OpenCode guide; docs site content was not part of this local checkout beyond package docs.
- Some OpenCode comments label MCP Skills, MCP Events, and `experimental.idle` as beta/experimental; treat those as unstable.

## References

- `hex`: `README.md`, `AGENTS.md`, `docs/cli.md`, `docs/opencode-compatibility.md`, `docs/streams.md`, `docs/transcript-cli.md`, `docs/specs/local-transcription-service.md`, `docs/README.md`, `skills/hex/SKILL.md`, `skills/hex-personal-commands/SKILL.md`, `skills/hex-annotate/SKILL.md`, `src/agent_install.rs`, `src/control/cli.rs`, `src/local_api/discovery.rs`, `src/meeting/mcp.rs`, `src/audio.rs`, `src/audio/stream.rs`, `src/audio/devices.rs`, `src/audio/open.rs`, `src/audio/fixture.rs`, `src/feedback.rs`, `src/personal_commands/AGENTS.md`, `src/personal_commands/trust.rs`, `Cargo.toml`.
- `opencode`: `AGENTS.md`, `.opencode/opencode.jsonc`, `.opencode/skills/sample-skill/SKILL.md`, `packages/core/src/tool/AGENTS.md`, `packages/core/src/tool/plugin/shell.ts`, `packages/core/src/tool/plugin/skill.ts`, `packages/core/src/tool/mcp.ts`, `packages/core/src/skill.ts`, `packages/core/src/skill/discovery.ts`, `packages/core/src/config/plugin/skill.ts`, `packages/core/src/config/plugin/skill-scan.ts`, `packages/core/src/config/plugin/skill-file.ts`, `packages/core/src/config/discovery.ts`, `packages/core/src/instruction-discovery.ts`, `packages/core/src/session/cwd-instructions.ts`, `packages/core/src/permission.ts`, `packages/core/src/permission/policy.ts`, `packages/core/src/mcp/index.ts`, `packages/core/src/mcp/client.ts`, `packages/schema/src/config.ts`, `packages/schema/src/config/mcp.ts`, `packages/schema/src/config/command.ts`, `packages/schema/src/config/plugin.ts`, `packages/schema/src/mcp.ts`, `packages/schema/src/permission.ts`, `packages/plugin/src/README.md`, `packages/plugin/src/effect/README.md`, `packages/cli/src/commands/commands.ts`, `packages/cli/src/run/run.ts`, `packages/cli/src/run/noninteractive.ts`, `packages/cli/src/services/service-registration.ts`, `packages/cli/src/services/service-config.ts`, `packages/cli-rs/docs/plugins.md`, `packages/core/src/database/database.ts`, `packages/core/src/session/store.ts`.
