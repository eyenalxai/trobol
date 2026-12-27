# Agent Tool Contract for a Native, Agent-First, Sample-Free Music System

> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.

**Date:** 2026-12-27
**Status:** Decision-ready v1 contract specification (research only; no implementation).
**Scope:** Transport-neutral contract for how agents inspect, edit, render, audition, validate, vary, and (later) live-swap a piece in a native sample-free music app. Covers operations, compact outputs, errors/hints, revisions, permissions, docs/resources, preview daemon, and a surface recommendation. Product names, binary names, and syntax below are placeholders; `v=1` is the contract version. Normative words follow RFC 2119 style. Claims marked **[inference]** are design proposals, not findings.

## Answer

**Use one transport-neutral contract, with a thin local CLI as the primary agent surface, files as the canonical store, and a small MCP stdio server as the fallback surface.** The contract is an operation envelope (`op`, `v`, `baseRev`, `args`, ids, structured errors/hints) shared by all bindings. Internally, a single-writer preview daemon owns locking, history, render jobs, cache, file watching, and audio sessions; CLI and MCP are clients over a local JSON-RPC channel, not separate implementations.

- **Primary — CLI (`music <noun> <verb> --json`)** over the daemon. It gives shell-capable agents progressive discovery (`--help`, one command at a time), pipe/script composition, exit codes, and no upfront schema load; only the commands needed enter context. It also works with agent harnesses that have no MCP client. [P10][P11][P12][P13]
- **Fallback — MCP stdio server** exposing the same v1 operations as a compact tool set plus schema/registry resources. It serves chat-only hosts and standardizes tool discovery and approval flows, but incurs upfront tool-definition context and vendor-dependent client features. Target MCP `2026-07-28` semantics: stateless requests, explicit handles, `structuredContent`/`outputSchema`, `resources`, `subscriptions/listen`, MRTR `input_required`, and the Tasks extension only when negotiated. [P1][P2][P7]
- **Files** are the canonical source of truth and universal escape hatch (diffable, inspectable, Git-friendly), not the control surface: direct file writes lack validation, locking, history, and permission enforcement. **Local RPC** is the daemon protocol under CLI/MCP and an advanced SDK surface, not the public agent interface. [S1][S2]
- **Compactness by default:** JSON on stdout, logs/progress on stderr, `detail: "concise"` defaults, paths/URIs instead of binary or docs, bounded lists with `truncated`/`nextCursor`, ≤3 actionable hints, and full artifacts only by explicit fetch. [P10][P11][P12]
- **v1 loop:** inspect → validate → edit (dry-run/commit) → preview render → audition → vary-one-thing → history/undo; preview-daemon queue cancellation and stale-result rejection are v1. Live hot-swap, live playback, remote federation, and broader exports are specified here but deferred.

## 1. Shared Envelope, IDs, and Output Rules

**Request envelope (JSON-RPC params or CLI `--json` stdin):**
```json
{"v":1,"op":"edit","project":"/abs/project","piece":"main","baseRev":"sha256:<64hex>","dryRun":false,"idemKey":"uuid","detail":"concise","waitMs":0,"args":{}}
```
- `project` defaults to cwd; `piece` defaults to the active piece. `baseRev` is required for canonical mutations, optional as a read pin for reads. `idemKey` deduplicates retried writes. `waitMs` controls async wait (CLI `--wait`/`--no-wait`).
- **Response envelope:** `{ok:true,v:1,op,status:"done|committed|dryRun|proposed|running|scheduled",rev?,data?,warnings?,hints?,truncated?,nextCursor?}` or `{ok:false,v:1,op,error,hints?}`. `data` holds operation-specific compact fields. Long operations return `status:"running"` with a durable `jobId`; `inspect` or `watch` reports state.
- **IDs:** `rev` = `sha256:<64hex>` of the canonical project snapshot (source bytes, piece sidecars, pinned library/asset hashes); no wall clock, host, or engine build in `rev`. Requests accept an unambiguous `rev` prefix ≥12 hex. `renderId` = content-addressed input hash (includes `rev`, scope, profile, engine build, seeds, effective settings); identical re-request returns the same render. `jobId`, `genId`, `txId`, `sessionId` are opaque, non-authorizing handles with documented TTLs, usable across reconnects (MCP has no protocol session; handles are ordinary arguments). [P1 §Stateful Tools][P2]
- **Musical selectors:** scope is `"whole"`, `{"bars":[a,b]}`, `{"beats":[a,b]}`, or `{"section":"id"}`; event times are exact rational bar:beat:tick plus seconds for audio alignment. Output paths are project-relative or absolute filesystem paths; artifact bytes are never inlined.
- **CLI mapping:** stdout is the JSON object (or JSONL stream for `watch`); stderr receives progress/diagnostics; human text only on a TTY without `--json`; `-` reads/writes stdin/stdout; `--no-input` forbids prompts; secrets come from files/stdin/secret store, never flags/env. Exit codes: `0` ok, `2` usage/validation, `3` stale/conflict/patch-test/outcome unknown, `4` permission/mode/policy, `5` not found, `6` timeout/cancelled/busy, `1` internal. [P12 §Basics, §Interactivity, §Environment Variables]
- **MCP mapping (2026-07-28):** each op is a tool with `inputSchema` and `outputSchema`; the compact `data` object is returned in `structuredContent` plus serialized JSON in `content[0].text`; execution failures use `isError:true` (not JSON-RPC errors) so models can self-correct, while malformed requests/unknown tools use JSON-RPC errors. Tool annotations declare `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`; clients must treat annotations as untrusted when the server is untrusted. Tool/resource lists are deterministic and paginated with TTL/cache hints. [P1 §Tools, §Data Types, §Error Handling][P2][P9]

