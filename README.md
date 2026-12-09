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

## Setup

There's no code to install. The whole agent is the instruction file `CLAUDE.md` plus the tools you connect to Claude.

### 1. Make your copy of the rules
Copy `CLAUDE.md` and fill in every `[YOUR ...]` and `YOUR_...` placeholder: your name, your email, your proof pieces, and the roles you want. Change the signals if you're targeting a different role (design, engineering, etc.).

### 2. Create the Notion database
Make a new Notion database called "funded and hiring finder" with these columns:

| Column | Type | Options |
|---|---|---|
| Company | Title | |
| Website | URL | |
| What they do | Text | |
| Stage | Select | pre-seed, seed, series a, series b |
| Amount | Text | |
| Date raised | Date | |
| Funding verified | Select | yes, unverified |
| Funding sources | Text | |
| Team size | Number | |
| City | Text | |
| Region | Select | india, abroad remote |
| Signals matched | Multi-select | one tag per signal in `CLAUDE.md` |
| Signal links | Text | |
| Signal score | Number | out of 10 |
| Fit score | Number | out of 5 |
| Open role link | URL | |
| Founder name | Text | |
| Founder LinkedIn | URL | |
| Email | Email | |
| Timezone | Text | |
| Why now | Text | |
| Draft message | Text | |
| Channel | Select | application, email, linkedin dm, x dm |
| Status | Select | not sent, sent, replied, no reply |
| Found on | Date | |
| Fit | Select | unsure, good, bad |
| Fit reason | Text | |

Copy the database's data source ID into `CLAUDE.md` in place of `YOUR_FINDER_DATA_SOURCE_ID`. If you already log your outreach in another Notion database, put its ID in place of `YOUR_OUTREACH_LOG_DATA_SOURCE_ID` so the agent never repeats a company. If you don't have one, delete that line.

### 3. Connect your tools in Claude
In Claude, go to Settings, then Connectors, and connect:
- **Notion** (required)
- **Gmail** (required, for the daily email)
- **Clay** (optional: headcount and founder emails)
- **Apify** (optional: founder posts). Add a custom connector from mcp.apify.com with `harvestapi/linkedin-post-search` and `scraper_one/x-profile-posts-scraper`.

Without Clay or Apify, the agent marks those checks "not checked" and keeps going.

### 4. Test it
Paste `CLAUDE.md` into a Claude chat (or keep it in a Claude Code project folder) and say `do a test run`. It finds 3 companies and shows them in chat, without emailing or writing to Notion. Fix anything that looks off, then say `do a full run`.

### 5. Make it run every day
Ask Claude: "create a scheduled task that runs every day at 8 am in my time zone, with this prompt", and paste in your filled-in `CLAUDE.md` with this line at the top:

> This is a scheduled daily full run. Nobody is watching, so don't ask questions. Put any problems in the email.

It runs in the cloud, so your laptop can be off.

### 6. Teach it
- When you message a company, set **Status** to sent. When they reply, set it to replied.
- If a company is a bad fit, set **Fit** to bad and write a short reason. The next run skips similar companies.
- Every Sunday it tells you which signals got replies.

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
