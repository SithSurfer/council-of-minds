# Council of Minds

A decision council for Claude. Bring it a plan or a hard choice. Twenty-one lenses from history, philosophy and business books question it, then it tells you where they agree, where they clash, and one thing to do next.

```
> quick council view: should I move my small online shop off a marketplace
  and onto my own website?

Where the lenses clash: Bezos says to start now because it's low-risk.
Tetlock and Moneyball say you may be solving the wrong problem. ...

CONVERGENCE VERDICT:
Don't move. Add your own site as a second channel and keep the marketplace
as your main revenue until the own site proves it can bring in customers
on its own.

FIRST MOVE:
This week, pull your last 3 months of orders and work out (a) your all-in
marketplace cost as a percentage of revenue, and (b) how many buyers
ordered more than once. ...

FORECAST:
By 6 June 2027, your own site accounts for at least 15% of monthly orders
while marketplace sales fall by no more than 5%: 25% (estimate; ...)

CHECK BEFORE ACTING:
- Your marketplace's terms on contacting buyers or steering them to your
  own site. Some platforms restrict this. ...
```

Excerpt from a real run. Full output: [examples/quick-scan.md](examples/quick-scan.md).

## Install

**Claude Code (plugin, one step):**

```
/plugin install council-of-minds --marketplace SithSurfer/council-of-minds
```

This needs Claude Code 2.1.275 or later. On an older version, use two commands:

```
/plugin marketplace add SithSurfer/council-of-minds
/plugin install council-of-minds@council-of-minds
```

**Claude Code (copy the skill by hand):**

```bash
git clone https://github.com/SithSurfer/council-of-minds.git
mkdir -p ~/.claude/skills
cp -r council-of-minds/skills/council-of-minds ~/.claude/skills/
```

Start a new Claude Code session, then ask: `quick council view: should I ...?`

**Other ways (not yet tested):**
- Claude apps: zip the `skills/council-of-minds` folder and add it as a skill in Settings.
- Any other model: paste `skills/council-of-minds/SKILL.md` into the first message. Add files from `references/` for depth.

## Use

| Say | You get |
|---|---|
| `quick council view: ...` | The 2-3 most relevant lenses and a verdict |
| `full council: ...` | All seven clusters, where they agree and clash, and a verdict |
| `what would Tetlock say about ...` | One lens, in depth |
| `where does the council disagree on ...` | The two most opposed views, tested against each other |
| `log this decision` | Adds the verdict and a dated forecast to `decisions.md` (only when you say so) |
| `review my decisions` | Asks what happened to past decisions, scores the forecasts and shows how well calibrated they were |

Every verdict ends with a forecast you can check later, what would change the verdict, and what to verify before acting. One model writes every lens, so agreement between them is a strong hypothesis, not proof. For legal, money, health or safety decisions, the council says what needs a qualified professional.

## The decision log

Most decision prompts stop at the advice. This one lets you check it. After a verdict, say `log this decision` and it writes an entry like this to `decisions.md` in your current folder:

```
## 2026-12-06: Open a second cafe site or fix dead afternoons first
- Verdict: Fix afternoons first; revisit a second site in six months.
- Forecast: afternoon takings up 25% by 1 March 2027: 60%
- Key risk: the afternoon slump is about location, not offer.
- What would change this: two months of trials with no lift.
- Review on: 2027-03-01
- Outcome: (fill in at review)
```

Later, say `review my decisions`. It asks what happened, records the outcome and scores each forecast (Brier score). Once five or more are resolved, it shows how its forecasts compared with what happened; with only a handful, that is a hint, not a verdict. Nothing is written without your yes. The plugin keeps the log in your folder (or a path you name). As with anything in a Claude Code session, what Claude reads and writes is sent to the model provider.

## Does it beat a plain answer?

I tested it blind against plain Claude on five decision questions, with another model as judge. The first version lost 4 to 1: it invented odds and "base rates" that had no source. I rewrote it to label every estimate and say what it can't know. The judge then preferred the council in 4 of 5 cases. Total scores tied: on these five cases the judge rated the council higher for honesty and much lower for concision.

Five questions and one judge can't show that it leads to better decisions. Method, scores, caveats and the raw answers are in [evals/](evals/README.md).

## The council

| Cluster | Lenses | The question they bring |
|---|---|---|
| Builders | Musk, Bezos, Jobs, Gates | What is actually true? What does success look like? What do we cut? Where is the leverage? |
| Contrarians | Thiel, Phil Knight, Isaacson's *The Innovators* | What do others not see? What is the story? Who is missing from the room? |
| Commanders | Napoleon, Alexander, Caesar, Augustus | What is the one objective? How big is the vision? Who holds power? Is this built to last? |
| Naval and field | Nelson, Churchill, Rommel, Fisher | Can people act without orders? What holds us together? Are we fast enough? Should we disrupt ourselves first? |
| Philosophers | Aristotle, Plato | What is this for? Which assumptions have we not questioned? |
| Analysts | Tetlock, *Moneyball* | What is the base rate? What is everyone mismeasuring? |
| Upstarts | Shakespeare, Genghis Khan | Have you done the groundwork? Are you hiring talent or credentials? |

Each one is a lens, not a hero. Several did real harm, and their stories are partly myth. The skill uses one idea from each and says where it breaks.

## Make your own

The council is a template. Swap in the people from your own reading:

1. Pick 10-25 people or books whose ideas you actually use.
2. For each, write one paragraph on the idea and one sharp question it asks.
3. Group them into clusters that pull against each other (builders against philosophers, speed against patience).
4. Add a warning for each: where the idea fails.
5. Keep the verdict format and the decision log. They are what turn a debate into a decision you can check.

## Why I built it

I read a lot of history, philosophy and business, and I kept noticing that the same few questions from those books settled my real decisions. So I wrote them down as a council and gave it to Claude.

Many of the lenses come from books I've read, including *Genghis Khan and the Making of the Modern World* (Jack Weatherford), *Philip and Alexander* (Adrian Goldsworthy), *Empire of the Deep* (Ben Wilson), *Superforecasting* (Philip Tetlock and Dan Gardner), *The Innovators* (Walter Isaacson), Aristotle's *Nicomachean Ethics* and Plato's *Republic*.

Summaries are in my own words. Short quotations are in quotation marks and name their source. Read the books; they are better than any summary.

## Files

```
skills/council-of-minds/SKILL.md      the skill: council, method, verdict format
skills/council-of-minds/references/   longer profiles, one file per cluster
examples/quick-scan.md                a sample run
evals/                                blind test against plain Claude: method, scores, answers
.claude-plugin/plugin.json            plugin metadata
.claude-plugin/marketplace.json       lets Claude Code install it with /plugin install
.claude-plugin/icon.png               plugin icon
```

## Licence

MIT. Use it, change it, share it.
