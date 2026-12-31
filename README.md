# blind-eval

[![validate](https://github.com/archi-ai-labs/blind-eval/actions/workflows/validate.yml/badge.svg)](https://github.com/archi-ai-labs/blind-eval/actions/workflows/validate.yml)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-8A63D2.svg)](https://docs.claude.com/en/docs/claude-code)

> A **Claude Code plugin** that finds out what you actually want: it shuffles
> several quick variants into one HTML ballot, you rate them blind, and it
> decodes your ratings into a read of your taste.

You know it when you see it, but you cannot put it in a prompt. So you describe a
direction, get one answer, and correct it round after round. Asking for options
helps less than it should, because each one arrives labelled "minimal", "bold" or
"recommended", and you end up rating the label. blind-eval takes the labels away
until you have finished.

**Requirements:** Claude Code, and any modern browser to open the ballot. If the
browser blocks clipboard access, the ballot shows your results in a box to copy
by hand. The ballot and the skill's instructions are in **Vietnamese**. Always-on
context cost: **0 tokens**, because the one skill is hidden from Claude until you
type it.

**Menu:** [Install](#-install) · [Usage](#-usage) · [How a round works](#-how-a-round-works) · [Uninstall](#-uninstall) · [For maintainers](#-for-maintainers) · [Roadmap](#-roadmap)

---

## 🚀 Install

Two ways to install. **Option 1 is recommended.**

### Option 1 — One command in your terminal ⭐

```bash
curl -fsSL https://archi-ai-labs.github.io/agent-marketplace/install.sh | bash -s -- --plugins blind-eval
```

This installs for every project (`~/.claude/settings.json`); add `--project` to
write `./.claude/settings.json` for the current folder only. It is safe to re-run:
it backs up `settings.json` first and aborts without touching it if the JSON is
invalid.

### Option 2 — Inside Claude Code (Windows / no bash)

```
/plugin marketplace add archi-ai-labs/agent-marketplace
/plugin install blind-eval@archi-ai-labs
```

`/plugin install` **does not default to global**. It asks for a scope:

- **User** — every project → **pick this for global**
- **Project** — this repo, shared (`.claude/settings.json`)
- **Local** — this repo, just you (`.claude/settings.local.json`)

> The shell form `claude plugin install blind-eval@archi-ai-labs` installs to
> **User** scope with no picker.

### ▶︎ After installing

1. Restart Claude Code (or run `/reload-plugins`).
2. If asked to trust the `archi-ai-labs` marketplace, approve it once.
3. Run **`/blind-eval:blind-eval`** followed by whatever you are undecided about.

<details>
<summary><b>Extras</b> — read the script first · local dev · what the installer writes</summary>

### Prefer to read the script before running it?

```bash
curl -fsSL https://archi-ai-labs.github.io/agent-marketplace/install.sh -o install.sh
less install.sh   # review
bash install.sh --plugins blind-eval   # then run
```

### Local dev — try it without installing

```bash
claude --plugin-dir /path/to/blind-eval   # session-only, writes no settings
```

### What the installer actually writes

The script deep-merges these two keys into the target `settings.json`; you can
add them by hand instead:

```json
{
  "extraKnownMarketplaces": {
    "archi-ai-labs": {
      "source": { "source": "github", "repo": "archi-ai-labs/agent-marketplace" }
    }
  },
  "enabledPlugins": {
    "blind-eval@archi-ai-labs": true
  }
}
```

</details>

---

## 💡 Usage

| Command | What it does | Writes files |
|---|---|---|
| `/blind-eval:blind-eval <topic>` | Build a blind ballot, then decode the ratings you paste back | Yes, under `.blind-eval/` only |

**Typical flow:** run the command → rate every option in the browser → copy the
results → paste them into the same chat → choose a second round or build the
winner.

```text
$ /blind-eval:blind-eval a tagline for my coffee shop
  → writes .blind-eval/round-1-<slug>.html; open it and rate #01 to #0N
$ (paste the copied results)
  → reveals which option was which, reads your taste, offers round 2 or the final build
```

Decode in the chat that made the ballot: the answer key exists only there, not in
the HTML file.

---

## 🎯 How a round works

- **Blind means blind.** Options are shuffled and numbered. The file carries no
  approach names, not even in a comment, and there is no reveal button.
- **Two options are there to test you.** When Claude picks the options itself, one
  is a wildcard that breaks an assumption you did not state, and one is an
  unrefined control. How you rate the control calibrates everything else. If you
  supply the options, only those appear.
- **The ballot is one file.** It works offline and makes no network requests of
  its own. Press `1` to `9` to rate, `A` and `D` to move, `F` for one at a time,
  `E` for unrated only and `Z` to undo.

---

## 🧹 Uninstall

```
/plugin uninstall blind-eval@archi-ai-labs   # remove the plugin
/plugin disable blind-eval@archi-ai-labs     # or only turn it off
/plugin marketplace remove archi-ai-labs     # also drop the catalog (optional)
```

Run `/reload-plugins` or restart to apply.

> Removing the marketplace uninstalls every plugin you installed from it.

A script install can also be undone by deleting
`extraKnownMarketplaces["archi-ai-labs"]` and
`enabledPlugins["blind-eval@archi-ai-labs"]` from `settings.json`, or by restoring
the timestamped `.bak` the installer left beside it. Ballots in `.blind-eval/` are
plain HTML files: they stay and keep working.

---

## 🛠️ For maintainers

<details>
<summary><b>Validate before sharing</b></summary>

```bash
claude plugin validate . --strict   # manifest + skill frontmatter
```

This runs on every push and PR via
[`.github/workflows/validate.yml`](.github/workflows/validate.yml). The catalog is
validated separately, in
[`archi-ai-labs/agent-marketplace`](https://github.com/archi-ai-labs/agent-marketplace).

</details>

<details>
<summary><b>Cut a release</b></summary>

The version lives in exactly one place, `.claude-plugin/plugin.json`.

1. Bump `version` in `plugin.json`.
2. Move the `Unreleased` notes into a dated section in [CHANGELOG.md](CHANGELOG.md).
3. Commit, push, wait for CI to pass, then tag: `git tag v<x.y.z> && git push --tags`.

> CI fails a tag `v<x.y.z>` that does not match `version` in `plugin.json`.

</details>

<details>
<summary><b>Project layout</b> — a standalone plugin, not a marketplace</summary>

```
blind-eval/
├── .claude-plugin/plugin.json      # the manifest (single source of version)
├── .github/workflows/validate.yml  # CI: tag check + validate --strict
├── skills/blind-eval/
│   ├── SKILL.md                    # hidden, writes: /blind-eval:blind-eval <topic>
│   └── resources/ballot-template.html  # the ballot shell
├── CHANGELOG.md
├── LICENSE
└── README.md
```

</details>

---

## 🗺️ Roadmap

- **A ballot in other languages.** The interface text is Vietnamese today; the
  gate is someone who wants to rate in another language.
- **Letting Claude offer a ballot on its own.** The skill runs only when typed.
  Opening it costs context in every session, so the gate is evidence that people
  forget the command when they need it.
