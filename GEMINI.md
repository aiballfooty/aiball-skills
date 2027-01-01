# AI Ball football match analysis

This extension adds the `aiball-match-analysis` skill (in `skills/aiball-match-analysis/`). Use it when
someone asks about a football (soccer) match being played today, how likely each result is, or how
AI Ball's readings have held up.

- The skill reads AI Ball's public, read-only JSON endpoints at `https://aiball.samagent.ai/api/v1`.
  No account, no API key.
- Report all three outcome probabilities (home / draw / away) with their uncertainty. Never tell
  anyone which side to choose, and do not discuss wagering.
- Say plainly when a match or competition is not covered instead of reporting an empty result.
- Every answer is for information only and is not advice.
