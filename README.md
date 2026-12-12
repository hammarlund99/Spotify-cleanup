<div align="center">

# 🎧 Spotify Cleanup with Claude

**Turn a messy Spotify library into one you actually enjoy using – and keep it that way.**

A ready-to-use prompt system for Claude. You approve every change. Nothing gets lost.

![Made for Claude](https://img.shields.io/badge/Made%20for-Claude-D97757?style=for-the-badge)
![Spotify](https://img.shields.io/badge/Spotify-1DB954?style=for-the-badge&logo=spotify&logoColor=white)
![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey?style=for-the-badge)
![Setup: 5 minutes](https://img.shields.io/badge/Setup-5%20min-blue?style=for-the-badge)

[**Get started →**](#-get-started-in-5-minutes) · [Prompts](prompts.md) · [Instructions](spotify-cleanup-instructions.md)

</div>

---

## 😩 Sound familiar?

- 147 playlists, and you play 6 of them
- Three versions of *"Chill"*, *"chill vibes"* and *"CHILL 2"*
- Playlists you don't recognise, made by who knows when
- Liked Songs is a 2,000-track junk drawer
- You've meant to sort it out for years

**This fixes that – once, properly – and then keeps it tidy with a 10-minute routine.**

---

## ✨ What you get

| | |
|---|---|
| 🧹 **Deep clean** | A full inventory, a folder structure built around how *you* listen, a naming convention, and a verdict for every playlist: keep, rename, move, merge or archive. |
| 📥 **Inbox & 🪦 Graveyard** | New finds land in an Inbox. Each cleanup sorts them into your playlists. Songs you can't decide on twice are buried in the Graveyard – and can be rescued for 3 months. |
| ❤️ **Liked Songs triage** | Use the heart button as a dump? New likes get sorted into playlists too. |
| 💿 **Artists, albums, podcasts** | Tidied after the playlists, with a cap per run, so playlists stay front and centre. |
| 🔁 **Cleanup runs** | Each run picks up everything since the *last* run – two weeks or two months, it doesn't matter. |

---

## 🛡️ You stay in control

Claude never changes anything on its own. Every proposal comes as a **Change Plan**:

| # | Action | Object | From → To | Why | Risk | Reversible? |
|---|---|---|---|---|---|---|
| 1 | Rename | `chill vibes` | → `🌙 Chill` | Matches naming convention | Low | ✅ |
| 2 | Merge | `CHILL 2` | → `🌙 Chill` | 84% track overlap | Med | ✅ |
| 3 | Archive | `Party 2019` | → `🗄 Archive` | Not played in 3 years | Low | ✅ |

You answer in one line:

```
Approve 1, 3. Skip 2.
```

> [!IMPORTANT]
> **Archive before delete.** Removed playlists go to an `🗄 Archive` folder first. Deleting requires you to write `delete` explicitly – never in the same round as archiving.

> [!NOTE]
> **Shared playlists are never touched.** Collaborative playlists and ones shared with friends or family are reported on, never changed.

---

## 🚀 Get started in 5 minutes

**1. Download** [`spotify-cleanup-instructions.md`](spotify-cleanup-instructions.md)

**2. Fill in the ✏️ fields** – about 2 minutes:

- 🎯 your listening contexts *(or write `UNKNOWN` and Claude suggests them)*
- 🤖 who makes the changes: Claude, you, or a mix
- 🔀 can a song live in several playlists?
- ❤️ is Liked Songs a real collection or a heart-button dump?
- 🌍 the language you want answers in

**3. Create a Claude Project** and paste the whole file into its instructions.

**4. Connect Spotify** – Claude checks for a **Spotify connector** first and uses it for everything it supports. For the rest (or if you have no connector), it uses the browser, so also log in to [open.spotify.com](https://open.spotify.com) in the browser Claude uses.

**5. Start a chat** in the Project and type:

```
Start Phase 0
```

> [!TIP]
> No connector and no browser access for Claude? It still works. Claude asks you to paste or export your playlists, and you click through the approved changes yourself.

---

## 🗺️ The journey

| Phase | | What happens | Changes anything? |
|:---:|---|---|:---:|
| **0** | 🔍 Inventory | Reads your library, gives you a diagnosis | ❌ |
| **1** | 🏗️ Structure | Two folder structures, stress-tested | ✅ after approval |
| **2** | 🧹 Cleanup | Keep / rename / move / merge / archive | ✅ after approval |
| **3** | 💡 Smart ideas | Suggestions ranked by value vs effort | ❌ |
| **4** | 🔁 Routine | Sets up Inbox, Graveyard and the first log | ✅ after approval |

Claude stops after every phase and waits for you.

---

## 🔁 Keep it tidy

Whenever you feel like it – two weeks or two months later – start a new chat in the Project:

```
Spotify cleanup run. Follow the Project rules.
```

Each run ends with a **snapshot log** (`spotify-log-YYYY-MM-DD.md`). Save it in the Project and the next run compares against it. The date of the last cleanup is also written in your Inbox playlist's description, so the routine works even if a log goes missing.

👉 More prompts for steering, approving and undoing: [`prompts.md`](prompts.md)

---

<details>
<summary><b>📁 What's in this repo</b></summary>

<br>

| File | Purpose |
|---|---|
| [`spotify-cleanup-instructions.md`](spotify-cleanup-instructions.md) | The Project instructions – a template with ✏️ fields to fill in. |
| [`prompts.md`](prompts.md) | Short prompts for starting, steering, approving and undoing. |
| [`LICENSE`](LICENSE) | CC BY 4.0. |

</details>

<details>
<summary><b>🧰 What you need</b></summary>

<br>

- A Claude account with **Projects**.
- For Claude to read and change your library itself:
  1. the **Spotify connector** in Claude (used first, for whatever it supports), and/or
  2. Claude with browser access (e.g. the built-in browser in the Claude desktop app, or Claude in Chrome), logged in to open.spotify.com – used for everything the connector can't do.
- Without either: Claude asks you to paste or export your playlists, and you make the approved changes yourself.

</details>

<details>
<summary><b>💡 Good to know</b></summary>

<br>

- Spotify changes its apps often. The instructions tell Claude to **check** how folders, pins and filters work in *your* Spotify instead of assuming.
- Unfollowing artists can change your recommendations. Claude asks before proposing it.
- Deleted playlists can usually be recovered from your Spotify account page for a limited time – but with archive-first, you should rarely need that.
- Not affiliated with Spotify or Anthropic.

</details>

---

## 💬 Feedback

Tried it? Found something that breaks? Have an idea? **Open an issue** – I'd love to hear how it went.

## 📄 License

[CC BY 4.0](LICENSE) – free to use, adapt and share, also commercially, as long as you credit the original:

> Based on *Spotify Cleanup with Claude* by Lisa Hammarlund, licensed under CC BY 4.0.

<div align="center">
<br>

**Made with 🎧 and Claude by Lisa Hammarlund**

</div>
