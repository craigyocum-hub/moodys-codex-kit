# Moody's listings kit for Codex (Ashton)

**Paste this repo link into Codex and say: Set yourself up from this repo.**

This kit gives your Codex the same Moody's / AIR CRE listings and Runner survey setup that the team's Grok Bot template has. You use it **on demand**: you ask, Codex searches. It does not run any scheduled pulls or Runner imports. Craig's bot already does the daily import.

**Moody's CRE (formerly AIR CRE) is https://members.moodyscre.com.** It is not moodys.com. moodys.com is a different website (Moody's corporate ratings).

---

## What's in this folder

| File | What it is |
| --- | --- |
| `AGENTS.md` | The always-on rules Codex follows every time you work in this folder. |
| `skills/moodys-listings-getting-started/` | First-time check: your Moody's login and Runner sign-in, using the team's default search settings. |
| `skills/moodys-on-demand-search/` | How to search Moody's when you ask, and report the results. |
| `skills/moodys-listing-no-duplicates/` | Checks before anything is added to Runner, so no property is entered twice. |
| `config.toml.example` | The two connections Codex needs: Runner Ultra, and a browser for Moody's. |
| `README.md` | This guide. |

---

## SETUP prompt (for Codex)

When the broker pastes this repo link and says "Set yourself up from this repo", Codex should:

