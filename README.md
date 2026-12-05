# Cameo Apps

**Software that shows up once, does its job, and exits the frame.**

A cameo is a short appearance that still leaves an impression. A Cameo App is the same idea in software: an app built for one moment in your life (a wedding, a house move, an exam, an insurance claim), used for that moment, then retired.

Now that AI lets anyone build software in an afternoon, an app no longer has to justify years of maintenance. It only has to be worth one afternoon of use.

This repo collects **recipes** for Cameo Apps: the prompt, the spec and a minimal build, so that anyone can make their own version in about 30 minutes with the AI coding tool they prefer.

## How the series works

| Where | What |
| --- | --- |
| X ([@LakshOnline](https://x.com/LakshOnline)) and [LinkedIn](https://www.linkedin.com/in/laksh/) | Twice a week: a moment, a build demo, or a note on the trend. Tagged **#CameoApps** |
| This repo | Recipes for the Cameos that actually get built, about one a month |
| [Medium](https://medium.com/@LakshmiNarayana_U) and The Director's Cut | A monthly roundup |

Ideas are free. Recipes are here. A Cameo that draws real interest may graduate into a full product.

## Recipes

| # | Cameo | Moment | Lifespan | Status |
| --- | --- | --- | --- | --- |
| 01 | [Wedding command centre](recipes/01-wedding-command-centre/) | Wedding season | ~90 days | Recipe ready, demo 1 Jan 2027 |
| 02 | Sankranti homecoming planner | Sankranti | ~1 week | Arriving 1 Jan 2027 |
| 03 | 21-day resolution app | New Year | 21 days | Arriving 1 Jan 2027 |
| 04 | Exam crash-prep | Board exams | ~6 weeks | Planned |
| 05 | Appraisal rehearsal | Appraisal season | ~2 weeks | Planned |
| 06 | House-move box tracker | Moving season | ~1 month | Planned |

Each recipe lives in [`recipes/`](recipes/) and follows the [template](_template/README.md).

## Every recipe answers six questions

1. **The moment:** what one-time situation is this for?
2. **The cast:** who uses it, and for how long?
3. **The data:** what does it touch? Anything sensitive?
4. **The prompt:** what do you give your AI tool to build it?
5. **The residue:** what do you keep when the app retires, and where does it go?
6. **The exit:** how do you shut it down cleanly (delete data, revoke access, take it offline)?

Questions 5 and 6 are the part most throwaway apps skip. Your data shouldn't outlive the app by accident.

## Using a recipe

1. Open the recipe folder and read `README.md`.
2. Copy `prompt.md` into the AI coding tool you prefer (Claude, Lovable, Replit, Bolt, v0 or anything else).
3. Adjust the details marked `[[like this]]` for your situation.
4. Use it for the moment. When the moment ends, follow the exit steps.

## Send in your moment

Is there a moment in your life that needs a Cameo App? [Open an issue](../../issues/new?template=cameo-idea.md). The best ones get featured, with credit, in the series.

## A note on sensitive data

Some moments involve personal documents, money or family matters. A quick build hasn't been through a security review. Keep sensitive data on your own device where you can, share links only with the people who need them, and follow the exit steps when you're done. Recipes are starting points, not professional legal, financial or medical advice.

## License

MIT. Use, remix and share. Credit is appreciated.

---

A series by [Lakshmi Narayana](https://laksh-star.github.io) · Directing Business Consulting & Advisory · ln@directingbusiness.in
