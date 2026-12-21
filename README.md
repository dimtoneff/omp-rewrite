# omp-rewrite

Adds `/rewrite` to omp. It sends a prompt to a throwaway `prompt-rewriter` subagent and puts the clearer version back in the editor.

`omp` is oh-my-pi, and this is a plugin for it.

## Commands

| Command | What it does |
| --- | --- |
| `/rewrite` | Toggle auto-rewrite. |
| `/rewrite <prompt>` | Rewrite this prompt once. |

With auto-rewrite on, every eligible prompt is rewritten before it is sent. The next prompt after a rewrite counts as its answer and is not rewritten again.

```
/rewrite fix teh parser pls

  → Fix the parser. It fails on empty input.

  Rewrite placed in the editor, just press Enter.
```

The rewritten line is an example. Command-like input (`/`, `!`, `$`, `?`) and prompts with images are not auto-rewritten.

## Install

```bash
omp plugin link <path-to-omp-rewrite>
```
