# omp-rewrite

An omp extension that adds the `/rewrite` slash command. It hands a prompt to a
throwaway `prompt-rewriter` subagent (running on the `@smol` model role) and puts the
clearer, more specific version back into the composer. With no argument, `/rewrite`
toggles auto-rewrite, which rewrites every interactive prompt before it is sent. The
subagent's system prompt tells it to preserve intent and concrete details, silently fix
contextually obvious spelling errors, and avoid silently guessing when a detail is
genuinely ambiguous: it mentions the ambiguity inside the rewritten prompt instead of
inventing requirements.

## Features

- `/rewrite <prompt>` rewrites one prompt through a subagent.
- `/rewrite` with no argument toggles auto-rewrite for all subsequent prompts.
- Auto-rewrite intercepts interactive and RPC input on the main agent, rewrites it, and
  marks the input handled so the original text is not sent.
- After a rewrite lands in the editor, the next submitted prompt is treated as the
  answer to it and is not auto-rewritten again (`awaitingAnswer`).
- A new auto prompt aborts an in-flight auto rewrite; toggling auto-rewrite off aborts
  any in-flight rewrite.
- A generation counter discards stale results after an abort or session change.
- Status-line indicators: `rewrite.auto` shows `Rewrite: on` while enabled, and
  `rewrite.work` shows `rewrite: working…` while a rewrite runs.
- Autocomplete for the `rewrite` slash item is decorated with `Rewrite: on/off` and a
  matching `on`/`off` state.
- Auto-rewrite state is persisted in the session as a custom entry and restored on
  start, switch, branch, and tree navigation.
- Prompts that look like commands (`/...`, `!...`, `$ ...`, `$$ ...`, `? ...`) are never
  auto-rewritten.
- Prompts with attached images are never auto-rewritten; `/rewrite` with images warns
  and keeps the prompt text in the editor so images can be reattached after rewriting.
- On hosts without an editor-capable UI, the rewritten text is posted as a message with
  custom type `rewrite.result` instead of being placed in the composer.

## Commands / Usage

### `/rewrite`

```
/rewrite                 # toggle auto-rewrite on/off
/rewrite <prompt text>    # rewrite this prompt once
```

- Toggling notifies `Auto-rewrite enabled. Run /rewrite again to disable.` or
  `Auto-rewrite disabled.` (or that it was already in that state).
- Enabling auto-rewrite on a host whose UI cannot edit text warns that prompts will be
  sent unchanged.
- A rewrite is placed in the editor only when the composer is empty. If the user has
  started a newer draft, the draft is left untouched and a warning is shown.
- On success with an editor, the message is `Rewrite placed in the editor, just press
  Enter.` for a manual rewrite, or `Prompt rewritten — press Enter to send.` for an auto
  rewrite.
- Starting a second rewrite while one runs warns `A prompt rewrite is already in
  progress.` and restores the prompt text.
- Failures notify `Rewrite failed: <message>` and put the original prompt back.

## Installation

This is a source-linked omp extension: the directory contains TypeScript sources that
omp loads directly.

```
omp plugin link <path-to-this-directory>
```

Link it once; omp reads `package.json` (`omp.extensions` points at `./index.ts`) and
loads the extension on the next start.

## Configuration & State

There are no settings files, environment variables, or config keys. Behavior is fixed
in code.

Persisted state:

- Custom session entry `omp-rewrite.always` with data `{ enabled: boolean }`, appended
  whenever the toggle changes.
- On restore, the session branch is scanned in order and the last matching entry wins;
  with no entry, auto-rewrite is off.
- In-memory only: `always`, `awaitingAnswer`, `generation`, the `rewriting` flag, the
  active `AbortController`, and whether the run came from the command or auto path.

Subagent configuration (`runRewriteSubagent`):

- Agent name `prompt-rewriter`, model role `@smol`, no tools, no memory, no skills, no
  MCP, no LSP, no IRC, no context files, and restricted tool names.
- The prompt is passed as a JSON string literal so it is treated strictly as data.
- Output must be Markdown starting with `## Prompt`; empty, truncated, aborted, or
  non-zero-exit results are reported as errors.

Lifecycle hooks:

- `session_start` restores state and installs the autocomplete decorator.
- `session_switch`, `session_branch`, `session_tree` restore state.
- `session_clear` aborts any run and clears the answer-pending flag.
- `session_shutdown` aborts any run.

## Architecture

| File | Responsibility |
| --- | --- |
| `index.ts` | The whole extension: command registration, input interception, subagent invocation, autocomplete decoration, persistence, and lifecycle hooks. |
| `package.json` | Extension manifest; `omp.extensions` lists `./index.ts`. |

Key symbols in `index.ts`:

- `decorateRewriteCompletionItems` (exported) marks the `rewrite` autocomplete item
  with its on/off description and state.
- `runRewriteSubagent` builds the `prompt-rewriter` agent definition and runs it
  through `pi.pi.runSubprocess`.
- `placeDraft` replaces composer text only when it is empty.
- `readAlwaysFromBranch` restores the toggle from session entries.
- `ompRewriteExtension` (default export) wires state, command, input handler, and
  session hooks.

## Development

Bundle check:

```
bun build index.ts --target=bun
```

The sources are plain TypeScript with no runtime dependencies beyond the omp host API
(`@oh-my-pi/pi-coding-agent` types). Relink the directory after changing `index.ts` if
omp does not pick up the change on restart.
