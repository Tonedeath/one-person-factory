# Second-opinion gotchas

- Claude Fable is available through `claude --model fable` even when it is absent from the Codex model catalog. Verified on 20 October 2026: CLI help lists the alias, and a successful review reports `claude-fable-5-1`. Check the requested provider's CLI before declaring a model unavailable.
