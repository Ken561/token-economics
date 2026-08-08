---
name: context-cache
description: Build and maintain a CSV index of a project's context so an agent reads a small index instead of re-reading whole files every session. Use when asked to index a project, build a context cache, reduce repeated file reading, or when an agent keeps re-reading the same files across sessions.
license: MIT
---

# context-cache

Build a small, stable index of what's in a project, so an agent can read the index first and only open the files it actually needs.

## The idea

An agent starting fresh in a repo tends to read a lot of files to figure out what's there. Next session, it does it again. Same files, same tokens, every time.

A context index is a single small CSV holding one row per meaningful thing in the project: what it is, where it lives, what it's for, and when it last changed. The agent reads that one file, decides what's relevant, and opens only those.

The index is also stable between sessions, which means it's cache-friendly in the sense described in `concepts/02-prompt-caching.md`. A large stable artifact is exactly what you want as a cached prefix.

**Honest note:** this is my own approach, not a published technique. It's a straightforward application of a general principle, keep a small reusable artifact instead of regenerating a large one, and I'm not going to cite a paper for it because there isn't one.

## Commands

### Build the index

Walk the project and produce `.context-index.csv` with these columns:

```
path,kind,name,purpose,depends_on,last_modified,tokens_est
```

| Column | What goes in it |
| --- | --- |
| `path` | File path, relative to repo root |
| `kind` | `doc`, `config`, `module`, `test`, `data`, `asset` |
| `name` | The primary thing it defines, a class name, a doc title, a config scope |
| `purpose` | One line, under 90 characters, what this is for |
| `depends_on` | Other paths it references, semicolon separated, or empty |
| `last_modified` | ISO date |
| `tokens_est` | Rough token estimate, file bytes divided by 4 |

Keep `purpose` genuinely short. The whole value is that the index is small enough to read in full. An index that balloons into prose has become the thing it was meant to replace.

Skip: build output, dependency directories, lock files, binaries, anything gitignored.

### Refresh the index

Compare `last_modified` on disk against the index. Only re-read files that changed. Rewrite only those rows.

This is the part that makes it worth having. A full rebuild costs the same as not having an index at all. An incremental refresh costs almost nothing.

Report what changed: rows added, rows updated, rows removed.

### Use the index

Before opening any file, read `.context-index.csv` and pick paths by `purpose` and `kind`. Open only what's needed.

If the index doesn't have enough to decide, say so and refresh rather than falling back to reading everything, because silently reading everything is the exact behavior this is meant to replace.

## When not to use this

Small projects. If the whole repo is fifteen files, an index is overhead. This starts paying off somewhere around the point where a person would want a table of contents.

## What good looks like

The index reads in one pass, every `purpose` is genuinely informative, and an agent can go from "I need to understand how X works" to the two or three right files without opening anything else.

## What bad looks like

`purpose` fields that say "handles logic" or restate the filename. That's an index that costs tokens and saves nothing. If a purpose line doesn't help you choose, it isn't earning its row.
