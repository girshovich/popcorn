# 🍿 Popcorn

**Your personal and household movie recommender with memory.**

Popcorn learns what you and the people you watch with enjoy, remembers what you've seen, and recommends movies, series, and anime tailored to your tastes. It's useful from day one and gets better the more you use it.

It runs inside **ChatGPT or Claude** and stores your viewing history, preferences, and watchlist privately in **your own Google Drive**. No external database or separate app required.

## What you can do

<table>
  <tr>
    <td><img src="demo.gif" width="350"></td>
    <td valign="top">Just chat naturally:

- “What should we watch tonight? Mix our watchlist with new picks.”
- “Recommend something like *Paddington 2*.”
- “Find something the whole family will enjoy.”
- “I don't like horror movies.”
- “We watched *The Fall Guy*. I liked it, Anna loved it.”
- “Save this one to my watchlist.”
- “What kind of movies do I usually like?” 

Popcorn remembers individual tastes, shared preferences, viewing history, and recent recommendations across conversations.</td>
  </tr>
</table>

## Setup

### ChatGPT

1. Download the latest Popcorn ZIP from this repository.
2. Write this to ChatGPT: "@Plugin Creator create a personal plugin named Popcorn from the attached ZIP"
3. Open [Google Drive for ChatGPT](https://chatgpt.com/plugins/plugin_connector_1p_ab21a553bfbc81919ea8fd1858e3ffa7) and press **Install**.
4. Mention "@Popcorn" in any ChatGPT chat to start. Approve Drive access when prompted.

**To update:** Download the latest ZIP, open ChatGPT → Plugins, find Popcorn, click ··· → Upload new version. Or ask @Plugin Creator in chat.

### Claude

1. Download the latest Popcorn ZIP and `project_Instructions.md` from this repository.
2. Extract four files from `skills/popcorn/references/` inside the ZIP: `CORE_LOGIC.md`, `DATA_SCHEMA.md`, `RECOMMENDATION_RULES.md`, and `EXAMPLES.md`.
3. Create a Claude Project, add the four files to its project knowledge, and paste `project_Instructions.md` into its project instructions.
4. Connect Google Drive with access to Docs and Sheets, including editing permissions. Start chatting in the project.

**To update:** Replace the four project knowledge files from the latest ZIP and refresh the project instructions from `project_Instructions.md`.

### After setup

**That's it!** Popcorn creates its own files in Google Drive and keeps them updated as you chat. It will guide you through onboarding. For shared household memory, family members can connect the same Google Drive account. 

## Privacy

You chat with ChatGPT or Claude and your data stays in your Google Drive, where you can inspect, edit, export, or delete it. Popcorn doesn't use any databases and sends nothing to the plugin developer.
