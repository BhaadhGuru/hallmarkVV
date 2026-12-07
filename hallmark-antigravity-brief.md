# Hallmark — Antigravity prep brief

Source: @rakeshmahantiai1 carousel, Dec 7, 2026 — "7 Free Tools that replace paid apps." Brandon was on slide 5.
Repo: https://github.com/nutlope/hallmark — 68k stars, MIT license, actively maintained (last update Dec 7, 2026). Made by Together AI. Local clone: `~/workspace/hallmark`.

## What it is

A design skill for coding agents (Claude Code, Codex, Cursor, OpenCode) that stops web pages looking AI-made. On each build it deals three themes from a catalog of fifty — each theme is a material (paper, type, color, surfaces, components) rather than a layout — and builds the page around what the visitor came to do. Then it opens the finished page in a real browser and lints it against the tells that read as machine-made: eyebrow labels above every heading, one colored word in a headline, an email signup at the end of every page, a hero that misses the screen. A fresh-context reviewer gets the last word. It can also rebuild an existing page keeping its content and wiring (`/hallmark redesign <path>`) or just report on one (`/hallmark audit <path>`), and a custom mode designs from the prompt alone.

## Why test it

Brandon builds client pages — the contentcreator.solutions storefront pivot, client intro pages, the CPA client hub. A page that looks obviously AI-made costs trust. Hallmark is the design-quality gate his agent builds don't have yet: same agent, better-looking output, with a linter that catches the slop before it ships.

## Install

One command: `npx skills add nutlope/hallmark -g` (global), or leave off `-g` for the current project. For Claude Code, `/plugin marketplace add nutlope/hallmark` then `/plugin install hallmark@hallmark`. It runs through Node, with a local linter and screenshot helpers.

## Antigravity angle

Hallmark is an Agent Skills-format skill (SKILL.md plus reference files and scripts), so Antigravity can take it as a skill the same way it takes his others. Test it there on a real page — the storefront or a client intro — and compare the output against a build without it.

## GitHub status

A fork to Brandon's GitHub (BhaadhGuru) is pending — his GitHub connection's token refresh is failing, so the push can't run until he reconnects GitHub in Muse Settings (Settings → Connectors → GitHub → remove BhaadhGuru, then reconnect). Once reconnected, fork `nutlope/hallmark` and push this brief alongside it. Until then, this brief lives in Drive "AI stuff" where Antigravity can already see it.

## Same carousel, other tools

The carousel listed six more free tools. Not prepped — say the word if any of these is worth the same treatment: Zero Breach Toolkit (offline spyware checks), Cloudflare Security Audit (AI security auditing), VoiceStudio (local AI voice cloning and dubbing), CleanYourTV (ad-free Android TV launcher), Survival LLM (offline AI assistant and survival library), DeepTutor (AI learning workspace). Note: the carousel's final slide is comment-gated ("comment TOOLS for the links") — the gate was not used; the repo above was verified independently.
