# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is a GitHub **profile README** repository (`<username>/<username>`): the only file of substance is `README.md`. GitHub renders it on the profile page at github.com/dinmuhammad05. There is no build, lint or test tooling. A change is "tested" by previewing the rendered Markdown/HTML (GitHub's preview, or pushing to a branch and viewing the file on github.com).

GitHub's renderer sanitizes HTML: no `<style>`, no `<script>`, no inline `style=` attributes, no custom classes. Layout relies only on `align`, `width`, `valign`, `<table>`, `<p>`, `<br/>`, `<picture>` and images.

## README structure

Sections are delimited by banner comments (`<!-- ═══════ NAME ═══════ -->`) and separated by `---`. In order: HEADER (capsule-render wave banner), TYPING (readme-typing-svg), SOCIAL (badges + profile-view and follower counters), ABOUT (a TypeScript object snippet plus a quick-facts table), TECH STACK, a commented-out Featured Projects template, SOFT SKILLS, then CTA + FOOTER (a mirrored capsule-render wave).

- The **Featured Projects** block is an HTML comment containing a fill-in template whose placeholder text is in Uzbek (`LOYIHA_LINKI` = project link, `Loyiha nomi` = project name). To enable it, remove the surrounding `<!--` / `-->` and replace the placeholders.
- The job title ("Full-Stack Developer • Backend Focused") appears in the header banner, the typing SVG and the About section. Keep all three in sync when changing it.
- Tech-stack facts are repeated in the About `const` snippet, the quick-facts table and the badge lists. Update all of them together.

## Visual conventions

- **Palette** (Tokyo Night–derived), used across the banner, typing SVG, counters and footer: `1A1B27` (dark), `414868` (mid), `7AA2F7` (accent), `0D1117` (GitHub dark background, used for chips and labels).
- **Tech badges** are shields.io dark chips: `https://img.shields.io/badge/<Name>-0D1117?style=flat-square&logo=<simple-icons-slug>&logoColor=<brand hex>`. In badge names, `_` renders as a space and `/` must be encoded as `%2F`.
- Only use a `logo=` slug that exists in simple-icons. For tech without a slug (gRPC, TypeORM, Mongoose, RAG, and most local payment gateways), omit `logo` rather than substituting a wrong logo. Payment-gateway badges use a brand-colored background instead of `0D1117`; the colors for Uzum Bank, Octobank and Pay4Game are approximate.
- **Social / CTA badges** use `style=for-the-badge` with the brand background so the primary actions stand out from the `flat-square` chips.
- **Soft-skill badges** are single-part accent chips (`7AA2F7`).
- Text in capsule-render and readme-typing-svg URLs must be URL-encoded (`%20` for a space, `%E2%80%A2` for •, `%26` for &; typing-svg lines use `+` for spaces and `;` between lines).

## External image services

Use only services that render reliably through GitHub's image proxy: shields.io, capsule-render.vercel.app, readme-typing-svg.demolab.com and komarev.com. The GitHub stats, top-langs, trophy, streak and activity-graph cards were removed on purpose: their public Vercel/Heroku instances return 429/5xx errors or are dead, so they show as broken images. Don't re-add them unless they are self-hosted or generated in CI.
