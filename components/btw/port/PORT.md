# Inventory: pi-btw 0.8.1

Mode: **inventory**. No Go code has been written; no behavior has been claimed as ported.

Likely kind: **1 (Pi TypeScript extension)**, with two helper modules under `extensions/` and one
SKILL.md. The oracle is the original under Pi. The SSH workspace is an adapter on a third-party
extension's public transport API (a kind-4-shaped boundary inside the kind-1 port), not a separate
port.

Pinned upstream: <https://github.com/dbachelder/pi-btw> at
`374465f0a2bd3df502c4f981405e61567d92046b` (tag `v0.8.1`). MIT, Copyright (c) 2026 Dan Bachelder.
Vendored byte-for-byte at `port/oracle/` with `core.autocrlf=false`; the LICENSE is in the same tree.

PiG checked: `pig 0.9.0`, `upstream pi: 1.7.0` from `pig version`. Node v26.13.1 in WSL. Go 1.27.4
locally. The SDK pin in this checkout is v0.9.0.

## Built-in check

`pig docs list`, `pig docs show built-in-extensions` and `pig --help` were run in an isolated HOME,
PIG_HOME and agent directory. None names `/btw`, `/side`, a side conversation, or a sub-session
extension. PiG has session commands (`/fork`, `/clone`, `/new`, `/resume`) and the Go host API has
`newSession(opts)`, `fork(entryID, opts)` and `appendEntry(type, data)`, but nothing that is the
same product. Not `skipped: built in`.

## Gap check

`pigeq gaps --ts` against the three vendored TypeScript modules:

| Source | Result |
|---|---|
| `extensions/btw.ts` | 4 PARTIAL, 0 blocking |
| `extensions/btw-extension-tools.ts` | not an extension; a library (the gap check does not apply) |
| `extensions/btw-ssh-workspace.ts` | no Go SDK gaps found |

The 4 PARTIALs in `btw.ts`: `ctx.model` (23 call sites; model metadata), `ctx.ui.setWidget` (1),
`pi.registerMessageRenderer` (1), `pi.registerProvider` (1). All need a scenario or a named
exclusion before implementation.

The scanner only sees `pi.*` and `ctx.*`. Manual reading found a larger question: the main module
imports Pi host internals that are not in the extension SDK surface — `createAgentSession`,
`SessionManager`, `createExtensionRuntime`, `ModelRuntime`, `DefaultPackageManager`,
`DefaultResourceLoader`, `SettingsManager`, and tool-definition factories. The upstream's core
behavior is a second in-process `AgentSession` with seeded messages, a chosen tool set, optional
headless extension loading, event subscriptions, prompt queues and cancellation.

PiG's Go SDK does have `Context.NewSession(opts)` and `CommandNewSessionOptions.Setup`; the SDK
source (`context.go`, `extension_runner.go`, `agent_session_runtime.go`) confirms a setup hook can
seed the new session's `SessionManager` before it starts. Those calls are **session replacement**
paths — the host switches the active session — not a hidden child session that runs concurrently
while the main turn continues. PiG also exposes `sendUserMessage`, `sendMessage`, `appendEntry`,
`setActiveTools`, `getBranch`, `getModelAuth` and `complete` (the last may be unsupported by a
given build). No public API found so far creates a standalone background child session, binds
arbitrary extension packages headlessly, or exposes another extension's SSH transport as tool
operations. Resolving whether those can be expressed only through the public SDK is the first
implementation decision.

## Observable contracts (inventory)

