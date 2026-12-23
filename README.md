# News Karo by Akhilesh Jonnala — v1.1

**Verified news → ready script pack. Free for everyone.**

News Karo is a free-first news connector + plugin for creators, built by
**Akhilesh Jonnala**. Every day creators drown in copied headlines, hype and
duplicate "breaking" posts. News Karo does the boring, important part:

1. **Fetches** news from official company feeds (OpenAI, Google, Meta,
   Anthropic, Adobe, Runway and more) plus Hacker News and GDELT signals —
   no paid API, no API key for the MVP.
2. **Clusters duplicates** — ten outlets copying one announcement become
   one story card.
3. **Labels verification** — primary/official source or not, and every
   unverified claim is flagged `UNVERIFIED` with a `DO NOT CLAIM` list.
4. **Scores for a real audience** — transparent Telugu-editor scoring
   (Telugu/India relevance, free/try-able, CapCut/Premiere/wedding utility,
   urgency, risk penalties) with reasons you can read and tune.
5. **Routes it** — which account, which format (reel / carousel / Short /
   long video), and an expiry time so yesterday's news never becomes
   today's reel.
6. **Checks competitors (v1.1)** — public YouTube RSS watchlist of
   Telugu/Indian AI + editing creators: **ALREADY POSTED** (who, when,
   link, public views) / **NOT SEEN** / **UNKNOWN** if a feed fails —
   never a fake "nobody posted it". Already-posted stories lose score
   points with the reason printed, and the pack tells you to kill,
   differentiate with your own Telugu test/cost angle, or proceed.
7. **Hands you a script pack** — hooks, a Telugu script outline, caption
   with source links, an own-demo-only shot list, and a blocking
   rights + AI-disclosure checklist.

News Karo **never posts for you**. A human approves every pack. That is a
feature, not a missing feature.

## Quick start (2 minutes)

You need Python 3 (already on Mac/Linux; on Windows install from python.org).

```sh
# 1. See today's sample digest (works offline)
./bin/news-karo seed
./bin/news-karo digest

# 2. Fetch live headlines (keyless, free)
./bin/news-karo fetch
./bin/news-karo board

# 3. Competitor check: did watchlist creators already post it? (72h)
./bin/news-karo competitors --init-watchlist   # editable watchlist.json
./bin/news-karo competitors

# 4. Score a story and make its script pack
./bin/news-karo score claude-5-6-telugu
./bin/news-karo pack claude-5-6-telugu
```

Story cards, the digest and packs are saved under `~/workspace/news-karo/`
(or `$NEWS_KARO_HOME` if you set it).

## Competitor watchlist

`news-karo competitors --init-watchlist` writes an editable
`watchlist.json`. Starter channels with verified IDs: Vaibhav Sisinty
(Indian AI) and Vamsi Bhavani (Telugu tech/AI news). AI Telugu and
Aasil Khan are placeholders — add their `UC...` channel ID (channel page
→ About → Share channel → Copy channel ID) and set `"enabled": true`.
Add your own competitors the same way. Only public YouTube channel RSS
is read; no login, no Instagram scraping. A failed feed makes the
result **UNKNOWN**, never **NOT SEEN**.

## What it deliberately does not do

- No scraping behind logins or paywalls. No Google News RSS as a commercial
  backbone (its terms are personal/non-commercial).
- No republishing article text or images. A feed/API image URL is **not**
  a licence — sources keep all their rights.
- No auto-posting, no voice/face cloning, no stripping AI labels or
  watermarks, no legal/medical/financial advice.

## Disclaimer

News Karo is a discovery and drafting aid. Headlines can be wrong, prices
and availability change, and vendor benchmarks are vendor claims. **Verify
every claim on the primary source before you post.** Nothing here is legal
advice. You are responsible for what you publish, including rights,
consent and AI-disclosure labels on your platform.

## Credit

**News Karo by Akhilesh Jonnala** — wedding-film editor and creator,
Hyderabad. If News Karo saves you an hour, credit "News Karo by Akhilesh
Jonnala" and tell another creator.

Licence: MIT (see `LICENSE`). Free for everyone, including commercial
use. The News Karo name/brand is not licensed — credit "News Karo by
Akhilesh Jonnala" and do not imply endorsement.
