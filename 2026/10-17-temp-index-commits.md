# Committing safely when several agents share one repo

**2026-10-17** · agents, git

With several Claude Code sessions in one working copy, the git index is shared. `git add lib/i18n/*.ts` committed another session's half-finished edits along with mine, twice in one day.

What works:

- commit explicit paths only, never `git add .` or a glob
- for files everyone edits, build the commit through a temporary index: `GIT_INDEX_FILE=<scratch>/idx`, `git read-tree $BASE`, add only my lines, `git commit-tree`
- then `git update-ref refs/heads/<branch> <new> $BASE`: it fails loudly if HEAD moved in the meantime, instead of silently reverting someone else's commit
- never `--amend` in a shared branch