| ID | Upstream file and symbol | Inputs, output, side effects | Candidate Go SDK operation | Test | Disposition |
|---|---|---|---|---|---|
| C1 | `btw.ts:BTW_COMMANDS`, `dispatchBtwCommand`, `parseBtwArgs`, `parseBtwModelArgs`, `parseBtwThinkingArgs` | 10 commands, aliases, `--save`, invalid args -> status, notification, thread change | `RegisterCommand` | `btw.runtime` arg/command cases | open |
| C2 | `btw.ts:createBtwSubSession`, `buildBtwSeedState` | mode contextual/tangent/readonly -> child session with system prompt, seed messages, tools | `newSession` or `complete`; exact child session unclear | `btw.runtime` session/tool-surface cases | **open: needs SDK mapping** |
| C3 | `btw.ts:runBtw`, `executeBtw`, session event subscription | prompt -> streamed transcript, abort, prompt queue, notification; runs while main busy | in-process queue + `Complete`/`Notify` | `btw.runtime` streaming/abort/queue cases | **open: no streaming child API** |
| C4 | `btw.ts:BTW_ENTRY_TYPE`, `BTW_RESET_TYPE`, `restoreThread` | hidden entries -> thread, mode, overrides survive reload/restart and stay out of LLM context | `AppendEntry`, `Context.GetBranch`, `SetLabel` | `btw.runtime` restore cases | open |
| C5 | `btw.ts:saveVisibleBtwNote`, `registerMessageRenderer` | `--save` or no UI -> visible custom note; renderer draws `[BTW]` box, model/usage when expanded | `SendMessage` + message renderer (PARTIAL) | `btw.runtime`, `btw.sdk` | open; PARTIAL renderer |
| C6 | `btw.ts:inject`, `summarizeThread`, `sendThreadToMain`, `extractBtwHandoffThread` | thread -> full text or one-shot summary -> main as user message, queued when busy; clears thread | `SendUserMessage` with `deliverAs`, `Complete` | `btw.runtime`, `btw.sdk` | open |
| C7 | `btw.ts:resolveBtwModel`, `resolveBtwSettings`, `setBtwModelOverride`, `setBtwThinkingOverride` | model/thinking overrides, auth fallback warning, dispose on change | `GetModelInfo`, `GetModelAuth`, `GetThinkingLevel`, `SetThinkingLevel` (PARTIAL model) | `btw.runtime` override cases | open |
| C8 | `btw-extension-tools.ts:readBtwExtensionSources`, `loadBtwExtensionResources` | global/project `btw.json`, trust, path resolution, npm/git sources, dedupe, no parent reload | file IO + host process/package install | `btw.extension-tools` (11) | **open: package loader unclear** |
| C9 | `btw-ssh-workspace.ts:createBtwSshWorkspace` | parent SSH state -> remote read/grep/find/ls or read/bash/edit/write tools; disconnect and identity checks | no public Go SDK equivalent found | `btw.ssh-workspace` (5) | **open: likely exclusion/adapter** |
| C10 | `btw.ts:BtwOverlayComponent`, `ensureOverlay`, shortcuts, slash completion | overlay render, focus/width toggles, Esc, composer completion | `UI.Custom` (remote component), `RegisterShortcut` | `btw.completion` (5), many `btw.runtime` | open; TUI-only proof needed |
| C11 | `btw.ts:pi.on("context")` | filters visible BTW notes out of future main-agent context | context event handler | `btw.runtime` | open |
| C12 | `btw.ts:session_start`, `session_tree`, `session_shutdown` events | restore thread, invalidate lifecycle, dispose child and overlay | session events | `btw.runtime` | open |

## Upstream test ledger

`pigeq twins list --tests <oracle>/tests` -> `port/upstream-tests.json`: **131 titles in 5 files**.

| File | Titles |
|---|---:|
| `btw.completion` | 5 |
| `btw.extension-tools` | 11 |
| `btw.runtime` | 108 |
| `btw.sdk` | 2 |
| `btw.ssh-workspace` | 5 |

`btw.runtime` is the bulk: session creation, contextual/tangent/readonly modes, alias behavior,
transcript streaming, abort, prompt queues, persistence and restore, model/thinking overrides,
auth fallback, extension tools, SSH boundaries, inject and summarize. Every case will need a twin or
a named skip; no blanket skip is acceptable.

## Inventory conclusion

No hard "built-in" skip. Four scanner PARTIALs are manageable. The central design is the problem:
`NewSession(setup)` can seed a replacement session, but pi-btw needs a second **concurrent, hidden**
session with its own tools, events, prompt queue and cancellation while the main agent keeps
working. No public SDK API found for that, for headless arbitrary package loading, or for a remote
transport behind another extension's tool path. A faithful whole-extension port is therefore not
currently feasible without either a new Go SDK capability or approved exclusions.

Owner decision needed before `porting`:

1. Whether to fund a Go SDK capability for a background child session, or accept an approved
   exclusion for the concurrent-session behavior and approximate it with one-shot `complete`.
2. Feature boundary: all of C1-C12, or commands/state first with overlay and SSH as named
   exclusions.
3. Whether the queued row is enough for now, or whether this inventory should remain local.
