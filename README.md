# gitwhen

Find when a string, a line or a file changed in git history. Use it when you ask yourself which commit added a value, who set a line, or when a file appeared or was removed.

[![npm](https://img.shields.io/npm/v/@v0idd0/gitwhen?color=00f6d0&labelColor=050914)](https://www.npmjs.com/package/@v0idd0/gitwhen)
[![test](https://github.com/voidd0/gitwhen/actions/workflows/test.yml/badge.svg)](https://github.com/voidd0/gitwhen/actions/workflows/test.yml)
[![license](https://img.shields.io/badge/license-MIT-00f6d0?labelColor=050914)](LICENSE)

## Install

```bash
npm install -g @v0idd0/gitwhen
```

Or run it once without installing: `npx @v0idd0/gitwhen --help`. Needs Node.js 18 or newer. No dependencies, but it needs `git` on your PATH.

## Example

A small repo with three commits (author "demo <demo@example.com>"): `config.js` was added, then the timeout was raised, then retries changed and `notes.md` was added. Output from real runs on 2026-11-26.

Which commit introduced the string `timeout = 60`?

```console
$ gitwhen "timeout = 60"
gitwhen "timeout = 60"

 ● a846bac 2026-11-10 demo Raise timeout

1 commit(s) touched the diff.
```

Who last set line 2 of a file?

```console
$ gitwhen config.js:2
gitwhen config.js:2

 b13465f 2026-11-20 demo <demo@example.com>
   More retries, add notes

   │ const retries = 5;
```

When was a file added, deleted or last touched?

```console
$ gitwhen --file notes.md
gitwhen --file notes.md

 + first added
   b13465f 2026-11-20 demo More retries, add notes

 · last touched
   b13465f 2026-11-20 demo More retries, add notes
```

## Usage

```text
gitwhen: find when a string, line or file changed in git history.

Usage:
  gitwhen "<query>"             when did this exact string appear/disappear?
  gitwhen <file>:<line>         what commit last set this line?
  gitwhen --regex "<pattern>"   regex variant of string search
  gitwhen --file <path>         when was this file added / deleted / re-added?
  gitwhen --path <path> "<q>"   restrict string search to one path

Options:
  --json                        JSON output instead of human timeline.
  --regex                       Treat query as regex (uses git log -G).
  --file <path>                 File-lifespan mode: first-added, deleted, last-touched.
  --path <path>                 Restrict string search to a path or pathspec.
  -h, --help                    Show this help.

Exit codes:
  0  results found (a line lookup always exits 0 when blame works)
  1  no results found
  2  invalid arguments, not a git repo, or a git error

Examples:
  gitwhen "TODO: deprecated"
  gitwhen src/server/index.ts:42
  gitwhen --file backend/legacy.py
  gitwhen --regex "console\.log\(.*pii.*\)"
  gitwhen "API_KEY" --path backend/
  gitwhen "feature_flag" --json | jq '.commits[0]'

Docs and issues: https://github.com/voidd0/gitwhen
```

## Limits

- It runs the `git` on your PATH inside the current directory, and searches all refs (`--all`).
- A string search uses `git log -S`, which lists commits where the number of occurrences of the string changed. A commit that only moves the string is not listed. `--regex` uses `git log -G`, which lists commits whose diff has a matching line.
- JSON output (`--json`) includes author emails. Human output shows the email only for a line lookup.

## License

MIT, see [LICENSE](LICENSE).

---

Made by [vøiddo](https://voiddo.com/?src=gh). More command line tools: [voiddo.com/packages](https://voiddo.com/packages/?src=gh).
We also run data scrapers for job boards, shops and ad libraries: [voiddo.com/scrapers](https://voiddo.com/scrapers/?src=gh).
