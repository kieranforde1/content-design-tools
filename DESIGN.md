---
name: Content design tools
description: The design language of the viewer, a prototype that shows a glossary, a check and patterns for a product's published text, here for Fernway, a fictional company.
colors:
  paper: "#F7F7F8"
  ink: "#16181D"
  blue-200: "#B6CCFA"
  blue-300: "#7FA3F0"
  blue-500: "#3D6BD4"
  blue-600: "#2B52AE"
  blue-700: "#1F3C82"
  red-2: "#FFB4AB"
  red-6: "#B3261E"
  muted: "#5B5D63"
  line: "#DCDDE0"
  control-line: "#84868C"
  chip: "#EBECEE"
typography:
  display:
    fontFamily: ui-serif, Charter, Georgia, serif
    fontSize: 34px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.01em
  heading:
    fontFamily: ui-serif, Charter, Georgia, serif
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.3
  body:
    fontFamily: system-ui, -apple-system, Segoe UI, Roboto, sans-serif
    fontSize: 16px
    lineHeight: 1.6
  small:
    fontFamily: system-ui, -apple-system, Segoe UI, Roboto, sans-serif
    fontSize: 14px
    lineHeight: 1.5
  code:
    fontFamily: ui-monospace, Menlo, Consolas, monospace
    fontSize: 14px
  metadata:
    fontFamily: ui-monospace, Menlo, Consolas, monospace
    fontSize: 13px
rounded:
  sm: 6px
  md: 8px
  full: 999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
components:
  button-primary:
    backgroundColor: "{colors.blue-600}"
    textColor: "{colors.paper}"
    rounded: "{rounded.sm}"
    padding: 8px
  chip:
    backgroundColor: "{colors.chip}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    padding: 4px
  tile:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: 12px
---

# Content design tools

This file follows the [DESIGN.md format](https://github.com/google-labs-code/design.md). It describes the viewer in this repo.

## Overview

A reference page for a content designer: quiet, flat and made to be read. The nearest thing is a well-set help article, with a serif for headings, the system sans for text, mono for counts and dates, and one accent that marks where to act. It has to work as a single offline file, so it loads nothing from the web.

## Colors

A neutral palette: one blue, one red, and greys mixed from Ink and Paper, so no other hues are added.

- **Paper (#F7F7F8)** is the page, and **Ink (#16181D)** is the text. Dark mode swaps them.
- **Blue 600 (#2B52AE)** is for links and the main button. Blue 500 is for borders and focus rings, because it is too light for small text. Headings and page intros stay in the text color, so blue marks links, the active tab, suggested strings and edges. Dark mode uses Blue 300 and 200.
- **Red (#B3261E, or #FFB4AB in dark mode)** marks a problem, and only a problem. Words that break a term or pattern are underlined in it.
- **Muted, line and chip greys** are for secondary text, dividers and chips. Form controls use a darker edge, so they meet 3:1.

## Typography

No typefaces are bundled. Headings use the system serif, body text uses the system interface sans, and counts, dates and short labels use the system mono, so nothing is downloaded. Body text is 16px at a 1.6 line height, and prose stays under 70 characters wide.

## Layout

One column, 1,120px at most, with 16px side gutters at phone width. Tables scroll inside their own box, so the page never scrolls sideways. Spacing steps are 4, 8, 16, 24 and 48px.

## Elevation & Depth

Flat. Depth comes from 1px lines and a tint, not from shadows or gradients. Motion is limited to hover and focus states.

## Shapes

Controls have 6px corners. Cards, tiles and table boxes have 8px corners. Chips and badges are fully round.

<!-- generated from content-skill/design-md-section.md by `content skill`: start -->
## Voice & Content Strategy

Built from Fernway's published text by `content skill`. It covers terms and shared strings. Tone of voice and brand expression belong to the brand guidelines.

- **Terminology:** Use the glossary's term for every product, feature, plan, role and setting. 45 terms are settled in `content-skill/references/glossary.csv`. Pick one word per concept and keep it.
- **Retired names:** Write the current name.
  - Use "Collections", not "Folders"
  - Use "Free plan", not "Basic plan"
  - Use "Routines", not "Automations"
- **Words to avoid:** Write what the glossary says to use instead.
  - Use "allowlist", not "whitelist"
  - Use "Assistant", not "AI helper"
  - Use "blocklist", not "blacklist"
  - Use "complete" or "full", not "comprehensive"
  - Use "Connectors", not "Integrations"
  - Use "conversation", not "thread"
  - Use "Developer Console", not "API Dashboard" or "Dev Portal"
  - Use "main", not "master"
  - Use "quick check", not "sanity check"
  - Use "reliable", not "robust"
  - Use "stop" or "end", not "kill"
  - Use "stopped" or "ended", not "killed"
  - Use "turn off", not "disable"
  - Use "turn on", not "enable"
  - Use "turned off", not "disabled"
  - Use "turned on", not "enabled"
  - Use "turning off", not "disabling"
  - Use "use", not "leverage"
  - Use "using", not "leveraging"
  - Use "workspace admin", not "administrator", "org admin" or "workspace administrator"
  - Reword without "Enterprise-grade", "seamlessly" or "simply"
- **Shared strings:** 7 messages have one string to reuse, in `content-skill/references/patterns.csv`. Use it word for word and fill only its slots.
  - `assistant-definition`: One line says what Fernway Assistant does.
  - `api-key-setup`: Before the first request, create an API key in the Developer Console.
  - `ask-workspace-admin`: When a feature is turned off, say who can turn it on and what to ask for.
  - `plans-that-include`: Feature pages say which plans include the feature.
  - `subscription-ends`: When a paid subscription ends, the workspace moves to the Free plan.
  - `no-training`: Pages about data say Fernway doesn't train AI models on it.
  - `file-too-large`: An upload over the size limit says the limit and what to do.
<!-- generated from content-skill/design-md-section.md by `content skill`: end -->

## Components

- **Buttons** are blue with Paper text, and a secondary button is an outline.
- **Chips** name a surface or a kind of problem, and carry no action.
- **Tiles** count a kind of problem, and clicking one filters the table.
- **Stats, cards and bars** show the eval results. Every bar has its count in words beside it.
- **Footer links** open About, Evals and Source data, which have no tab. The open one is bold.
- **Underlined words** show a term or pattern problem, and say why on hover or focus.

## Do's and Don'ts

- Do keep text and background at WCAG AA contrast (4.5:1 for body text, 3:1 for control edges).
- Do show the reason beside every instruction to change a word.
- Don't use shadows, gradients, logos, brand fonts or screenshots.
- Don't use the red for anything but a problem.
- Don't load anything from the web, so the page works offline.
