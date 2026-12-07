# A hook that stops a runaway Python REPL

**2026-10-11** · Claude Code, hooks

A `python` process started in the background without a script fell into the interactive REPL, which looped tracebacks into a log and wrote 10.8 GB to the system disk until it was full.

Fix: a Claude Code **PreToolUse hook** on Bash/PowerShell that blocks bare `python` / `py`, `python -` (script via stdin) and the same with env-var prefixes, but allows `python file.py`, `-c` and `-m`. It exits with code 2 and a message, so the agent sees why and corrects itself.

Lesson: a rule in CLAUDE.md is a reminder; a hook is a guarantee. Every new class of disaster gets a hook, with the incident date in its first comment line.
