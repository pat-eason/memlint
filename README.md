# memlint

Checks a Claude Code memory folder for drift and estimates what its index costs you each session. Written in [Blood](https://github.com/anomalyco/blood). Read only.

```sh
memlint                  # ~/.claude/memory
memlint path/to/memory
```

```
42 notes; index is 8000 bytes, about 2000 tokens per session

Links to notes that don't exist yet (1)
  deploy-notes.md -> [[rollback-steps]]
```

## Build

You'll need Blood 0.0.25 (pre-alpha) and Clang 16+; I've only built and tried it on macOS arm64.

```sh
blood test
blood build memlint.main -o bin/memlint
```

## What it checks

- Notes listed in `MEMORY.md` that are missing
- Notes in the folder that `MEMORY.md` doesn't list
- Frontmatter without `name`, `description` or `type`
- `[[links]]` to notes that don't exist (links inside backticks are ignored)
- Index lines over 220 bytes

The token figure is bytes divided by four (a rough estimate).

## Exit status

`0` when the index and folder agree, `1` when a note is missing or unlisted, `2` when the folder can't be read. Other findings are advice and don't change the status.
