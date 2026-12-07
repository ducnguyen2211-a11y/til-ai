# Cross-checking my security rules against an open-source skill

**2026-11-06** · security, LLM apps

I read through [raroque/vibe-security-skill](https://github.com/raroque/vibe-security-skill) (MIT) and compared it with my own security playbook for mobile apps, AI calls and payments. New rules I took in:

- everything in the app bundle (`EXPO_PUBLIC_*`, app config) is public; AI keys only behind my own server function
- user text goes to the LLM as a separate message, never inside the system prompt; LLM output is validated against a schema and never rendered as HTML
- a hard spending cap at the AI provider **and** a per-user daily cap in my database, because provider caps lag
- deep-link parameters are validated, and destructive actions opened by a link need a confirm tap
