# omp-rewrite

An omp extension that adds the `/rewrite` slash command. It hands a prompt to a throwaway `prompt-rewriter` subagent on the `@smol` model role, then puts the clearer, more specific version back into the composer. With no argument, `/rewrite` toggles auto-rewrite, which rewrites every interactive prompt before it is sent.

It is for anyone who types a rough prompt and wants it tightened before the agent reads it. The subagent preserves intent and concrete details: paths, symbols, commands, error text, and versions. It fixes contextually obvious spelling errors silently. When a detail is genuinely ambiguous, it names the ambiguity inside the rewritten prompt instead of inventing requirements.

## Install

The directory holds TypeScript sources that omp loads directly. `package.json` points `omp.extensions` at `./index.ts`.

```
omp plugin link <path-to-this-directory>
```

Link once. omp loads the extension on the next start. Relink after you change `index.ts` if omp does not pick up the change on restart.

## Commands

### `/rewrite`

```
/rewrite                 # toggle auto-rewrite on or off
/rewrite <prompt text>    # rewrite this prompt once
```

Rewrite one prompt:

- The rewritten text goes into the editor only when the composer is empty. If you have started a newer draft, the draft stays and you get a warning.
- On success with an editor, the message is `Rewrite placed in the editor, just press Enter.`
- Starting a second rewrite while one runs warns `A prompt rewrite is already in progress.` and puts the prompt text back.
- On failure the message is `Rewrite failed: <message>`, and the original prompt goes back into an empty editor.
- `/rewrite <text>` with attached images warns and keeps the text in the editor, so you can reattach the images after rewriting.

Toggle auto-rewrite:

- Enabling notifies `Auto-rewrite enabled. Run /rewrite again to disable.` Disabling notifies `Auto-rewrite disabled.` A toggle that changes nothing says it is already on or off.
- Enabling on a host whose UI cannot edit text warns that prompts will be sent unchanged.

### Auto-rewrite

Auto-rewrite applies only to the main agent, and only to input from the `interactive` and `rpc` sources. It needs a UI that supports the editor.

- Input that starts with `/`, `!`, `$ `, `$$ `, or `? ` is command-like, so it is never rewritten.
- Prompts with attached images are sent as typed.
- After a rewrite lands in the editor, the next prompt you submit counts as the answer to it and is not rewritten again (`awaitingAnswer`).
- A new auto prompt aborts a running auto rewrite. Toggling auto-rewrite off aborts any running rewrite.
- If a manual rewrite is running, a new prompt is sent as typed.
- A generation counter drops results that arrive after an abort or a session change.
- When the host has no editor-capable UI, a finished rewrite is posted as a message with custom type `rewrite.result`.

Status-line indicators: `rewrite.auto` shows `Rewrite: on` while enabled, and `rewrite.work` shows `rewrite: working…` while a rewrite runs.

The `rewrite` autocomplete item shows `Rewrite: on` or `Rewrite: off` with a matching `on` or `off` state. The decorator is installed once per UI object.

## Configuration and state

No settings file, environment variable, or config key exists. Behavior is fixed in code.

Persisted state:

- Custom session entry `omp-rewrite.always`, with data `{ enabled: boolean }`, appended whenever the toggle changes.
- Restore scans the session branch in order and the last matching entry wins. With no entry, auto-rewrite is off.
- If the entry cannot be saved, the toggle still applies to the running process and a warning reports the failure.

In-memory only: `always`, `awaitingAnswer`, `generation`, the `rewriting` flag, the active `AbortController`, the origin of the run (`command` or `auto`), and the set of UIs that already carry the autocomplete decorator.

Session hooks:

- `session_start` restores state and installs the autocomplete decorator.
- `session_switch`, `session_branch`, and `session_tree` restore state.
- `session_clear` aborts a run, clears `awaitingAnswer`, and refreshes the status line. The toggle keeps its value.
- `session_shutdown` aborts a run.

## How it works

`runRewriteSubagent` builds an `AgentDefinition` named `prompt-rewriter` with model role `@smol`. The subagent gets no tools, no memory, no skills, no MCP, no LSP, no IRC, and no context files. Extension roots are explicit-only, and no extension is preloaded.

The prompt travels as a JSON string literal, so the subagent treats it strictly as data.

The system prompt asks for a Markdown answer that starts with `## Prompt` and contains only the rewritten prompt. The extension does not parse that format. It passes the whole trimmed output on, and it reports an error for an aborted run, a truncated response, a non-zero exit code, an empty response, or a subagent error.

## Files

| File | Responsibility |
| --- | --- |
| `index.ts` | The whole extension: command, input interception, subagent call, autocomplete decoration, persistence, and session hooks. |
| `package.json` | Manifest; `omp.extensions` lists `./index.ts`. |

Key symbols in `index.ts`:

- `decorateRewriteCompletionItems` (exported) sets the on/off description and state on the `rewrite` autocomplete item.
- `runRewriteSubagent` defines the `prompt-rewriter` agent and runs it through `pi.pi.runSubprocess`.
- `placeDraft` replaces composer text only when it is empty.
- `readAlwaysFromBranch` restores the toggle from session entries.
- `ompRewriteExtension` (default export) wires the state, command, input handler, status line, and session hooks.

## Development

Bundle check:

```
bun build index.ts --target=bun
```

The sources are plain TypeScript. The only runtime dependency is the omp host API (`@oh-my-pi/pi-coding-agent` types).
