# QuietOps

**The operations dashboard that only speaks when money is leaking.**

Normal metrics are folded away. What remains is a queue of exceptions ranked by
dollars lost per hour — each row carrying its evidence (today vs baseline),
likely causes with confidence, and a reversible fix you can apply without
leaving the row. Every action is written to an audit log.

Built for the AWS Amplify Your Ideas hackathon (#workplace-efficiency) and
deployed on the AWS Amplify free tier.

## Why

Ops teams do not suffer from too little data. They suffer from dashboards where
everything is equally loud: forty green cards, three charts, and the one
failing payment channel hiding in row nine. QuietOps inverts the hierarchy —
one verdict sentence, one ranked queue, everything normal folded into a calm
list on the side.

## Features

- **Verdict first** — "4 things need you. Everything else is quiet." plus total $/hr at risk.
- **Loss-ranked exception queue** — severity, cause clue, owner, age, $/hr on every row.
- **Evidence inline** — trend chart vs baseline with alert threshold, root-cause hypotheses, preflight checks.
- **Actions with exits** — apply a reversible fix, snooze, or reassign; undo from the toast.
- **Audit log** — every action recorded and exportable as CSV.
- **Bring your own data** — import a CSV (`title,cause,loss_per_hour,owner,severity,age_minutes`) and the queue re-ranks instantly. Malformed files produce a human error and leave your queue untouched.
- **Keyboard-first** — `J`/`K` move, `Enter` evidence, `R` apply fix.
- **No backend, no account, no tracking** — state persists in your browser (localStorage).

## Run it

Static site, zero dependencies, no build step:

```bash
# any static server works, e.g.
python3 -m http.server 8000 --directory app
# open http://localhost:8000
```

Or open `app/index.html` directly in a browser.

## Deploy on AWS Amplify (free tier)

1. Push this repo to GitHub (public).
2. AWS Amplify → Create app → connect the repo. `amplify.yml` at the repo root
   publishes `app/` as-is; there is no build step to pay for.
3. Keep the app on the Amplify Basic (free) plan. Set a low AWS Budgets alert
   (e.g. $1) as a guardrail.

## Running cost

**$0/month.** Static hosting on the Amplify free tier, no backend, no database,
no paid APIs. If free-tier limits are ever reached, Amplify pauses rather than
billing overage on the Basic plan.

## License

MIT — see [LICENSE](LICENSE).
