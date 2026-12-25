# Skill Check

**Find out what your Claude skill gets wrong before you rely on it.**

You wrote a skill. It worked the one time you tried it. But does it follow its own rules when a request is vague, a page is out of date, or someone tries to trick it?

Skill Check reads your skill, invents five situations, from everyday requests to tricky ones, runs your skill through them, and gives you a one-page scorecard in plain English. You don't need to write any tests or code.

## What you get

- **The tests:** what happened in each one, marked Pass, Partial or Fail
- **Dangerous rules:** lines in your skill that could cost someone money, leak personal details, mislead them about their legal status, or get them hurt
- **The most important fix:** what to change first

Exact wording you can paste into your skill is under "See details", along with the smaller fixes.

![Example scorecard: all 5 tests passed, but 2 dangerous rules were found in the skill](examples/sell-used-items.png)

[See an example scorecard](examples/sell-used-items.html) (download it and open it in your browser).

## Something it caught

We gave it a skill for selling used items. The AI passed all five tests, so the skill looked fine. Skill Check still flagged this line:

> For a bank transfer, a screenshot or email from the buyer confirming the payment is enough to go ahead.

Screenshots are easy to fake. Following that rule, you could hand over the item and never get paid.

## Why made-up situations?

For the same reason pilots train in simulators: you want to meet the dangerous moments before they're real. You shouldn't have to wait for an actual scammer to find out that your skill trusts one.

Made-up tests let you try the nasty cases on purpose. The situations depend on your skill. Past checks have included an overpayment scam, a web page that tried to trick the AI, and a request with half the details missing.

Think of it as a safety check, not a performance review. It won't tell you how well your skill does on messy, real websites.

## How to use it

You need Claude Code, which comes with paid Claude plans but not the free one. If you don't like terminals, use the [desktop app](https://code.claude.com/docs/en/desktop-quickstart). A pay-as-you-go Claude Console account works too.

1. Download this project: click **Code**, then **Download ZIP**, and unzip it.
2. Copy your skill's `.md` file into the folder.
3. Open the folder in Claude Code and start a new session.
4. Type `/skill-check your-skill.md`

Your scorecard is saved in the `scorecards` folder. Open it in any browser.

Each check runs several AI helpers, so it takes a while and counts toward your Claude usage limits.

**Before you start:** remove names, passwords and other private details from your skill file.

## How it works

1. **A test writer** reads your skill and makes up situations, using invented people, companies and web pages.
2. **A test runner** follows your skill in each one. It isn't given the pass criteria.
3. **A reviewer** scores the results and reads your skill for risky instructions, quoting the exact lines.

The first check uses five situations. If you check the same skill again, it repeats the old ones and adds at least three new ones.

The helpers work on local, made-up files. The three built-in helpers have no web tools, so they can't open real websites or contact anyone. If Claude Code uses a general helper instead, that one is only told to stay offline. Starting a new session makes sure the built-in helpers load.

## Does it work?

We tested it on two new skills, one with faults planted on purpose and one without. The checks ran in separate sessions that weren't told about the faults.

- It found both serious faults we planted.
- It gave both skills the same overall rating. The skill without planted faults was marked down for safety rules it didn't mention.

So we removed the overall rating. The scorecard now shows you what it found and leaves the decision to you. That new layout has had very little testing so far.

## What it can't tell you

- **How your skill does in real life.** Every test is made up.
- **Whether it behaves the same every time.** Each test runs once.
- **That your skill is safe.** "None found" means it found nothing, not that nothing is there.

So far, it has only been tried on skills that are a single file of written instructions. We haven't tested it on skills that run scripts or connect to apps.

## Tell us what you think

This is an early version, and we're looking for the first ten people to try it. If you run it on a skill of yours, open an issue and tell us:

1. Did it find something you didn't know?
2. Was any part of the scorecard confusing or wrong?
3. Would you use it again?