## 2. Operation Catalog (Contract `v=1`)

| Operation | Inputs (`args`; common envelope omitted) | Compact output (`data`; illustrative keys) | Preconditions | Idempotency |
|---|---|---|---|---|
| `inspect` | `piece?`, `rev?`, `views?` (`summary,tracks,sections,patches,jobs,daemon`) | `{rev,piece,title,tempo,meter,key?,sections[],tracks[],seeds,dirty,active:{rev,genId,playback},jobs[],revision:{parent,message}}` | Project readable; parse errors return `PROJECT_INVALID` | Pure; yes |
| `events.query` | `rev?`, `scope`, `types?`, `filter?`, `limit=100` (max 1000), `cursor?` | `{rev,total,truncated,nextCursor?,events:[{id,at,dur,track,type,summary,params?}]}` | Valid rev/scope; `params` only when `detail:"detailed"` | Pure; yes |
| `explain` | `rev?`, `target:{eventId\|paramPath\|trackId\|barBeat\|findingCode}` | `{target,summary,chain:[{stage,id,kind,detail,refs}],resolvedParams?,warnings?,sourceSpan?,resourceLinks?}` | Target exists in rev | Pure; yes |
| `validate` (lint) | `rev?` or `workingTree:true`, `profiles?` (`syntax,range,style:<name>,mix`), `level?` | `{rev?,dirty,verdict:"pass\|warn\|fail",counts:{error,warn,info},diagnostics:[{code,severity,path?,span?,at?,message,hint?}],truncated}` | Parseable project; no render required | Pure; yes |
| `render.preview` | `rev?`, `scope`, `profile="preview"`, `limitSec?`, `waitMs?` | `{status,rev,renderId?,jobId?,audio?:{path,format,durSec},metrics:{lufs?,truePeakDbtp?,samplePeakDbfs?,clipRuns,nan,silenceS?,onsetP95Ms?},cached,warnings?}` | Parses and passes hard validation; writes cache only | Yes by `inputHash`; queued job deduped |
| `render.full` | `rev`, `scope="whole"`, `profile="master"`, `format="wav"` (v1), `sampleRate?`, `bitDepth?`, `waitMs?` | `{status,rev,renderId,path,sha256,bytes,format,durSec,metrics,prov:{engine,profile,seedPlan?},cached}` | Hard validation pass; export path allowlisted | Yes by `inputHash`; no rev bump |
| `render.stems` | `rev`, `scope?`, `renderId?`, `tracks?\|"all"`, `stemScope="pre-master"`, `waitMs?` | `{status,renderId,stemScope,stems:[{id,kind,path,sha256,durSec,peakDbfs,lufs?}],manifestPath}` | Same as render; stems share origin/length/tail | Yes by `inputHash` |
| `audition` | `renderId?` or `{rev,scope,profile}`, `policies?`, `stems?`, `waitMs?` | `{renderId,rev,verdict,range,durSec,levels:{lufs?,lra?,truePeakDbtp,samplePeakDbfs,plrLu?,dcMaxFs?},integrity:{clipRuns,nan,tailOk,silence},rhythm:{expected,missing,extra,onsetP95Ms?},findings:[{code,severity,at?,message,hint?}],measures:{...},audioPath?}` | Render exists or is created; measurements separate from gates | Yes by render+analyzer+policy |
| `vary` | `baseRev`, `scope`, `axis` (`rhythm\|pitch\|harmony\|patch\|fx\|mix\|arrangement`), `magnitude` (`small\|medium\|large` or 0..1), `seed?`, `render?:false`, `apply?:false`, `idemKey?` | `{baseRev,seed,candidates:[{draftRev,diff:{summary,changed:[{path,kind}]},validation:{verdict,counts},render?,delta?}],appliedRev?}` | `baseRev` current; axis supported for scope; deterministic from seed+baseRev | Same inputs+seed → same candidate; `apply:true` deduped by `idemKey`+`baseRev` |
| `edit` | `baseRev`, one of `edits?:[{op,target,expect?,value?}]`, `jsonPatch?` (RFC 6902 on `patchable` views), `sourceEdit?:{path,expectSha,replace}`, `message?`, `dryRun?`, `idemKey` | `{status,prevRev,rev?,projectedRev?,txId,diff:{stat,changed:[{path,kind}],patch?},validation:{verdict,counts},invalidated?:[...],reused?}` | `baseRev` matches current, worktree clean, patch `test`/expect passes, no validation errors | Yes by `idemKey`+`baseRev`; retry without key is a stale conflict |
| `history.list` | `piece?`, `limit=20` (max 100), `cursor?`, `since?` | `{revisions:[{rev,parent,message,author:"agent\|human\|external",txId,changed?}],nextCursor?}` | Project exists | Pure; yes |
| `history.undo` | `baseRev`, `steps=1` or `toRev`, `dryRun?`, `idemKey` | `{prevRev,rev,restoredFrom,message,txId}` | `baseRev` current; target exists; clean worktree | Creates a new append-only rev; yes by `idemKey` |
| `history.redo` | `baseRev`, `steps=1`, `dryRun?`, `idemKey` | `{prevRev,rev,reappliedFrom,message,txId}` | Redo stack available; cleared by a new edit | Creates a new rev; yes by `idemKey` |
| `cancel` (stop/cancel) | `jobIds?`, `scopes?` (`preview\|full\|audition\|playback\|all`) | `{cancelled:[...],alreadyTerminal:[...],playback:"stopped\|none",active:{rev,genId}}` | Target job/session visible to caller | Yes; cancel terminal job returns it in `alreadyTerminal` |
| `watch` | `since?` (seq), `events?` (`rev,job,render,file,playback,daemon`), `scope?`, `follow?` | Initial `{type:"sync",seq,rev,genId,playback,jobs}` then JSONL `{seq,type,rev?,jobId?,genId?,state?,...}`; overflow emits `resync` | Daemon reachable; `since` only within retained buffer | Subscription; cursor-resumable |
| `hotswap` | `rev` (committed, validated), `boundary?` (`bar\|beat\|phrase\|immediate`), `fadeMs?`, `waitMs?` | `{status:"scheduled\|applied\|rejected\|not_live",rev,genId,active:{rev,genId},boundary:{kind,at,atSec},changed:[...],fadeMs,rollbackTo}` | Permission `live`, active playback session, validated target rev; not available in read/review | Same target rev on same session returns `alreadyActive`/scheduled once |
| `docs.*` | `docs.search {q,kind?,limit=10}`, `docs.get {uri,format?}`, resource fetches | Compact hit list or resource bytes/text; see §6 | URI validates; local bundle present | Pure; yes |

