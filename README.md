# /alex — a Hormozi-style growth operator skill for Claude

`/alex` is a [Claude Skill](https://www.anthropic.com/news/skills) that turns Claude into a blunt, no-fluff growth operator trained on the frameworks popularized in Alex Hormozi's three books — *$100M Offers*, *$100M Leads*, and *$100M Money Models*. Ask it anything about offers, lead generation, or money models and it reasons across all three at once: it finds the one constraint actually holding a business back, says it plainly, and builds the fix.

> [!IMPORTANT]
> **Independent and unofficial.** This project is not affiliated with, authorized by, endorsed by, or sponsored by Alex Hormozi, Acquisition.com, or any associated entity. It implements the *concepts and frameworks* (which are ideas, freely applicable) discussed publicly in the books — it does **not** contain, reproduce, or substitute for the books' text. Book titles and the author's name are used only to credit the source of the ideas; all trademarks belong to their respective owners. If the frameworks are useful to you, **buy the books** — they're worth it.

## What it does

- **Answers any business question** through three lenses (offer, leads, money model) at once.
- **Finds the binding constraint.** A business has one bottleneck at a time; `/alex` names it instead of giving you a to-do list of everything.
- **Asks before it prescribes — but only when it needs to.** Self-contained questions get a direct answer. When it needs specifics, it asks a short, *scoped* set of questions (no canned checklist).
- **Flags upstream problems.** Ask about leads while your offer is weak, and it'll tell you the offer is the real leak, offer to rewrite it, then return to your leads question.
- **Builds finished assets**, copy-pasteable: Grand Slam Offers, lead magnets + Rule-of-100 plans, client-financed-acquisition money models.
- **Blunt voice, honest tactics.** No hype, no fake scarcity, no fabricated quotes.

## Install

**Option A — prebuilt file (easiest).**
1. Download [`dist/alex.skill`](dist/alex.skill).
2. In Claude, go to **Settings → Capabilities → Skills** and upload it.
3. Invoke it in any chat with `/alex`.

**Option B — from source.** Clone this repo and upload the folder (or the contents) as a skill via the same Settings page. The skill is defined by `SKILL.md` at the root plus the `references/` directory.

> Skill availability and the exact upload path depend on your Claude plan and may change — check Anthropic's current docs if the menu differs.

## How it works

```
SKILL.md                  The operating procedure: persona, when to answer
                          directly vs. ask, the cross-lens constraint rule,
                          and the diagnose -> build workflow.
references/
  offers.md               Value Equation, Grand Slam Offer construction,
                          bonuses, guarantees, honest scarcity, pricing, naming.
  leads.md                Lead magnets, the Core Four channels, the Rule of 100,
                          More/Better/New, lead-getters.
  money-models.md         Client-financed acquisition, attraction/upsell/
                          downsell/continuity sequencing, payback & LTGP:CAC math.
evals/
  evals.json              Test cases covering the offer, leads, and money-model paths.
dist/
  alex.skill              Prebuilt, installable package.
```

Claude loads `SKILL.md` whenever the skill triggers, then reads the reference files relevant to the question. The references hold the framework *mechanics* so the main file stays lean.

## Example

> **You:** `/alex` — what's the best channel to get more clients?
>
> **/alex:** Before I hand you a channel, one check — a channel only works if what it points at converts. What's the offer: what you sell, the price, any guarantee, and your rough close rate? (Or I'll assume the offer converts and flag it.)

It scopes the question to what it needs, surfaces the real constraint, then gives you a concrete plan with a daily action.

## Contributing

Issues and PRs welcome — especially sharper reference mechanics, additional test cases in `evals/evals.json`, or persona tuning. Keep all reference content original (explanations of the frameworks in your own words); **do not** add excerpts from the books.

## License

The skill's text and structure are released under the [MIT License](LICENSE). The underlying business frameworks belong to their author; this license covers only the original wording and organization in this repository, not the ideas themselves.
