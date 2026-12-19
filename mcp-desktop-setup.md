# Connecting Claude to Everpure Intelligence

The Everpure Intelligence plugin connects Claude to Everpure's classified content library: search it, get recommendations for a prospect, and build buyer journeys, all from a normal Claude chat.

## Step 1 — Get your personal API key

Ask Brandon for one (email: bspencer@everpuredata.com, Slack: @Brandon). It starts with `evp_`. Each teammate gets their own key, so don't share yours or paste it into a chat. Your key can read and search; it can't change anything.

## Step 2 — Give Claude your key

The plugin reads your key from a setting named `EVERPURE_API_KEY`. Set it once, then **quit Claude completely and reopen it** so it picks the setting up.

**Mac.** Open Terminal and run both lines, with your key in place of `evp_your_key`:

```bash
launchctl setenv EVERPURE_API_KEY "evp_your_key"
echo 'export EVERPURE_API_KEY="evp_your_key"' >> ~/.zshrc
```

The first line covers the Claude app; the second covers Claude Code in a terminal. The app setting is cleared when the Mac restarts, so run the first line again after a restart.

**Windows.** Open PowerShell and run:

```powershell
setx EVERPURE_API_KEY "evp_your_key"
```

## Step 3 — Add the plugin

Download [everpure-intelligence.zip](./installers/everpure-intelligence.zip).

**Claude desktop app:** open **Customize → Plugins**, choose to upload a plugin, and pick the zip. The menu labels can differ a little between app versions.

**Claude Code in a terminal:** unzip the file to a folder you'll keep, then start Claude Code with it:

```bash
claude --plugin-dir ~/everpure-intelligence
```

## Step 4 — Check it works

Start a new chat and ask:

> Using Everpure Intelligence, find three healthcare case studies.

You should get real titles with links. If Claude reports the server **rejected the Authorization header (401)**, it couldn't read your key: check Step 2 and fully quit and reopen Claude.

## What you can ask

- "What do we have on ransomware recovery for a CISO?"
- "Recommend content for a healthcare CIO evaluating storage for AI."
- "Build a buyer journey for a financial services infrastructure lead."
- "Which case studies feature Rivian?"

If you lose your key or think it has leaked, tell Brandon. He can revoke it and send you a new one.