**Compact response examples:**
```json
{"ok":true,"v":1,"op":"edit","status":"committed","prevRev":"sha256:…","rev":"sha256:…","txId":"tx_…","diff":{"stat":"2 logical edits, +8/-3","changed":[{"path":"tracks/kick/gain","kind":"replace"}]},"validation":{"verdict":"pass","counts":{"error":0,"warn":0,"info":0}},"invalidated":["preview:bars:1-8"]}
```
```json
{"ok":true,"v":1,"op":"audition","renderId":"sha256:…","rev":"sha256:…","verdict":"warn","range":{"bars":[17,24]},"durSec":16.0,"levels":{"lufs":-13.8,"truePeakDbtp":0.2,"samplePeakDbfs":-0.1,"clipRuns":0},"integrity":{"nan":false,"tailOk":true},"findings":[{"code":"TRUE_PEAK_CEILING","severity":"warn","at":"17:1","message":"true peak 0.2 dBTP exceeds -1.0 dBTP ceiling","hint":"lower master drive or ceiling chain by 1.2 dB"}],"measures":"dbtp-4x-192k;lufs-bs1770","audioPath":"exports/…/preview.wav"}
```
`vary` never auto-renders unless `render:true`; `render:true` returns a preview job handle/report or `renderId`. `explain` in v1 resolves static provenance (source span → clip/event → instrument/effect/bus route → resolved parameters); sample-accurate "which event caused this peak" attribution is later. [S3]

## 3. Structured Errors and Hints

```json
{"ok":false,"v":1,"op":"edit","error":{"code":"REV_CONFLICT","category":"concurrency","message":"baseRev is stale","retryable":false,"details":{"expected":"sha256:…","current":"sha256:…","changed":["tracks/lead/notes"],"worktreeDirty":false,"diff":{"stat":"…"}}},"hints":[{"code":"REBASE","message":"Inspect current state; reapply edits instead of resending","action":{"op":"inspect","args":{}},"docUri":"docs://v1/errors/REV_CONFLICT"}]}
```
- **Error object:** `code` (stable machine ID), `category` (`validation,concurrency,permission,not_found,unsupported,policy,limit,conflict,runtime,cancelled,internal`), `message` (one sentence), `retryable` (boolean), `details` (bounded structured context; spans, locations, counts, current/expected values). Add `diagnostics[]` for validation failures with `code,severity,path,span,at,message,hint`.
- **Hint object:** `{code, message, action?:{op,args}, patch?:[…], docUri?, retryAfterMs?}`. Hints are capped at 3, ordered by likelihood, and never auto-executed; `action` is a suggested next call. `docUri` must resolve offline in the bundled docs.
- **Core codes:** `INVALID_REQUEST`, `VALIDATION_FAILED`, `REV_CONFLICT`, `BASE_REV_REQUIRED`, `WORKTREE_DIRTY`, `PATCH_TEST_FAILED`, `NOT_FOUND` (include close matches), `UNSUPPORTED` (capability/axis/format), `PERMISSION_DENIED`, `MODE_REQUIRES_HUMAN`, `POLICY_VIOLATION` (e.g. sample-bearing node in sample-free profile), `LIMIT_EXCEEDED`, `BUSY` (with `retryAfterMs`), `CANCELLED`, `STALE_RESULT`, `NOT_LIVE`, `OUTCOME_UNKNOWN`, `DEPENDENCY_MISSING`, `INTERNAL`.
- **Retry rules:** never auto-retry mutations; `OUTCOME_UNKNOWN` means inspect/history or resolve by `idemKey` first. Validation errors carry specific repair locations and suggested fix values; do not dump stack traces. MCP returns these as `isError:true` tool results with the same JSON, not protocol errors, so models can self-correct. [P1 §Error Handling][P10 §Optimizing tool responses][P13 §5.1]

## 4. Revisions, Transactions, and Optimistic Concurrency

