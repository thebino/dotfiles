# Global instructions

## Git

- Read-only git commands (`status`, `diff`, `log`, `show`, `blame`, `branch --list`, `rev-parse`, …) are allowed at all times, in every repository.
- Creating local worktrees (with a new local branch, e.g. `git worktree add -b <name> <path> origin/main`) is allowed. Nothing else about it: no push, no upstream tracking, no removing worktrees or deleting branches without asking.
- Everything else that changes a repository (commit, push, fetch, rebase, stash, …) is the user's job, unless a rule below allows it.

## mdBook repositories

Changes to an mdBook book (a directory with `book.toml`) may be committed by Claude without asking, unsigned: `git -c commit.gpgsign=false commit ...`. This applies only when the book is not the main project, e.g. a side book of maintainer notes next to the code. Keep the build output (`book/`) out of git.