1. Clone or download this repo into a working folder, for example `~/moodys-codex-kit` (keep `AGENTS.md` at the top of that folder, so Codex reads the rules when it runs there).
2. Copy the three skill folders from `skills/` into the broker's personal Codex skills folder, creating it if needed:
   - `~/.agents/skills/moodys-listings-getting-started/`
   - `~/.agents/skills/moodys-on-demand-search/`
   - `~/.agents/skills/moodys-listing-no-duplicates/`
   (Older Codex versions also read `~/.codex/skills/`. Use that only if `~/.agents/skills/` isn't picked up.)
3. Open `~/.codex/config.toml` (create it if missing). Append the `[mcp_servers.runner]` and `[mcp_servers.playwright]` blocks from `config.toml.example`, unless blocks with those names already exist. Never delete or overwrite the broker's existing settings, and never write a password or token into the file.
4. Tell the broker to run `codex mcp login runner` in Terminal and sign in to Runner with his own Lee email. Then Craig approves the connection in Runner.
5. Check Node.js is installed (`node -v`, needs 20 or newer) so the Playwright browser can run. If it's missing, tell the broker to install it from https://nodejs.org.
6. Restart Codex (or start a new session) in the `~/moodys-codex-kit` folder.
7. Report back starting with "Report ready:": which files were copied where, whether Runner and Playwright are connected, and anything the broker still needs to do. Then follow the `moodys-listings-getting-started` skill: open Moody's so the broker can sign in, check Runner, and run one sample search with the team defaults. Don't ask the broker for his name, submarkets, size range or FAR.
8. Never ask for, type, or store the broker's Moody's login. The broker signs in to https://members.moodyscre.com himself in the browser window.

---

## Before you start

1. **Codex** installed and signed in with your own OpenAI / ChatGPT account (the Codex app, the CLI or the IDE extension all read the same settings).
2. **Node.js 20 or newer**, which runs the browser connection. Download it from https://nodejs.org if you don't have it. To check, open Terminal (Mac) or Command Prompt (Windows) and type `node -v`.
3. **Your Moody's CRE login** (the one you share with Cole).
4. **Your own Runner account**, signed in with your Lee email.

---

## Manual steps (only if you set it up yourself instead of letting Codex do it)

### Step 1: Put the kit in a folder

Download this repo (green **Code** button → **Download ZIP**, then unzip), or clone it. Put the `moodys-codex-kit` folder somewhere easy to find, for example your Documents folder.

You will open Codex **in this folder** every time you want to search Moody's. Codex reads `AGENTS.md` from the folder you open it in.

### Step 2: Add the skills

Copy the three folders inside `moodys-codex-kit/skills/` into your personal Codex skills folder:

- **Mac:** `~/.agents/skills/` (in Finder: Go → Go to Folder… and type `~/.agents/skills`)
- **Windows:** `C:\Users\<your name>\.agents\skills\`

If the `skills` folder doesn't exist yet, create it. Afterward it should look like this:

```
~/.agents/skills/
  moodys-listings-getting-started/SKILL.md
  moodys-on-demand-search/SKILL.md
  moodys-listing-no-duplicates/SKILL.md
```

(`~/.codex/skills/` also still works on older Codex versions, but `~/.agents/skills/` is the current location.)

### Step 3: Add the two connections (Runner and the browser)

Open your Codex config file:

- **Mac:** `~/.codex/config.toml`
- **Windows:** `C:\Users\<your name>\.codex\config.toml`

Open `config.toml.example` from this kit and copy the `[mcp_servers.runner]` and `[mcp_servers.playwright]` blocks to the **bottom** of your `config.toml`. If a block with the same name is already there, don't add it again.

Or, in Terminal, run these two commands instead:

```
codex mcp add runner --url https://runner-ultra-mcp-production.up.railway.app/mcp
codex mcp add playwright npx "@playwright/mcp@latest"
```

### Step 4: Connect Runner with your own account

1. In Terminal, run: `codex mcp login runner`
2. A browser opens. Sign in to Runner with **your own Lee email** and approve the connection.
3. Craig approves the connection in Runner (Settings → AI Connections). Until he does, it may show "Awaiting approval".
4. Restart Codex, or start a new session, so it loads the Runner tools.

You don't need a Runner token or key for this. The browser sign-in handles it.

### Step 5: Your Moody's login

- When you ask Codex to search Moody's, it opens a browser window at https://members.moodyscre.com.
- **You type your Moody's login into that browser window yourself**, or fill it from your own password manager.
- Never put the Moody's login in `config.toml`, `AGENTS.md`, a skill file, or the chat.
- If Moody's emails a sign-in code, type it into the browser window yourself.

The browser keeps you signed in between searches, so you usually won't have to sign in every time.

### Step 6: First test

Open Codex in the `moodys-codex-kit` folder and type:

```
Let's set up my Moody's listings assistant. Follow the moodys-listings-getting-started skill.
```

Codex won't ask you about your name, submarkets, size range or FAR. It uses the team defaults below, and only needs your Moody's login (typed in the browser window) and your Runner sign-in. Then try a search, for example:

```
Search Moody's for industrial lease listings 20,000 to 50,000 SF in Riverside and Jurupa Valley.
```

Codex should open Moody's CRE, let you sign in if needed, and reply starting with **"Report ready:"**, with the results split into For sale and For lease.

To check Runner, try:

```
Using Runner Ultra, who am I signed in as?
```

It should show your own name, not someone else's.

---

## Team defaults (used automatically)

Codex uses these without asking. You can change any of them just by saying so in chat.

- **Market:** Inland Empire, East and West.
- **Size:** buildings 8,000 SF and up, for sale and for lease. Suites 9,000 SF available and up.
- **IOS (industrial outdoor storage):** IOS sites of any size. FAR (building SF ÷ land SF) of 0.35 or below counts as IOS, even with dock-high doors.
- **Results:** here in chat, split into For sale and For lease.

---

## Sharing the Moody's login with Cole

Ashton and Cole share one Moody's login. Moody's allows **one session per login**, so when one person's Codex signs in, the other person gets signed out.

- Take turns. Before you search, make sure Cole isn't using Moody's right now.
- When your search is finished, ask Codex to **sign out of Moody's**.
- If you get signed out in the middle of a search, the other person is probably using it. Wait, then sign back in.

## Rules Codex follows (summary)

- Search Moody's only when you ask. No scheduled pulls or Runner imports.
- Moody's searches are read-only.
- Add a listing to Runner only when you ask, and only after checking for duplicates by address and APN.
- Surveys are made by Runner, as drafts. You send them.
- Reports start with **"Report ready:"**. Requests for your decision start with **"Approval needed:"**.
- Nothing goes out to anyone (email, text) without your approval.
- 1730 S E St, San Bernardino is retail and is left out.
