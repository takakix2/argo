# argo

[日本語版はこちら (README_JA.md)](./README_JA.md)

A real shell in your pocket — a terminal with panes, SSH, and sessions that
survive disconnects.

This repository ships **prebuilt Android releases**. The source is private.

## Install (Android)

1. Download the `.apk` from [Releases](../../releases)
2. Allow "install from unknown sources" when prompted
3. Open the downloaded file

**Requirements**: Android 7.0 (API 24) or newer, **arm64-v8a** device.

**Note**: builds signed with a different key cannot be installed over each
other. If you already have a build from somewhere else, uninstall it first.
Builds published here share one key, so they update in place.

> ⏳ **A beta build stops working 180 days after it was built.** The exact date
> is in **Settings → Help → About**. When it expires, replace it with a newer
> build from this page.

## Beta feedback

This is a beta, and **the reports are what turn it into quality**.

**Most likely to break** — these are the ones worth poking at:

1. **Japanese input / IME** — conversion, and the symbol bar above the keyboard
2. **Reattach after a disconnect** — SSH into a machine, switch to airplane mode
   or close the app, then come back
3. **Split panes** — **☰** at the top right → *Split right*. Tablets in
   landscape especially
4. **Ordinary shell work** — pipes, redirects, completion

**How to report** — on [Discord](https://discord.gg/XU2GZcrRR4):

- What you did, and what happened (a screenshot helps)
- Paste the few lines from **Settings (⚙) → Help → About → Copy**
  (version, build, and device info)

## Status

Beta.