- **Canonical state:** each project revision is an immutable snapshot of source + metadata + pinned dependencies. Commits are append-only; `undo`/`redo` create new revisions rather than rewriting history. History is a linear parent chain in v1; a Git repository (or shadow Git) may store snapshots for human diff/revert, but the contract relies only on `rev`/`txId`. [S2]
- **Mutation protocol:** acquire the project lock; verify `baseRev == current` and worktree clean; parse/lower/validate; apply patch with `test`/`expect` preconditions to an in-memory document; if all succeed, write changed files via same-directory temp + fsync + atomic rename + journal/manifest pointer, append history, release lock. Any failure leaves `rev` unchanged and writes nothing. Multi-file rename is not group-atomic; the journal/pointer makes commit recoverable. [P14 §§3–5][S2]
- **`dryRun:true`:** runs the same lock-free snapshot read, preconditions, lowering, validation, and conflict check; returns `projectedRev`, diff, and diagnostics without writing or bumping `rev`. If the base changed during evaluation, return `REV_CONFLICT` (do not report a projected rev as committable).
- **Patch formats:** `edits[]` are semantic operations (e.g. `set`, `transpose`, `insertClip`, `setParam`) with `expect` preconditions; `jsonPatch` follows RFC 6902 (`add/remove/replace/move/copy/test`) and is accepted only for views flagged `patchable:true` where source spans/formatting can round-trip; otherwise reject with `UNSUPPORTED` and hint `sourceEdit`. `sourceEdit` requires `expectSha` or exact old-text precondition. [P14 §4]
- **Conflict payload (`REV_CONFLICT`):** always includes `expected`, `current`, `changed` paths (rev summary), optional bounded `diff`/`patch`, `worktreeDirty`, and whether `idemKey` was already committed. Never auto-merge or overwrite; hints offer `inspect`, `history.list`, or rebase guidance. In review mode, conflicts also list pending proposals affected. [S2]
- **Idempotency and unknowns:** mutations accept `idemKey`; the daemon stores `(client,idemKey) → result txId/rev` and returns the original result on retry. Reusing a key with a different payload returns `INVALID_REQUEST`. Without a key, a timed-out write can be resolved by checking `history.list` for the `txId`; otherwise return `OUTCOME_UNKNOWN` with an inspect hint and do not retry blindly.
- **External edits:** canonical files are watched; if on-disk bytes differ from `rev`, reads report `dirty:true`, mutations fail `WORKTREE_DIRTY` with a diff summary, and watchers emit `file.external_change`. Only an explicit import/accept (human in review; live with option) creates a revision with `author:"external"`. Direct file writes bypass API permission modes; OS sandboxing is required for untrusted agents (§5).

## 5. Permission Modes, Safety, and Local Trust

**Modes are human-controlled session state, not an agent argument.** An agent cannot grant or raise its own mode; switching requires an authenticated human control channel (UI/CLI TTY/signed local control socket). Audit logs record session, mode, op, rev, and result. Default mode is `read`.

| Capability | `read` | `review` | `live` |
|---|---|---|---|
| `inspect`, `events.query`, `explain`, `validate`, `history.list`, `watch`, docs/registry | Yes | Yes | Yes |
| `render.preview`, `audition` (measurement, cache only) | Yes | Yes | Yes |
| `render.full`, `render.stems` (artifacts in allowlisted dirs) | No | Yes | Yes |
| `vary` candidates | No | Yes | Yes |
| `edit` dry-run | No | Yes | Yes |
| Canonical commit (`edit`, `undo`, `redo`, `vary apply:true`) | No | No — produces a pending proposal; human accepts/rejects | Yes (validated, locked, undoable) |
| Agent-controlled playback / audition listening | No | No — human may audition proposals in UI | Yes only with explicit `audio.enable` grant |
| `hotswap` | No | No | Yes with live playback grant |
| `cancel` (own jobs; emergency playback stop) | Yes | Yes | Yes |

- **Allowlists and limits:** realpath-confined project roots (deny traversal/symlink escape), explicit export directories, pinned library/registry IDs + hashes, explicit audio devices, network disabled by default (opt-in registry origins), per-session op allowlist, TTL/size/CPU/RAM/polyphony/duration/concurrency/job-TTL limits. Config allowlists are cooperative; enforcement needs OS isolation.
- **Sandboxing:** canonical scores are strictly declarative (no ambient JS/eval, arbitrary code, filesystem, or network); render workers run with resource limits; libraries are content-hashed and declarative. Daemon listens on a per-user Unix socket (0600, peer credentials) or loopback with a random token file (0600); never `0.0.0.0`, never unauthenticated. If HTTP MCP is later enabled: validate `Origin`, bind localhost only, require real auth—loopback is not an auth boundary, and browser pages can reach local ports. MCP stdio servers share the user's trust domain and are not sandboxed by the protocol; launch untrusted tools in a container/OS sandbox and pass only needed mounts/tokens. [P6 §Security & Endpoint][P8 §stdio Trust Model, §Control Network Egress, §Limit Filesystem Access][P7]
- **Policy gates:** sample-free profile rejects sample references with `POLICY_VIOLATION` unless an explicit future profile permits them; no silent fallback to a sample bank. Unknown options fail loudly; validation errors block commit/render.
- **Listening safety:** no autoplay; playback requires `audio.enable`, chosen output device, and a conservative monitor gain cap. A soft/hard safety limiter is inserted on the monitor path only (never in master renders); `cancel` fades/stops playback from any mode. Warn on high true peak/loudness and long exposure; H.870-style exposure tracking is a proposed baseline to calibrate, not an established studio standard. [S4]
- **Secrets/telemetry:** secrets via files/stdin/OS secret store, not flags/env; telemetry off by default. [P12 §Environment Variables, §Analytics]

## 6. Documentation and Resource Federation

Generate all docs, autocomplete, validation metadata, schemas, and tool descriptions from one canonical registry so they cannot drift: canonical ID, aliases (resolved with warning), kind, signature/params with type/unit/range/enum/default, return type, stability/version, engine compatibility, examples with expected event hashes, and tests. [S5][S6]

