# Football analytics
[← Portfolio](../README.md) · Private source · Illustrative data

I am building a pipeline that connects fixture lists, match results and player statistics. The hard part is deciding when two records describe the same match.

## Walk through a match

| Source | Home | Away | Kickoff (UTC) | Score |
| --- | --- | --- | --- | --- |
| Schedule | Harbour FC | Hill United | 16:00 | Pending |
| Results | Harbour | Hill Utd | 16:00 | 2–1 |
| Secondary feed | Harbour | Hill Utd | 18:00 | 2–1 |

<details>
<summary>Which records would I combine?</summary>

I would check both team identities, the competition and the date before linking the result to the schedule. The short names alone are insufficient. I would keep the third record separate until I could explain the two-hour difference.

</details>

## What I check before analysis

- Which fixtures have a final score but no player statistics?
- Which records still need team identification?
- Which features were available before kickoff?

I keep pre-match inputs separate from final results so later data cannot leak into predictions.

**Tools** · Python · FastAPI · SQLAlchemy · PostgreSQL · Docker
