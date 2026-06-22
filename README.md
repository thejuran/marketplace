# thejuran marketplace

A Claude Code plugin marketplace — the single catalog for all `thejuran` plugins.
This repo contains **only** the marketplace index; each plugin lives in its own
repository and is referenced here.

## Install

Add the marketplace once, then install any plugin from it:

```
/plugin marketplace add thejuran/marketplace
/plugin install vibe-check
/plugin install phi-compli
```

The first command registers this catalog (only needed once). After that, install
or update any listed plugin by name.

## Plugins

| Plugin | What it does | Source |
| --- | --- | --- |
| **vibe-check** | AI-powered parallel code review for your uncommitted diff, before you commit. | [thejuran/vibe-check](https://github.com/thejuran/vibe-check) |
| **phi-compli** | Audit a codebase for PHI exposure and HIPAA Security Rule technical-safeguard gaps, then produce a plain-language report with concrete Claude Code fixes. | [thejuran/phi-compli](https://github.com/thejuran/phi-compli) |

## How this catalog works

Each entry uses a `git-subdir` source that points at the plugin's own repository
(`url`), the path to the plugin within it (`path`), and the branch or tag to track
(`ref`). The catalog holds no plugin code — updating a plugin means tagging/pushing
in *its* repo; updating this catalog is only needed to add/remove a plugin or change
which `ref` is tracked.
