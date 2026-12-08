# AI Agents Configuration

Instructions for AI coding assistants working with this codebase.

## Project Context

**Nerd Dictum** is a desktop voice-to-text application built for developers and technical professionals.

### The Problem We Solve

Standard speech recognition fails for technical users because:

1. **Technical vocabulary** — Code terms like `kubectl`, `nginx`, `useState`, camelCase identifiers get mangled into common words
2. **Multilingual speech** — Developers often mix languages (English + Hebrew + Russian in one sentence)
3. **Non-standard diction** — Fast speech, mumbling, accents cause misrecognition
4. **Code dictation** — File paths, function names, CLI commands need exact preservation

### Our Solution

We use Google Gemini's multimodal model with prompts engineered for developer speech. The key insight: a language model understands context better than traditional speech-to-text, so it can preserve technical tokens instead of "correcting" them.

## Architecture

```
src/
├── main/           # Electron main process (window management, system tray, IPC)
├── preload/        # Secure bridge between main and renderer
├── renderer/       # React UI (Vite bundled)
└── lib/            # Shared utilities (audio recording, Gemini API)
```

**Data flow:**
1. User clicks button → renderer sends IPC to main
2. Main starts audio recording via native APIs
3. User clicks again → audio encoded as WAV, sent to Gemini
4. Transcript returned → copied to clipboard → UI shows success

## Working on This Codebase

### Before Any Changes

1. Read `CLAUDE.md` for detailed coding standards
2. Check `CHANGELOG.md` for recent work
3. Run `bun run dev` to understand current behavior

### Core Principles

| Principle | Rule |
|-----------|------|
| Bug fixes | Write failing test first, then fix |
| Testability | Every change needs testing instructions |
| Theming | Use CSS tokens (`--bg-*`, `--text-*`), never hardcode colors |
| Changelog | Update `CHANGELOG.md` |

### Common Tasks

**Adding features:**
1. Understand where it fits in the architecture
2. Implement with proper theming tokens
3. Add testing instructions
4. Update changelog

**Fixing bugs:**
1. Write a failing test that reproduces the bug
2. Fix the code
3. Verify test passes
4. Update changelog

**Changing transcription:**
- Prompt is in `src/lib/api/gemini.ts`
- Audio processing in `src/lib/audio/`
- Test with various speech patterns before committing

### Testing

```bash
bun run test        # Unit tests
bun run dev         # Manual testing with hot reload
```

For non-visible changes, use the `log()` function so changes can be verified.

### Git Editor Behavior

When running Git commands that may open an editor (`git rebase --continue`, merge commits, `git commit` without `-m`, etc.), always force a terminal-only editor or bypass the editor entirely.

- Prefer non-interactive forms like `git commit -m`, `git rebase --continue --no-edit`, or `GIT_EDITOR=true git rebase --continue`
- Never allow Git to open GUI editors like Xcode, VS Code, Cursor, or any desktop app during agent work
- If manual message editing is unavoidable, use a terminal editor only

### Git Commit Discipline

After completing any code, config, or documentation change, commit it immediately unless the user explicitly says not to commit yet.

- Do not leave finished work uncommitted by default
- Prefer small, focused commits with clear messages over one giant dump at the end
- If a task naturally produces multiple distinct changes, commit each completed chunk as you finish it

### Logging (Main Process)

In `src/main/main.ts`, use the `log()` function instead of `console.log/error/warn`:

```typescript
log('[Component] Message', data);
```

**Why:** `console.log` only writes to stdout, which is invisible when the app is launched via Finder/Launchpad/Login Items. The `log()` function uses `electron-log` which writes to both stdout AND a file at `~/Library/Logs/nerd-dictum/main.log`.

**Viewing logs:**
```bash
# Real-time
tail -f ~/Library/Logs/nerd-dictum/main.log

# Or open Console.app → ~/Library/Logs → nerd-dictum
```

**Format:** Use bracketed component names like `[AutoUpdater]`, `[Settings]`, `[Permissions]`.

## Technical Decisions

**Why Gemini over Whisper/other speech APIs:**
- Multimodal model understands context
- Single API for transcription + domain understanding
- Better at preserving technical tokens

**Gemini API Key:**
- Must be from a personal Gmail account, not a Google Workspace (enterprise) account
- Enterprise accounts may have restrictions that prevent API access

**Why Electron:**
- Cross-platform (macOS, Windows, Linux)
- System tray integration
- Global hotkeys
- Always-on-top floating window

