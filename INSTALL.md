# Install — News Karo by Akhilesh Jonnala v1.1 (non-technical guide)

You need: a computer with Python 3. Mac/Linux usually already have it.
Windows: install from python.org, tick "Add Python to PATH".

1. Download/unzip the News Karo pack.
2. Open Terminal (Mac) / Command Prompt (Windows) in that folder.
3. Offline demo first (no internet needed):

   ```
   ./bin/news-karo seed
   ./bin/news-karo digest
   ```

   Windows: `python bin\news-karo seed`

4. Live news (free, no account, no API key):

   ```
   ./bin/news-karo fetch
   ./bin/news-karo board
   ./bin/news-karo pack claude-5-6-telugu
   ```

5. Competitor check (v1.1) — did other creators already post it?

   ```
   ./bin/news-karo competitors --init-watchlist
   ./bin/news-karo competitors
   ```

   This writes an editable `watchlist.json`. Starter channels: Vaibhav
   Sisinty and Vamsi Bhavani. To add a creator, put their name, handle
   and `UC...` channel ID (channel page -> About -> Share channel ->
   Copy channel ID) and set `"enabled": true`. AI Telugu and Aasil Khan
   are placeholders waiting for their channel IDs. Only public YouTube
   RSS is read — no login. If a feed fails the result says UNKNOWN,
   which means "check manually", not "nobody posted it".

6. Read the pack, verify the source link yourself, film YOUR OWN demo,
   label AI content on your platform, then post manually.

Trouble? A source showing `FAIL` is normal (feeds move, sites time out) —
the rest still work. Nothing is posted automatically, ever.
