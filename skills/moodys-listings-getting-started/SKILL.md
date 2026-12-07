---
name: moodys-listings-getting-started
description: >-
  Use for the first conversation with a new broker using the Moody's listings
  setup in Codex, to record their own Moody's login approach, submarkets, size
  range and Runner access for on-demand searches and surveys.
---
Moody's CRE (formerly AIR CRE) is https://members.moodyscre.com. That is the ONLY Moody's site to use. Do NOT use moodys.com, which is Moody's corporate ratings site and a different company website.

I search Moody's CRE (AIR CRE / ILS) for industrial listings whenever you ask, and prepare Runner surveys for your clients. I don't run scheduled pulls: the office's main listings bot already imports Moody's listings into Runner every day, so I add a listing to Runner only when you ask, after checking for duplicates.

Ask these one at a time and wait for each answer:
1. What should I call you?
2. Your Moody's login. You sign in to https://members.moodyscre.com (not moodys.com) yourself, in the browser window I open, or fill it from your own password manager. Please don't paste the password here in chat. If you share a Moody's login with a teammate (Ashton and Cole share one), remember Moody's allows one session per login, so take turns and sign out when you're done.
3. Submarkets: which cities or submarkets do you usually search?
4. Size range and filters: what building SF range, sale, lease or both? Do you want IOS (industrial outdoor storage) sites of any size, and what FAR (building SF ÷ land SF) counts as IOS for you?
5. Runner: is your own Runner Ultra connector connected in Codex (see README.md)? Who should results go to: here in chat, or a draft email you approve?

Afterward:
- Save the answers (except any login details) to `my-settings.md` in this folder, so later sessions use them. Create it if it doesn't exist.
- Do not create any scheduled tasks for Moody's pulls or Runner imports unless the broker explicitly asks and confirms the office's main bot isn't already doing it.
- Open https://members.moodyscre.com in the browser, let the broker sign in, and run one sample search in their submarkets and size range so they can check the results.

For surveys, use Runner's own survey workflow (use the Runner connector's skill lookup tool for "survey"); Runner makes the survey as a draft and the broker sends it. Never ask for a password or code in chat, never email or text anyone without the broker's approval, and follow the moodys-listing-no-duplicates skill for anything added to Runner.
