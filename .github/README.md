<!-- Edit this file in the private repository (docs/public-readme/dubai). Every hourly publish replaces everything here, so a change made on GitHub is lost. -->

# JobRadar Dubai

A job search website and Telegram bot for Dubai and the UAE. I built it and I run it. It is the second version of [JobRadar AZ](https://github.com/nabiyevsamir-002/JobRadar-Site) and started in December 2026.

**Website:** [jobradardubai.com](https://jobradardubai.com) · **Telegram bot:** [@JobRadarDubaiBot](https://t.me/JobRadarDubaiBot)

![New vacancies on JobRadar Dubai, 27 December 2026](vacancies.jpg)

> The files in this repository are the finished website. A program writes them again every hour. The bot and the data pipeline (sources, checks, matching, tests) live in a private repository.

## The problem

Jobs in the UAE are spread over job sites, employers' own career pages and Telegram channels. Walk-in interview days are easy to miss. And some offers ask the job seeker for money, although an employer in the UAE may not charge for hiring.

## What it does

- Puts vacancies from 76 sources in one place and updates the website every hour
- Lists open walk-in interview days, the soonest first
- Sends matching jobs on Telegram after the user chooses a field and a city once
- Shows the median pay by field, counted from the posts that state it
- Explains how to spot a job scam

## How it works

1. **Collect.** Python reads employers' public job APIs, the feeds of job sites and public Telegram channels. Only open sources are read, without logins.
2. **Check.** A post must be a real vacancy in the UAE that a foreign worker can apply for. Posts with signs of a scam are removed.
3. **Match.** Keyword rules find the posts for each user, then an LLM reads each one, and only the posts it confirms are sent.
4. **Publish.** The website is built as static pages and goes to GitHub Pages every hour.

It uses the same Python engine as JobRadar AZ, with its own sources and rules.

## Numbers (27 December 2026)

- 2,900+ open vacancies
- 76 sources: job sites, employers' career pages and Telegram channels
- 4,300+ automated tests, shared with JobRadar AZ

![Salaries in Dubai and the UAE, 27 December 2026](salaries.jpg)

## Stack

Python, Flask, web scraping, public job APIs, RSS, LLM APIs (Groq, Gemini), GitHub Pages

## More

- JobRadar AZ, the first version, for Azerbaijan: [website](https://jobradaraz.com/en/), [repository](https://github.com/nabiyevsamir-002/JobRadar-Site)
- My other projects: [github.com/nabiyevsamir-002](https://github.com/nabiyevsamir-002)
