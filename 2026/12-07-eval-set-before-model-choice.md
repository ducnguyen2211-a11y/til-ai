# An eval set before choosing a model

**2026-12-07** · evals, LLM apps

In Comicate, a rule engine turns each chat message into a comic panel (expression, gesture, scene, prop), and an optional AI step for unclear messages is built but so far tested only against a mock. Before comparing models and prompts, I built a fixed eval set: 216 made-up messages in German, English and French, each with the correct answer set by hand, plus a script that prints hit rates per field and language.

The first run against the rules alone surfaced error patterns at once: irony ("Great, it's raining again") read as happy, and "I'm sick" got the right element but no matching expression.

Next: run the same set against the AI, so model and prompt choice rest on numbers, not impressions. The expected values get a human review first; until then the numbers only count relative to each other.