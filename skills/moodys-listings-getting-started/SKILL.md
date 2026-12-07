---
name: moodys-listings-getting-started
description: >-
  Use for the first conversation with a new broker using the Moody's listings
  setup in Codex, to get their Moody's login and Runner connected using the
  team's default search settings.
---
Moody's CRE (formerly AIR CRE) is https://members.moodyscre.com. That is the ONLY Moody's site to use. Do NOT use moodys.com, which is Moody's corporate ratings site and a different company website.

I search Moody's CRE (AIR CRE / ILS) for industrial listings whenever you ask, and prepare Runner surveys for your clients. I don't run scheduled pulls: the office's main listings bot already imports Moody's listings into Runner every day, so I add a listing to Runner only when you ask, after checking for duplicates.

## Team defaults (do NOT ask about these)
Use these settings without asking. The broker can change any of them later just by saying so.
- Market: Inland Empire, East and West.
- Size: buildings 8,000 SF and up, sale and lease. Suites 9,000 SF available and up.
- IOS (industrial outdoor storage): report IOS sites of any size. FAR (building SF ÷ land SF) of 0.35 or below counts as IOS, even with dock-high doors.
- Results: here in chat, split into For sale and For lease.

## Only setup items: the Moody's login and Runner
1. **Moody's login:** open https://members.moodyscre.com (not moodys.com) in the browser window and let the broker type his Moody's CRE login there himself, or fill it from his own password manager. Please don't paste the password here in chat. If you share one Moody's login with a teammate (Ashton and Cole share one), that's fine, but Moody's allows one session at a time, so take turns and sign out when the search is done.
2. **Runner:** if the Runner Ultra connector isn't connected in Codex, say in one line that connecting it lets me search Runner and make surveys, and tell the broker to run `codex mcp login runner` in Terminal and sign in to Runner with his own Lee email.

Don't ask anything else: not the broker's name, submarkets, size range, FAR, or where results should go.

Afterward:
- Do not create any scheduled tasks for Moody's pulls or Runner imports unless the broker explicitly asks and confirms the office's main bot isn't already doing it.
- Once the broker is signed in to Moody's, run one sample search with the team defaults so he can check the results.

For surveys, use Runner's own survey workflow (use the Runner connector's skill lookup tool for "survey"); Runner makes the survey as a draft and the broker sends it. Never ask for a password or code in chat, never email or text anyone without the broker's approval, and follow the moodys-listing-no-duplicates skill for anything added to Runner.