| Resource | Contents | Rules |
|---|---|---|
| `docs://v1/index.json`, `docs://v1/ops/<op>.json`, `docs://v1/guide/<topic>.md`, `docs://v1/errors/<CODE>` | Compact catalog, per-op schemas/summaries, guides, error explanations | Search/fetch on demand; never injected wholesale; `NOT_FOUND` lists close matches |
| `registry://v1/ops.json`, `controls.json` (or primitives), `profiles.json`, `diagnostics.json`, `libraries.json` | Machine-readable operation and sound-design vocabulary; installed libraries and hashes | Stable IDs; units/defaults/ranges explicit; version and engine compatibility recorded |
| `schema://v1/operation.json`, `project.json`, `patch.json`, `events.json`, `audition-report.json`, `error.json` | JSON Schema 2020-12 documents bundled with the app (`$id` + `$schema`) | Offline validation; no network fetch required; additive within a major version [P1 §Data Types][P2] |
| `examples://v1/<id>.json` | Source, expected event hash, validation/audition assertions | Every example runs in CI; stale examples fail build [S6] |

- **Local-first federation:** precedence is project-local override (explicit config, namespaced ID) > pinned project libraries > app-bundled registry > opt-in remote registry. Remote sources require allowlisted HTTPS origins, pinned content hash and version, license/provenance metadata, and content-addressed caching; remote docs cannot change runtime semantics. Unknown fields are preserved; incompatible schema major fails with `DEPENDENCY_MISSING`/`UNSUPPORTED`.
- **Bindings:** CLI `docs search|get`, `schema get`, `registry get`; local RPC `docs/*`; MCP exposes the same as `resources/list`/`resources/read` (with URI templates and annotations `audience`,`priority`,`lastModified`) and returns `resource_link` blocks from tools when follow-up reading is needed. Resource reads are validated and path-sanitized; missing resources return `-32602` in current MCP. [P1 §Tool Result][P3 §Resources, §Annotations, §Error Handling][P5]
- **Progressive disclosure:** tool descriptions mention only a one-line purpose and a `docs://` pointer; detailed schemas/examples are fetched only when needed. Search returns compact hits with byte/token size estimates. [P10][P11]

## 7. Preview Daemon and Hot-Swap Lifecycle

- **Single writer:** one per-user daemon per project (auto-started, idle-exit after TTL) owns canonical writes, locks, history, cache, watcher, render queue, and audio session. CLI/MCP calls are stateless and carry explicit `project`, `rev`, `jobId`, `genId`. On crash, journal/lock recovery completes or rolls back the last transaction; cache is disposable and rebuildable; history remains authoritative.
- **Preview queue:** preview renders are debounced/coalesced per scope and prioritized above full/stems. Each request gets a monotonic `genId` (per project/session) and content-addressed `inputHash`; duplicates reuse cache. A new edit/proposal invalidates dependent scopes and **cancels superseded queued jobs**; running jobs stop cooperatively at chunk boundaries. Cancellation is best-effort but the stale result can never win: acceptance requires `inputHash` match for the requested rev/scope/profile and `genId >= activeGen`.
- **Stale results:** late/old renders may still populate the content-addressed cache, but `watch` marks them `current:false`, active preview calls never surface them as current, and explicit `audition(renderId)` includes `stale:true` versus current rev. Order by revision lineage/generation, never completion time. Progress goes to stderr/MCP progress notifications; cancellation uses job handles / MCP `notifications/cancelled` (stdio) or closing the response stream (HTTP) or extension `tasks/cancel`; cancellation races are tolerated. [P4][P7]
- **File watching:** watch directories (atomic rename replaces inodes), debounce bursts, ignore `.cache/`, `.git/`, locks/temp files, verify hashes not mtimes, and emit `resync` + full snapshot on watcher overflow. Never rely on inotify as an event log. [S2]
- **Hot-swap (live mode):** (1) a committed validated `rev` is submitted while a playback generation is active; (2) semantic diff computes changed tracks/buses/voices, leaving unchanged voices untouched; (3) only changed subgraphs are prepared ahead of the target boundary; (4) the swap occurs at the next quantized boundary (default next bar; beat/phrase/immediate optional) with a short configurable fade/crossfade to avoid clicks, preserving transport position/phase; (5) if preparation fails, times out, or the target is invalid/cancelled before the boundary, defer to the next boundary within `maxDeferMs` or reject—never partially swap; previous generation keeps playing; (6) success atomically updates `active:{rev,genId}` and emits `playback.swapped`; `rollbackTo` identifies the prior generation for explicit rollback. `cancel` mid-swap keeps the prior generation. Review-mode proposal audition uses the same scheduling only after human approval.
- **Status surfaces:** `watch` streams `sync`, `rev.committed`, `file.external_change`, `job.queued/started/cancelled/completed`, `render.completed`, `audition.completed`, `playback.started/swapped/stopped`, `resync`. `inspect` always exposes active rev/gen/playback and job states.

## 8. Primary Surface Comparison and Recommendation

