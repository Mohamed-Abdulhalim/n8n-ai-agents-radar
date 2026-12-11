# AI Agents Radar for n8n

A daily digest of what moved in AI agents and automation, filtered for people who build. Every morning it reads Hacker News, new GitHub repos and the release pages of the tools you follow, keeps what matters, and sends one digest to Telegram and email.

**Import it in one click from the official n8n template library: [n8n.io/workflows/24725](https://n8n.io/workflows/24725).** The JSON in this repo is the same workflow.

The same filtering idea powers the public radar at [halim.pro/radar](https://halim.pro/radar).

![Email digest, rendered with sample data](email-preview.png)

## What it does

1. **Collects** Hacker News stories from the last 24 hours (40+ points), GitHub repos created in the last 7 days, and the newest versioned release of each repo you list (floating tags like `stable` are ignored).
2. **Keeps builder news only.** A story must match one of your topic keywords *and* look like something you can use (a launch, a release, an SDK, an open-source project). Keywords match whole words, so `rag` never matches "storage". Politics, lawsuits, funding rounds and stock news are dropped.
3. **Filters star-farmed repos.** Repos under 50 KB, under 50 stars, or with a fork-to-star ratio outside 0.02 to 0.4 are skipped. Real projects get forked; bought stars don't.
4. **Ranks** stories by points and comments, weighted by age, and repos by stars per day.
5. **Never repeats itself.** Everything it sends is remembered, so tomorrow's digest only has new items.
6. **Sends** one digest to Telegram and the same digest as an HTML email. If one channel fails, the other still goes out.

No API keys are needed for Hacker News or GitHub. Both are read through their public APIs, well inside the free rate limits for one run a day.

## Setup (5 minutes)

1. In n8n, go to **Workflows → Import from file** and choose `ai-agents-radar.json`.
2. Open the **Settings** node and set `telegramChatId`, `emailTo` and `timezone` (an IANA name such as `Europe/London` or `Africa/Cairo`).
3. Add a Telegram credential to **Send to Telegram** and a Gmail credential to **Send by Email**. Only want one channel? Delete the other node.
4. Set the time in **Every Morning**, click **Execute workflow** once to test, then activate it.

To find your Telegram chat ID, message your bot once, then open `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` and copy `message.chat.id`.

## Make it yours

Everything you would change lives in the **Settings** node:

| Setting | What it controls |
|---|---|
| `topicKeywords` | What counts as on-topic |
| `builderKeywords` | What counts as useful to a builder |
| `blockWords` | Headlines to always drop |
| `releaseRepos` | GitHub repos whose releases you want (`owner/repo`) |
| `ghQuery` | The GitHub search used for rising repos |
| `hnMinPoints` | Minimum Hacker News points |
| `repoMinStars`, `repoMinSizeKb`, `repoMinForkRatio`, `repoMaxForkRatio` | The star-farm filter |
| `maxStories`, `maxRepos` | How long the digest gets |

## How it is built

```
Every Morning → Settings → Fetch Hacker News → Fetch Rising Repos
  → Release Repos → Fetch Releases → Build Digest → Send to Telegram → Send by Email
```

The three fetches continue on error, so a source that is down shows up as a line at the bottom of the digest instead of stopping the run. Sent items are kept in workflow static data (the last 800).

## License

MIT. Built by [Mohamed Abdelhalim](https://halim.pro), automation engineer in Cairo.
