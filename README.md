## Jeffrey Gbeho

Software engineer in Montreal. I ship tools that people install, and I keep maintaining them once they do.

### tilo: Windows 11 snap layouts for the Cinnamon desktop

[![Dragging a window to the top of the screen, picking a layout, and the window landing in it](https://raw.githubusercontent.com/JeffreyGbeho/tilo/main/assets/demo.gif)](https://github.com/JeffreyGbeho/tilo)

Cinnamon ships with eight hardcoded snap zones and no way to add a ninth. [tilo](https://github.com/JeffreyGbeho/tilo) replaces them with a layout picker, a zone editor and saved window groups.

- Runs inside the desktop's own JavaScript engine (GJS): no daemon, no dependencies, no config files.
- Installs with `apt install tilo` from a signed apt repository that I build and publish myself.
- Tested against a live Cinnamon session, not only in isolation.
- Submitted to the official Linux Mint extensions catalog ([PR #1151](https://github.com/linuxmint/cinnamon-spices-extensions/pull/1151)).

### leetcode-tracker: LeetCode to GitHub, automatically

[![GitHub stars](https://img.shields.io/github/stars/JeffreyGbeho/leetcode-tracker?style=flat)](https://github.com/JeffreyGbeho/leetcode-tracker/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/JeffreyGbeho/leetcode-tracker?style=flat)](https://github.com/JeffreyGbeho/leetcode-tracker/forks)
[![Chrome Web Store rating](https://img.shields.io/chrome-web-store/rating/mojbjmadgddjbhokmpgnceiplpdkaodj)](https://chromewebstore.google.com/detail/leetcode-tracker/mojbjmadgddjbhokmpgnceiplpdkaodj)
[![CI](https://github.com/JeffreyGbeho/leetcode-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/JeffreyGbeho/leetcode-tracker/actions/workflows/ci.yml)

A Manifest V3 Chrome extension that commits every accepted LeetCode solution to a repository of your choice. [Source](https://github.com/JeffreyGbeho/leetcode-tracker) · [Chrome Web Store](https://chromewebstore.google.com/detail/leetcode-tracker/mojbjmadgddjbhokmpgnceiplpdkaodj)

- In production since 2023, and kept working through LeetCode's interface changes.
- 25 user-reported issues closed, and pull requests merged from three outside contributors.
- 20 languages supported, bulk sync of past solutions, problem statements converted to Markdown inside a service worker with no DOM.

### quorum: multi-agent development that stays in scope

[quorum](https://github.com/JeffreyGbeho/quorum) is a Claude Code plugin built on one rule: several agents can think, only one writes. Each run declares the files it may touch, and a hook blocks every write outside that scope, so the limit does not depend on the model following instructions.

### Team work

Nine pull requests merged in [Pinqo marketplace-app](https://github.com/Pinqo-community/marketplace-app/pulls?q=is%3Apr+author%3AJeffreyGbeho+is%3Amerged), a Spring Boot marketplace backend: the move to a Maven modulith architecture, the GitHub Actions pipeline, mail and MinIO storage services, user accounts.
