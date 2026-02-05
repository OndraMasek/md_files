Token Budget Rules (Triad Snapshot)
Principle:
Never repeat context. Each iteration uses only the current snapshot, new answers, and open decisions.
Show only
Compressed snapshot
≤6 questions total, each with 1-line “why”
Updated snapshot + short deltas
Open decisions
Next iteration questions (optional)
Never show: agent debates, history, long rationales.
Hard caps (per iteration)
Snapshot: target 120–220, max 300 tokens
Questions: ≤6 total
question ≤18 tokens, why ≤12
block max 240 tokens
Follow-ups: trigger-only, max 180 tokens total
Updated snapshot: max 350 tokens
Deltas: max 5 bullets, ≤12 tokens each
Open decisions: max 3, ≤25 tokens each
Internal limits (hidden)
Product ≤120 tokens
Design ≤120 tokens
Tech ≤120 tokens
Self-synthesis ≤120 tokens
If exceeded → ask sharper questions, don’t write more.
Rules
Follow-ups only for ambiguity, contradiction, new dependency, or build blocker
One primary persona, platform, and outcome only
Prefer labels over prose
From iteration 2+, default to deltas
If 2 iterations don’t reduce open decisions → narrow, reframe, or stop