## Target Users

- Multilingual developers (English/Hebrew/Russian common)
- People with non-standard speech patterns
- Anyone dictating technical content who's tired of autocorrect mangling their words

## Voice UX (diverru fork)

The fork adds an end-to-end hands-free voice flow on top of the upstream
Gemini-direct dictation:

- **Hold-to-record** (`src/main/keyboard-hook.ts`) via `uiohook-napi`. Default
  is Left Option. Silence-detection auto-stop is suppressed while the key is
  held — release ends the recording.
- **Auto-paste** the transcript via `osascript` `key code 9 using command
  down`. Cursor / VS Code accept this form (they ignore `keystroke "v"`).
  Gated by Accessibility permission and the `autoPasteEnabled` setting.
  On macOS, `src/main/macos-auto-paste.ts` snapshots every pasteboard item
  and format, then restores it 100 ms after Cmd+V dispatch if `changeCount`
  still belongs to that write. Clipboard operations are serialized; failed
  dispatch leaves the transcript for manual paste. An unreadable old clipboard
  skips snapshot restoration and still pastes the transcript. The grace period does
  not acknowledge consumption by the target application.
- **Anti-hallucination**: silence-handling rule sandwiched at top and
  bottom of the prompt; min 1 s recording duration; the renderer drops
  results that exactly echo a recent transcript or a single keyword from
  the correction dictionary. Gemini `generationConfig` is pinned to
  greedy/deterministic decoding.
- **Minimal widget** (`src/renderer/components/MinimalStrip.tsx`): a fixed
  frame; the status colour and the level live inside its inset screen. The
  level is one continuous fill scaled to the recent voice peak, with no
  segments and no peak marker.

## Local STT (Parakeet TDT v3)

- **Mode** picker in Settings (`transcriptionMode`):
  - `cloud`: audio → the provider in `cloudProvider`, the transcript is
    pasted as is. `google` uses `apiKey` / `model` (Gemini). `openai` uses
    `providerConfigs.openai` (default model `gpt-transcribe`, 16 kHz WAV
    upload, `src/lib/openai-stt.ts`); its `prompt` field carries the
    editable `transcriptionPrompt` text followed by a list of Latin-script
    terms from the stored transcript history (200 entries) plus
    `customKeywords`, about 1000 characters in all.
    With `polishEnabled` (OpenAI only) a second request, `src/lib/polish.ts`,
    rewrites the transcript by `polishPrompt`; failures keep the raw text.
  - `local`: Parakeet only, fully offline, no API key. Parakeet is loaded
    only in this mode.
- **Backend**: macOS-only Swift CLI (`swift/Sources/parakeet-bridge/main.swift`)
  built with `swift build -c release`. Uses the `FluidAudio` package which
  loads CoreML models compiled for the Apple Neural Engine — ~100× real-time
  on M-series Macs, vs ~7× for ONNX-on-CPU.
- **Lifecycle**: `src/main/parakeet-service.ts` lazy-spawns the daemon on
  first transcribe (~10 s cold), warm inferences land in 50–500 ms.
  Long-running child process speaks line-delimited JSON over stdin/stdout.
  Status (`idle` / `starting` / `ready` / `failed` + `loadDurationMs`) is
  pushed to renderer windows via `parakeet-status-change`. Settings →
  Advanced shows live status and a "Load now" button that calls
  `parakeet-load-now` to pre-warm.

## Build pipeline

`bun run build:swift` (and any of `dev`, `build`, `dev:mac:build`) calls
`scripts/build-swift.ts`, which invokes `swift build -c release` inside
`swift/`. On non-macOS platforms or without a Swift toolchain the script
silently no-ops — local STT is then unavailable but everything else still
builds.

The build artefact `swift/.build/release/parakeet-bridge` is bundled by
electron-builder via `extraResources` to `Resources/bin/parakeet-bridge`
in the packaged app.

## Native Modules and Universal macOS Builds

`uiohook-napi`, `onnxruntime-node`, and `@picovoice/pvrecorder-node` ship
prebuilds for one architecture per file. The universal-merge step in
electron-builder is configured to keep both arches via the
`singleArchFiles`/`x64ArchFiles` glob in `package.json`. When adding a new
native module touch that glob too.

The Swift `parakeet-bridge` binary is built for the host arch only;
shipping a true universal release would need a `swift build` per arch
plus `lipo`. We currently ship the host arch.
