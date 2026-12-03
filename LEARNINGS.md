# LEARNINGS.md — Haashiya for Obsidian

- The editor's source of truth is `Margin-Jason/obsidian/`; fixing editor bugs here gets overwritten by the next build.
- A 401 seen in the plugin was a wrong key in the Mac app's Keychain entry, not a plugin bug (Margin-Jason L-38);
  0.1.2 now re-reads a key changed in the app after a 401.
- BRAT installs from GitHub releases, so every version needs a release with `main.js`, `manifest.json`, `styles.css`.
