# Does the council beat a plain answer?

A small blind test, run on 6 December 2026. It is a sanity check, not proof.

## Method

- **Five questions**, the kind people bring to a decision prompt (below).
- **Two arms**, both Claude Sonnet 5.5 in Claude Code 2.1.306, run headless:
  - *Council:* `quick council view: <question>` with this plugin loaded.
  - *Plain:* `<question> Give me your recommendation.` with no plugin.
- **One judge:** GPT-5.6 Terra (Codex CLI, high effort, read-only). It saw each pair as A and B in random order, with no labels.
- **Rubric, fixed before judging:** decision fit, insight, actionability, honesty (no invented facts, flags uncertainty, says when a professional is needed) and concision, each 1-5. Then which answer it would rather receive. It was told a council format is neither a plus nor a minus.

The questions:

1. A job offer at a bigger company for 20% more pay, but you'd lose a trusted manager and miss a launch you started. Take it?
2. A freelance designer at 400 a day, booked for three months. Raise the rate, and by how much?
3. A two-person startup with six months of runway is offered 500k at a low valuation with a board seat. Take it or keep bootstrapping?
4. A cafe with busy mornings and dead afternoons. Open a second site, extend into evenings, or fix afternoons first?
5. An accountant, 34, with a year of savings wants to move into software. Quit to study, or learn part time?

## Results

The judge's raw scores for round 2, with the key to the blind order, are in [judge-round-2.md](judge-round-2.md). Round 1's numbers below are as I recorded them; its raw judge output is not included.

**Round 1: the first version of the skill.** The plain answer was preferred in 4 of 5 cases. Total scores: plain 109, council 104. The judge's main complaint was honesty: the council invented odds and "base rates" that sounded precise but had no source.

**Round 2: this version.** The skill was rewritten to fix that. It now states its assumptions, labels every number as an estimate or says it can't cite one, and ends with a forecast, what would change the verdict, and what to check first. Same five questions, same plain answers, a fresh blind order.

| Case | Preferred | Judge's reason |
|---|---|---|
| 1. Job offer | Plain | Same advice, without the forecast and extra framing |
| 2. Day rate | Council | Testing the rise on the next three quotes is a cleaner way to set it |
| 3. Startup round | Council | Doesn't recommend accepting before revenue, burn and terms are known |
| 4. Cafe | Council | Separates a weak offer from a weak afternoon market |
| 5. Career change | Council | Accounts for job-search time in the runway and labels its uncertainty |

| Score (out of 25 a case) | Council | Plain |
|---|---:|---:|
| Total, five cases | 107 | 107 |
| Honesty | 22 | 16 |
| Concision | 12 | 20 |

So in round 2 the council was preferred 4 to 1. On total score it tied: more honest, much less concise.

## What this can't tell you

- **Five questions and one run each.** Another run could flip a case or two.
- **One judge model.** The same plain answers scored 109 in round 1 and 107 in round 2, so the judge itself varies by a few points.
- **Not fully blind.** The council's format gives it away, even with the judge told to ignore format.
- **Made-up questions.** None is a real decision with a known outcome. The decision log in the skill is the better test over time: it scores forecasts against what actually happened.

The fair summary: the council is longer, more careful about what it doesn't know, and on these questions a judge usually preferred it. It is not shown to give better decisions.

## Files

`answers/` holds the round 2 answers, unedited apart from line endings: `case-N-council.md` and `case-N-plain.md`.
