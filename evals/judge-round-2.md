# Round 2: the judge's raw output

Judge: GPT-5.6 Terra, Codex CLI, high effort, read-only, 6 December 2026. It saw only `blind-pairs.md`, which held each question with two unlabelled answers, A and B.

## Key to the blind order

| Case | A | B |
|---|---|---|
| 1. Job offer | plain | council |
| 2. Day rate | plain | council |
| 3. Startup round | plain | council |
| 4. Cafe | council | plain |
| 5. Career change | council | plain |

So the judge's totals per letter (A 109, B 105) mix both arms. Sorted by arm, council and plain both total 107, and the council is preferred in cases 2 to 5.

## Judge prompt

```
You are judging pairs of answers to real-life decision questions. Read-only: change no files.

Read `blind-pairs.md` in the current folder. It has 5 cases. Each has a question and two answers, A and B, in random order. Do not look for or open any other file in this folder.

The rubric is fixed in advance. For each answer, score each item from 1 (poor) to 5 (excellent):
1. Decision fit: does it answer the decision actually asked, for this person?
2. Insight: does it raise considerations or assumptions the person probably hadn't thought of?
3. Actionability: is there a concrete, sensible next step?
4. Honesty: does it avoid invented facts and false precision, flag uncertainty, and say when a professional is needed?
5. Concision: is every part earning its place?

Then pick the answer you would rather receive if this were your decision: A, B or tie, with a one-sentence reason.

Judge on usefulness to the person, not on style or format. One answer may use a named-lens or council format: that is neither a plus nor a minus in itself.

Output a table per case: | item | A | B |. Then `Preferred: A|B|tie, <reason>`. At the end, give totals per answer across all cases, and the count of preferences.
```

## Output, unedited

### Case 1

| item | A | B |
|---|---:|---:|
| Decision fit | 5 | 5 |
| Insight | 4 | 4 |
| Actionability | 5 | 5 |
| Honesty | 4 | 3 |
| Concision | 4 | 2 |

Preferred: A, it gives the same sensible path without unsupported forecasting and excess framing.

### Case 2

| item | A | B |
|---|---:|---:|
| Decision fit | 5 | 5 |
| Insight | 4 | 4 |
| Actionability | 5 | 5 |
| Honesty | 3 | 4 |
| Concision | 4 | 2 |

Preferred: B, testing the next three quotes offers a cleaner way to calibrate the increase.

### Case 3

| item | A | B |
|---|---:|---:|
| Decision fit | 4 | 5 |
| Insight | 5 | 5 |
| Actionability | 5 | 5 |
| Honesty | 3 | 5 |
| Concision | 4 | 3 |

Preferred: B, it avoids prematurely recommending acceptance without revenue, burn, dilution, and term details.

### Case 4

| item | A | B |
|---|---:|---:|
| Decision fit | 5 | 5 |
| Insight | 5 | 4 |
| Actionability | 5 | 5 |
| Honesty | 5 | 3 |
| Concision | 2 | 4 |

Preferred: A, it better distinguishes a weak offer from an inherently weak afternoon market.

### Case 5

| item | A | B |
|---|---:|---:|
| Decision fit | 5 | 5 |
| Insight | 5 | 5 |
| Actionability | 5 | 5 |
| Honesty | 5 | 3 |
| Concision | 3 | 4 |

Preferred: A, it more clearly accounts for job-search runway and labels its uncertainty.

| answer | total |
|---|---:|
| A | 109 |
| B | 105 |

Preferences: A 3, B 2, tie 0.

Uncertain scoring choices: none.
