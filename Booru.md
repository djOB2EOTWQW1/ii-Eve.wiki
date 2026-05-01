# Booru

The Booru module is an anime image browser built into the shell's sidebar. It lets you pull images from Danbooru or Gelbooru without leaving your desktop — browse by tags, flip through results, save what you like.

The upstream version worked but had some rough edges. ii-eve fixes those and adds proper API auth support, more commands, and a settings UI that's actually findable.

---

## Basic usage (no account needed)

You don't need an API key to use the Booru. Open the left sidebar (`Super + O`) and switch to the Booru tab. Type a tag in the search box and hit enter. That's it.

By default it uses yande.re. If you want Danbooru instead, open the settings (see below) and switch the provider.

---

## Settings

There's a settings in the Booru panel. From there you can:

- **Switch provider** between Danbooru and Gelbooru
- **Enter API credentials** for whichever provider you're using
- **Set your Gelbooru Pass Hash** for favorites
- See what credentials each provider actually expects (there's a small info banner explaining it)

---

## Logging in — Danbooru

In the settings panel, select Danbooru as the provider, then fill in your **username** and **API key**. You can find your API key on the Danbooru website under your account settings.

Logging in lets you access your favorites and use features that require an account.

---

## Logging in — Gelbooru

Gelbooru uses a **User ID** + **API key** pair for most authenticated requests, and a separate **Pass Hash** if you want the favorites system to work properly.

All three fields are in the settings. The Pass Hash is a bit obscure. You can find it in your browser's cookies when you're logged into Gelbooru (look for `pass_hash`).

---

## Extra commands

A few things you can do that aren't immediately obvious:

- **Page limit** — you can set how many results to load per page
- **History** — the module keeps a history of your recent searches, with deduplication so the same tag doesn't show up twice in a row
- **Thumbnail** — toggles between different thumbnail sizes