| Surface | Strengths | Weaknesses / risks | Context cost | Role |
|---|---|---|---|---|
| **Files** | Canonical, diffable, Git-friendly, offline, trivially inspected | No validation, locks, optimistic concurrency, history, or permission checks; partial writes; bypasses API modes; watcher races | Agent pays only for files it reads | Source of truth + escape hatch; writes via `edit` |
| **CLI** | Shell composable, pipes/jq, exit codes, progressive `--help`, easy to eval/reproduce, works without MCP, no upfront tool list | Quoting/parsing footguns, process startup, async streaming needs `watch`, discoverability requires good help/errors | Low: load only used commands | **Primary binding** over daemon |
| **MCP stdio** | Standard discovery, resources, tool schemas, progress/cancel, approval-oriented hosts; good for chat-only clients | Clients load tool definitions upfront; result pass-through bloats context; client feature support varies (tasks/structured content/subscriptions); local stdio has same trust domain as user and no protocol sandbox | Medium–high if tool list is broad; keep compact subset | **Fallback binding**, resource-linked docs |
| **Local RPC** | Full-duplex events, cancellation, low latency, single writer, shared by CLI/MCP | Raw sockets awkward for agents; auth/binding/Origin hazards if exposed; custom clients; not shell-composable | Low for typed SDK; none for agents | Internal transport + advanced SDK |

**Recommendation:** define the contract once as JSON-RPC-style envelopes over the local daemon; ship **CLI as primary** and a **compact MCP stdio server** as fallback over the same daemon; keep files canonical and never expose an unauthenticated network port. Rationale: Anthropic reports upfront MCP tool definitions and intermediate results dominate context and that presenting APIs as code/files cut a sample from ~150k to ~2k tokens (98.7%), while CLI help/`--json` gives equivalent progressive disclosure for shell-capable agents; MCP remains the interoperability/approval path for clients without shell. [P10][P11][P12] This matches local research conclusions but converts them into a binding-neutral contract; prior-art permission gates and hash-checked edits are treated as inspiration, not verified requirements. [S1][S4]

## 9. Compact Output and Token Budget Guidance

- `detail:"concise"` is default; `"detailed"` adds params, full diffs, resolved graphs, extra metrics. Omit null/empty fields; use stable short keys; include IDs only when needed for the next call; reference artifacts by path/URI, never inline audio/base64/docs. Keep full hashes in `rev`/`renderId` fields once per response; do not echo inputs.
- Bound every list: events 100 default/1000 max, history 20/100, findings 20 plus counts, docs search 10, hints ≤3. Always set `truncated` and `nextCursor` when clipped. Sort findings by severity then musical time. Summarize diffs (`stat` + changed paths), show patch only when asked. Warnings are deduplicated codes with locations.
- Proposed per-response targets (calibrate via evals, not standards): errors ≤200 tokens; reads/validate ≤300; edit/vary ≤500; render/audition summary ≤600; hard default cap 2,000 tokens (artifacts fetched separately). Keep per-tool description+summary under ~100 tokens in MCP; use resources for depth. [P10 §Returning meaningful context, §Optimizing tool responses (25k response cap; concise 72 vs detailed 206 token example)][P11][P12]
- `render`/`audition` outputs are summaries; raw per-bar metrics, spectrograms, and event dumps are separate artifacts/resources. `audition` reports measurements/gates separately from advisory key/tempo/spectral estimates; only safety/delivery and score-alignment metrics may gate. [S3][S4]

## 10. v1 vs Later Mapping

| Operation / feature | v1 (required) | Later |
|---|---|---|
| `inspect`, `events.query`, `explain` | Basic views, paginated/filtered events, static provenance explain | Audio-causal trace (peak/onset → event → processing), streaming event dumps |
| `validate` | Syntax/range/sample-free/score-policy profiles, structured diagnostics | Broader style packs, deeper mix lint, auto-fix proposals |
| `render.preview` | Debounced daemon previews, cache, cancel, stale rejection | Live continuous preview streaming, richer preview profiles |
| `render.full`, `render.stems` | WAV master, pre-master per-track stems, manifest/metrics | FLAC/Opus/MP3, loudness-normalized deliveries, post-bus/section stems, MIDI/MusicXML/DAWproject, metadata embedding |
| `audition` | Core levels/integrity/rhythm/findings + audio path | Advisory key/tempo/chroma/HPSS/ML checks, reference comparison reports, visual artifacts |
| `vary` | One axis, one deterministic seeded candidate, optional apply | Multi-axis/parameter sweeps, multiple candidates, trial preferences, evolutionary/generative planners |
| `edit` | Semantic edits, JSON Patch with `test` on patchable views, source replace, dry-run/commit/conflict/idempotency | Branching/merge/cherry-pick, CRDT/multi-user editing, richer undo grouping |
| `history.*` | Linear append-only list/undo/redo | Branching history, selective revert, provenance UI/annotations |
| `cancel`, `watch`, status | Job cancellation, rev/job/file events, resync | Playback-position/clock telemetry, MCP Tasks/notification binding when negotiated |
| Preview daemon | Single writer, queue/coalesce/cancel/stale, watcher, cache | Multi-project service, remote daemon, live low-latency streaming |
| `hotswap` / live playback | Contract defined; not enabled in v1 | Live mode playback + quantized boundary swap/fade/rollback (v1.1) |
| Permissions/safety | read/review/live enforcement in API, allowlists, local binding, monitor cap, emergency stop | OS-sandbox installer, listening-exposure tracking, remote auth/OAuth |
| Docs/resources | Local bundled registry/schema/docs/examples, search/get, MCP resources | Signed/remote federated registries, community packs, server cards/discovery |
| Surfaces | CLI primary + daemon RPC + files; MCP stdio fallback (compact v1 tool set) | MCP Tasks/MRTR/subscriptions adaptation, remote Streamable HTTP + OAuth, SDKs |

## Evidence and Citations

Primary sources accessed 2026-12-27 unless noted. Inline citations use `[P# §Section]` for primary docs and `[S#]` for local exploratory findings (secondary, not source of truth).

