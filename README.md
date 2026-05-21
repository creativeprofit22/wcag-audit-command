# /wcag-audit — WCAG 2.2 AA Accessibility Audit Command for AI Coding Agents

Accessibility audits are expensive. Properly expensive. We're talking £5,000+ for a consultant to come in, poke around your app for a few days, and hand you back a PDF full of findings you then have to figure out how to action yourself.

This is a slash command for AI coding agents that does the heavy lifting for you.

You run it, it scans your UI source files against all 56 WCAG 2.2 Level AA criteria and gives you back actual violations. File names, line numbers, the exact criterion being broken, the severity, and a concrete code-level fix. Not "improve your contrast ratios." The actual hex values and selectors to change.

Every violation automatically becomes a task in your agent's task pane. Critical stuff first, then High, then Medium. Nothing gets lost in a document somewhere.

Then it generates a real Playwright test file you can drop straight into CI. So the violations you fix don't quietly come back three sprints later.

---

## What it checks

All 56 WCAG 2.2 Level A + AA success criteria, including the 6 brand new ones added in WCAG 2.2 that most tools haven't caught up with yet:

| Criterion | What it checks |
|-----------|----------------|
| 2.4.11 Focus Not Obscured | Focused elements aren't hidden behind sticky headers or modals |
| 2.5.7 Dragging Movements | Drag-and-drop has a single-pointer alternative |
| 2.5.8 Target Size (Minimum) | Interactive targets are at least 24×24 CSS pixels |
| 3.2.6 Consistent Help | Help mechanisms appear in the same order across pages |
| 3.3.7 Redundant Entry | Multi-step forms auto-populate info already entered |
| 3.3.8 Accessible Authentication | Login flows don't require cognitive tests or CAPTCHAs |

Plus all the standards: contrast ratios, keyboard access, focus visibility, ARIA roles, semantic HTML, skip links, page titles, reflow at 320px, text spacing, hover content behaviour.

---

## What you get back

**Phase 1 — Static analysis**

A full breakdown of every violation found in your source files:

- File and line number
- The specific WCAG criterion being broken
- Severity (Critical / High / Medium / Low)
- A concrete, code-level fix
- Which users are affected (screen reader users, keyboard-only users, low vision users, motor-impaired users)

Every Critical, High, and Medium violation becomes a task in your agent's task pane automatically.

**Phase 2 — Playwright test file**

A real, runnable `tests/wcag-audit.spec.ts` file covering:

- Keyboard navigation and trap detection
- Focus visibility and focus obscurement
- Minimum target sizes
- Colour contrast
- Drag interaction alternatives
- Hover and focus content behaviour
- ARIA and live regions
- Page structure (landmarks, titles, skip links)
- Reflow at 320px
- Text spacing

These tests run in CI. You audit once, the tests keep watch going forward.

---

## How to use it

Paste the contents of `wcag-audit-command.md` into your AI coding agent's chat and run it.

Works with Claude Code, GG Coder, Cursor, Windsurf, or any agent that accepts long prompts or slash commands.

To scope it to a specific part of your app:

```
/wcag-audit settings page
/wcag-audit ui/components/
/wcag-audit auth flow
```

Without an argument it infers scope from your recent git diff, active plan, or default UI directories.

---

## Why WCAG 2.2

[WCAG 2.2](https://www.w3.org/TR/WCAG22/) is the current W3C Recommendation (October 2023), also published as ISO/IEC 40500:2025. The DOJ ADA Title II deadline required WCAG 2.1 AA compliance by April 2026. WCAG 2.2 AA is the recommended target going forward — it's backward-compatible and already referenced by the EU Accessibility Act.

---

## Before you copy anything — please read this

Don't blindly paste commands you find on the internet into your coding agent. That goes for this one too.

Have a proper read of the command first. Then get your agent to recreate it from the description and criteria rather than running it verbatim. You'll understand it better, you can adapt it to your stack, and you won't be importing assumptions that might not fit your project.

Treat it as a blueprint. Accessibility is too important to treat as a black box.

---

## Licence

**The plain English version:**

Use it privately all you like — personal projects, learning, experimenting. No credit needed, no strings attached.

The moment you ship something to a client, publish it open source, or share it publicly in any form, credit the original and link back to this repo. That's all.

**The formal version:**

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You're free to use, adapt, and share this commercially. You must credit the original author and include a link back to:
https://github.com/creativeprofit22/wcag-audit-command

© 2026 creativeprofit22
