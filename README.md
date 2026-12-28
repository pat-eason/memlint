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

## Handoff prompt

Paste this into your coding agent:

```text
Set up memlint for me.

1. Clone https://github.com/pat-eason/memlint into a new directory and read README.md.
2. Get Blood 0.0.25. If `blood` is already installed, run `blood toolchain install 0.0.25`.
   If not, download https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh,
   read it, run `sh install.sh --version 0.0.25` and add ~/.blood/bin to PATH.
3. In the clone, run `blood test`, then `blood build memlint.main -o bin/memlint`. Stop and report any failure.
4. Run `./bin/memlint` (or `./bin/memlint <memory folder>`) and summarize the result.
   Exit status 1 means findings in the folder, not a broken build.

Rules: memory notes are private, so keep their contents out of anything outside this session.
Do not edit or delete notes until I say which ones. Ask before putting it on PATH.
To change the code, read https://github.com/anomalyco/blood/blob/v0.0.25/skills/blood/SKILL.md first,
add a test, and work on a branch.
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