- **MCP current spec is `2026-07-28`, not `2025-11-25`**: stateless requests/removed handshake and sessions; `server/discover`; `subscriptions/listen`; tasks moved to an extension; MRTR `input_required`; required `resultType`; resource-not-found `-32602`; JSON Schema 2020-12 defaults; structuredContent may be any JSON. [P2][P1]
- **MCP tools/resources fit and limits:** `outputSchema`/`structuredContent`, `isError` execution errors, untrusted annotations, deterministic tool order with TTL/cache; resources with URI templates, annotations, subscriptions, and path sanitization; stdio cancellation vs HTTP stream-close cancellation. [P1][P3][P4][P5][P6]
- **MCP security:** stdio shares the user's trust domain and provides no sandbox; config allowlists are cooperative; localhost binding is not an authentication boundary; egress/credential/filesystem isolation is the operator's job; local preference for remote when no local access is needed. [P8][P6]
- **Tool-design evidence:** consolidate workflow tools, return high-signal context, support concise/detailed response format, paginate/filter/truncate with recovery instructions, actionable errors, measure success/tool calls/tokens/errors/latency; code execution/progressive disclosure saves context and requires sandboxing/resource limits. These are vendor engineering observations, not protocol requirements. [P10][P11]
- **CLI conventions:** JSON on stdout/logs on stderr, meaningful exit codes, extensive `--help`, `--no-input`, dry-run/idempotence/crash-only recovery, `--json` for scripts, secrets via files/stdin. [P12]
- **JSON Patch/RPC semantics:** JSON-RPC 2.0 request/response/error/notification model; RFC 6902 sequential ops with `test` preconditions and atomic evaluation on failure. [P13][P14]
- **Local exploratory inputs (secondary):** prior-art tooling patterns and WebMCP permission/hash inspiration [S1]; project/cache/locking/watcher/stem proposals [S2]; audition report and gate proposals [S3]; vertical slice and feature priorities [S4]; registry/diagnostics/AST guidance [S5]; docs generation/examples-as-tests [S6]; browser-coupled, non-headless audio limitations [S7]. All require verification before implementation.

## Conflicts

- **MCP version drift.** Earlier research treated `2025-11-25` as current and described protocol sessions, HTTP GET SSE, and core experimental tasks. `2026-07-28` removes sessions/initialize/GET/resumability, replaces resource subscribe with `subscriptions/listen`, moves tasks to an extension, and requires `resultType`. The fallback binding must target `2026-07-28` with compatibility probing for older hosts; client support for extensions/features varies. [P2][P7]
- **MCP portability vs token efficiency.** MCP offers standardized discovery/approvals/resources, but Anthropic's measurements show direct tool loading and intermediate results can be very expensive, favoring code/CLI access for capable agents; MCP's client matrix and task support are uneven. This supports CLI primary + compact MCP fallback rather than MCP-only. [P10][P11][P7]
- **Permission modes are not a security boundary by themselves.** API modes can be bypassed by direct filesystem writes or a shell agent; MCP stdio is same-trust-domain and protocol-unsandboxed; loopback is reachable from browsers. Contract promises API enforcement only; real enforcement needs OS isolation/filesystem permissions. [P8][P6]
- **"Tasks" stability.** Tasks are an opt-in MCP extension (`2026-07-28`), not core; designs must work with explicit handles and polling/`inspect` even when a client never negotiates tasks. [P7][P2]
- **Cache vs freshness.** Content-addressed renders are deterministic and reusable, but a cached older render must never replace the current active generation; cache correctness and active-state freshness are separate concerns. [S2]
- **Measurement vs judgment.** Loudness/true-peak/onset/tail checks are suitable gates; key/tempo/spectral/ML estimates are advisory and profile-dependent. Thresholds in examples are proposed policy, not standards. [S3][S4]
- **Secondary prior-art claims.** WebMCP Read/Review/Live modes, stale-code hash checks, and Sonic Pi/Strudel hot-swap behavior come from exploratory secondary summaries and project pages; treat as inspiration, not verified comparative evidence. [S1]

## Not found

