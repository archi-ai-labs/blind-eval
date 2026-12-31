# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and versions live in `.claude-plugin/plugin.json` (the single source of truth for
the plugin version).

## [Unreleased]

## [0.1.0] - 2026-12-31

First release.

### Added

- Skill `blind-eval`: builds a shuffled HTML ballot, then decodes the ratings you
  paste back and offers a second round. It writes files, so it runs only when
  typed.
- `ballot-template.html`: the ballot shell, with filters, one-at-a-time view,
  keyboard shortcuts, undo history and a copy button with a manual fallback. It
  makes no network requests.
