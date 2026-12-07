---
name: moodys-on-demand-search
description: >-
  Use when the broker asks to search Moody's / AIR CRE for listings (a size
  range, city, sale or lease, IOS), or to add a Moody's listing to Runner.
---
Moody's CRE (formerly AIR CRE) is https://members.moodyscre.com. That is the ONLY Moody's site to use. Do NOT use moodys.com, which is Moody's corporate ratings site and a different company website.

# On-demand Moody's search

1. Open https://members.moodyscre.com in the browser (Playwright browser tools). If the page asks for a sign-in, tell the broker the browser window is open and let him type his own Moody's login there, or fill it from his own password manager. Never ask him to paste it in chat, and never use another person's login. If he shares the login with a teammate (Ashton and Cole), check that the teammate isn't using Moody's right now, and sign out of Moody's when the search is done.
2. Search read-only (never edit, save, export or send anything on Moody's) with the broker's criteria (submarket, SF range, sale or lease, date added, dock or grade-level doors).
   **Fall back to the team defaults** for anything the broker doesn't specify, without asking:
   - Market: Inland Empire, East and West.
   - Size: buildings 8,000 SF and up, sale and lease. Suites 9,000 SF available and up.
   - IOS: include IOS sites of any size. FAR (building SF ÷ land SF) of 0.35 or below counts as IOS, even with dock-high doors.
3. Leave out listings showing 0 SF or no current availability, and leave out 1730 S E St, San Bernardino (retail). When filtering by dock-high doors, check the dock count against the building record and the flyer, not just the listing page.
4. Report in chat, split into For sale and For lease, each as a markdown link to its Moody's page with city, available SF, price or rate, and broker. Start with "Report ready:".
5. Runner: only when the broker asks, add or update listings in Runner through the Runner Ultra connector, following the moodys-listing-no-duplicates skill. Never set up a scheduled import; the office's main bot already does the daily Runner import.
6. If the broker wants the results in a survey, use Runner's own survey workflow (Runner connector skill lookup for "survey"); Runner makes it as a draft and the broker sends it.