- No established agent-facing music tool contract, DAW tool standard, or MCP music specification was found to reuse; this is a synthesis.
- No primary evidence on optimal token budgets or ideal operation counts for music workflows; §9 numbers are proposals to validate with task evals (Anthropic's 25k cap and 72-vs-206-token example are vendor guidance). [P10]
- No verified client support matrix counts for all `2026-07-28` MCP features (structured content, subscriptions, tasks, MRTR) beyond the existence of a client matrix; feature detection/fallbacks are required. [P7]
- No primary standard for listening-exposure limits in a local music-daemon monitor path; H.870-style exposure tracking is a proposed baseline. [S4]
- No standard for musical-boundary swap latency/crossfade or partial-render cancellation guarantees; values are design parameters.
- No verified standard for “SemVer for creative revisions”; revisions here use content hashes plus monotonic lineage, not SemVer.

## Open Questions

1. Canonical edit encoding: semantic edit schema vs JSON Patch on a lossless structured view vs source-span edits; which preserves comments/formatting and minimizes agent errors?
2. Exact `rev` snapshot scope (which resolved defaults, library pins, and dependency closure are hashed) and whether `baseRev` prefixes are worth the ambiguity risk.
3. Enforcement architecture: how to sandbox shell-capable agents (read-only mounts, container, OS perms) so review/read modes are real; daemon lifecycle and multi-project behavior.
4. MCP fallback tool granularity (individual tools vs a few dispatcher tools) and how to adapt tasks/MRTR/approvals without losing CLI parity; legacy `2025-11-25` client support.
5. Token-budget calibration and detail defaults via held-out task evals (compose/vary/repair/export), including error-recovery quality.
6. Live hot-swap timing: boundary policies, lead time, fade length, defer budget, and rollback semantics for tempo maps and shared buses/sidechains.
7. Docs federation trust: signing, remote registry allowlists, local override conflict policy, and version skew between installed engine and fetched docs.
8. Preview daemon cancellation granularity and CPU/memory quotas; whether previews should run only on explicit request or eagerly after edits.
9. Undo semantics for uncommitted proposals, vary drafts, and external file edits; how review-mode acceptance maps to revisions.
10. Stem scope defaults (pre-master vs post-bus) and invalidation through shared buses/sidechains.

## References

**Primary (web; accessed 2026-12-27; sections cited inline)**

[P1] Model Context Protocol, Specification `2026-07-28` — Tools (User Interaction Model; Capabilities; Tool Result; Structured Content; Output Schema; Data Types/Tool; Error Handling; Security Considerations; Stateful Tools), https://modelcontextprotocol.io/specification/2026-07-28/server/tools.md
[P2] Model Context Protocol, Specification `2026-07-28` — Key Changes (Major changes 1–9; Minor changes 1–12), https://modelcontextprotocol.io/specification/2026-07-28/changelog.md
[P3] Model Context Protocol, Specification `2026-07-28` — Resources (Capabilities; Listing/Reading; Resource Templates; Annotations; Common URI Schemes; Error Handling; Security Considerations), https://modelcontextprotocol.io/specification/2026-07-28/server/resources.md
[P4] Model Context Protocol, Specification `2026-07-28` — Cancellation (Cancellation Flow; Transport-Specific Cancellation; Timeouts; Behavior Requirements), https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/cancellation.md
[P5] Model Context Protocol, Specification `2026-07-28` — Subscriptions (Opening a Stream; Notification Filter; Acknowledgment; Cancellation; Graceful Closure), https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/subscriptions.md
[P6] Model Context Protocol, Specification `2026-07-28` — Streamable HTTP (Security & Endpoint; Sending/Receiving; Cancellation; Request Metadata), https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http.md
[P7] Model Context Protocol, Tasks extension overview (Why not just block?; How Tasks work; When to use Tasks; lifecycle; Cancellation; Client support), https://modelcontextprotocol.io/extensions/tasks/overview.md
[P8] Model Context Protocol, Local Server Security (stdio Trust Model; Threats; Provenance; Isolated Environment; Limit Filesystem Access; Control Network Egress), https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/local-server-security.md
[P9] Model Context Protocol, Specification `2025-11-25` — Tools, Resources, Transports, Authorization, Cancellation, Progress, Tasks, and schema.ts (used only to identify version conflicts and annotation defaults: readOnlyHint false, destructiveHint true, idempotentHint false, openWorldHint true; tasks experimental), https://modelcontextprotocol.io/specification/2025-11-25/server/tools and https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks and https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/schema/2025-11-25/schema.ts
[P10] Anthropic Engineering, “Writing effective tools for agents — with agents” (2025-09-11), sections Choosing the right tools, Returning meaningful context, Optimizing tool responses (25,000-token cap; concise/detailed example), Prompt-engineering descriptions, Running an evaluation, https://www.anthropic.com/engineering/writing-tools-for-agents
[P11] Anthropic Engineering, “Code execution with MCP: Building more efficient agents” (2025-11-04), sections Excessive token consumption, Code execution with MCP (150,000→2,000 token example), Progressive disclosure, Sandbox requirement, https://www.anthropic.com/engineering/code-execution-with-mcp
[P12] Command Line Interface Guidelines (clig.dev), sections Basics, Help, Interactivity, Robustness, Future-proofing, Signals, Configuration, Environment variables, Analytics, https://clig.dev/
[P13] JSON-RPC 2.0 Specification (2010-03-26, updated 2013-01-04), sections 4 Request, 5 Response, 5.1 Error object, 6 Batch, 8 Extensions, https://www.jsonrpc.org/specification
[P14] IETF RFC 6902, “JavaScript Object Notation (JSON) Patch” (April 2013), §§3–5 (Document Structure, Operations incl. `test`, Error Handling/atomicity), https://www.rfc-editor.org/rfc/rfc6902.html

**Secondary (local exploratory research; NOT source of truth)**

[S1] `docs/research/agent-tooling-prior-art.md` — tooling landscape, WebMCP permission modes/stale checks, hot-swap/preview anecdotes, workflow lessons.
[S2] `docs/research/file-formats-determinism.md` — project layout, deterministic hashing/manifest, content-addressed caches, locking/atomic edits, JSON Patch proposal, watchers, stems, history.
[S3] `docs/research/audio-analysis-for-agents.md` — audition report schema, loudness/true-peak/tail/score-aligned checks, advisory vs gate policy, tooling.
[S4] `docs/research/music-craft-and-ideas.md` — feature priorities, first vertical slice, audition sheet, listening-safety/accessibility proposal, anti-features.
[S5] `docs/research/music-languages-for-agents.md` — strict compiler/diagnostics, canonical AST/registry, deterministic seeded operations, agent ergonomics.
[S6] `docs/research/strudel-docs-ecosystem.md` — generated registry/docs, examples-as-tests, docs drift anti-lessons, license/policy boundary.
[S7] `docs/research/strudel-app-integration.md` — browser-coupled engine/editor/persistence, headless limits, pure query/scheduler lessons.
