# Sample source thread

User request:

"We keep asking the agent to turn rough support escalations into short incident summaries with impact, timeline, likely root cause, and next action. The agent often writes too much and mixes facts with guesses. I want a reusable skill for this."

Corrections from review:

- Default to a five-section summary.
- Separate observed facts from hypotheses.
- Keep timeline bullet-based.
- If no customer impact is known, state that explicitly.
- Do not include remediation steps unless the request asks for them.
