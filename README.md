# funded and hiring finder

A daily agent that finds early-stage startups that just raised money and show signs of needing a GTM, growth or founder's office hire, even before they post a job.

Every morning it emails me a ranked list of companies, logs them in Notion, and learns from which ones I mark good or bad.

## Why I built it

I'm a fresher looking for GTM and growth roles in Bengaluru. Job boards kept giving me companies that were too big or not funded. And the only replies I ever got came from the right kind of company: small, freshly funded, and with a founder still doing the selling.

So I flipped it. Instead of starting from job posts, it starts from **funding plus hiring signals**.

## How it works

1. **Find fresh raises.** It reads Inc42, Entrackr, YourStory, TechCrunch, YC and investor news for pre-seed to Series B rounds from the last 90 days.
2. **Filter.** 10 to 150 people, B2B or AI, not edtech or adtech, and not already in my Notion logs.
3. **Verify.** Every round has to be confirmed by 2 sources, every job link is opened, and anything missing is written as "not found". No invented facts.
4. **Score signals**, each with a source link:
   - the founder sells personally (their own demos, calls, events)
   - the funding news mentions go-to-market
   - an engineering-heavy team with no GTM people
   - a new growth leader with no team under them yet
   - the founder posting about hiring
   - early traction, a new market, demo days, and more
5. **Check founder posts.** It pulls the last 30 days of each founder's LinkedIn and X posts with Apify.
6. **Rank and write.** Top picks (fit 4 or 5) come first, then "worth a look". Each company gets a short draft message, the best send time for the founder's timezone, and who the company sells to.
7. **Deliver.** One email a day, and every company is added to a Notion database.
8. **Learn.** When I mark a company "bad fit" with a reason, that reason becomes a skip rule. Every Sunday it reports which signals, stages and channels got replies.

## Stack

- Claude (scheduled task, runs in the cloud every day at 8 am IST)
- Notion (finder database + outreach log for dedupe)
- Gmail (daily email)
- Clay (headcount, work emails)
- Apify (founder LinkedIn and X posts)

## Use it yourself

1. Copy `CLAUDE.md` and fill in the `[YOUR ...]` and `YOUR_...` placeholders.
2. Create a Notion database with the columns listed in `CLAUDE.md`.
3. Connect Notion and Gmail to Claude. Clay and Apify are optional. Without them, the agent marks those checks "not checked".
4. Run "test run" first (3 companies, chat only), then "full run".
5. Change the signals and roles to fit the job you want.

Never commit API tokens. `.claude.json` and `.env` are in `.gitignore`.

## Results

First 4 runs (Dec 6 to 9, 2026):

| Run | Companies found | Top picks (fit 4 or 5) |
|---|---|---|
| Dec 6 (first full run) | 9 | 1 |
| Dec 7 | 3 | 1 |
| Dec 8 | 5 | 2 |
| Dec 9 | 8 | 3 |

- 25 companies in total, all with funding verified by 2 or more sources
- every scheduled run fired on time, with no tool failures
- founder post checks cost about 10 posts a day on Apify (a couple of cents)

What I learned:
- 10 a day is too many. India only has so many qualifying raises each week, so about 5 strong ones a day is the real supply.
- Funded startups abroad that hire freshers remotely from India are rare (0 found so far).
- The agent sometimes skips steps (like opening careers pages) and isn't always consistent from one day to the next. Next step: fewer, stricter checks.
