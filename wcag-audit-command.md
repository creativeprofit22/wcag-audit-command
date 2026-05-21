# WCAG Audit

Perform a comprehensive WCAG 2.2 Level AA accessibility audit. Phase 1: static code analysis — every violation becomes one task. Phase 2: generate a Playwright test file for runtime verification (real code artifact, not a report).

## Standard

WCAG 2.2 (W3C Recommendation, October 2023 — ISO/IEC 40500:2025). 87 success criteria total, 56 at Levels A+AA. Adds 9 new criteria over 2.1, removes SC 4.1.1 Parsing. The DOJ ADA Title II deadline requires WCAG 2.1 AA by April 2026, but **2.2 AA is the recommended target** — backward-compatible, and the EAA (EU) already references it.

## Step 0: Determine scope

If `$ARGUMENTS` is provided, use it as the scope (e.g. "settings page", "auth flow", "ui/components/").

If `$ARGUMENTS` is empty, infer scope from context — in this order:
- **Git diff** — `git diff --name-only HEAD~1 HEAD` and `git status --short` to find recently changed UI files
- **Active plan** — most recently modified file in `.gg/plans/`
- **Session context** — what was just discussed or implemented
- **Default** — `ui/`, `src/presentation/`, `src/components/`, `app/`, or whichever UI dirs exist

If multiple UI surfaces exist and none are obviously in scope, ask the user. Do not blanket-audit a whole monorepo without confirmation.

---

## Phase 1: Static analysis

Read the source files in scope and flag every WCAG violation visible in code without running the app. For every issue, capture: **file, line/selector, criterion violated, severity, recommended fix**.

### 1. Perceivable (WCAG Principle 1)

- **1.1.1 Non-text Content** — All `<img>`, `<svg>`, icons, canvas elements have meaningful `alt` (or `alt=""` / `aria-hidden="true"` if decorative).
- **1.3.1 Info and Relationships** — Semantic HTML used correctly (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`). Form inputs have associated `<label>`. Tables use `<th>` and scope. Heading hierarchy is logical (no skipped levels).
- **1.3.2 Meaningful Sequence** — DOM order matches visual order. CSS doesn't create reading order that contradicts source.
- **1.3.3 Sensory Characteristics** — Instructions don't rely solely on shape, color, size, or position.
- **1.3.4 Orientation** — Content doesn't restrict to a single orientation.
- **1.3.5 Identify Input Purpose** — Inputs use appropriate `autocomplete` attributes.
- **1.4.1 Use of Color** — Color is not the sole means of conveying information.
- **1.4.3 Contrast (Minimum)** — Text has at least 4.5:1 contrast (3:1 for large text 18pt+ / 14pt bold+). Check all fg/bg combinations in CSS.
- **1.4.4 Resize Text** — Text resizes up to 200% without content loss. No `max-height` + `overflow: hidden` on text containers.
- **1.4.5 Images of Text** — Text isn't rendered as images (except logos).
- **1.4.10 Reflow** — Content reflows at 320px width / 256px height without horizontal scrolling.
- **1.4.11 Non-text Contrast** — UI components and graphical objects have at least 3:1 contrast against adjacent colors.
- **1.4.12 Text Spacing** — No content loss with line-height 1.5x, paragraph spacing 2x, letter spacing 0.12em, word spacing 0.16em.
- **1.4.13 Content on Hover or Focus** — Tooltips/popovers are dismissible (Esc), hoverable, persistent.

### 2. Operable (WCAG Principle 2)

- **2.1.1 Keyboard** — All functionality keyboard-accessible. No traps. Custom widgets have proper key handlers.
- **2.1.2 No Keyboard Trap** — Focus can always be moved away using standard keys.
- **2.4.1 Bypass Blocks** — Skip nav links or landmark regions exist.
- **2.4.2 Page Titled** — Pages have descriptive `<title>`.
- **2.4.3 Focus Order** — Tab order is logical and matches visual layout. No positive `tabindex`.
- **2.4.4 Link Purpose** — Links have descriptive text (no bare "click here" / "read more" without context).
- **2.4.6 Headings and Labels** — Headings/labels describe their topic.
- **2.4.7 Focus Visible** — All interactive elements have a visible focus indicator. Check `:focus`/`:focus-visible` styles aren't removed via `outline: none` without replacement.
- **2.4.11 Focus Not Obscured (Minimum)** _(NEW in 2.2, AA)_ — Focused element isn't entirely hidden by sticky headers, footers, modals, or overlapping content. Check `position: fixed/sticky` elements.
- **2.5.1 Pointer Gestures** — Multipoint/path gestures have single-pointer alternatives.
- **2.5.2 Pointer Cancellation** — Down-events don't trigger actions (use `click`/`mouseup`, not `mousedown`/`pointerdown`).
- **2.5.3 Label in Name** — Visible labels match accessible names. `aria-label` includes the visible text.
- **2.5.4 Motion Actuation** — Motion-triggered actions have UI alternatives and can be disabled.
- **2.5.7 Dragging Movements** _(NEW in 2.2, AA)_ — Drag-and-drop has a single-pointer alternative (move up/down buttons, click-to-place).
- **2.5.8 Target Size (Minimum)** _(NEW in 2.2, AA)_ — Interactive targets are at least 24x24 CSS pixels OR have sufficient spacing. Exceptions: inline links in text, user-agent defaults, legally required layouts.

### 3. Understandable (WCAG Principle 3)

- **3.1.1 Language of Page** — `<html>` has a `lang` attribute.
- **3.1.2 Language of Parts** — Different-language content has `lang` on the containing element.
- **3.2.1 On Focus** — Focus alone doesn't trigger context change.
- **3.2.2 On Input** — Input changes don't auto-change context without warning.
- **3.2.6 Consistent Help** _(NEW in 2.2, A)_ — If help mechanisms (contact, chat, FAQ) exist across pages, they appear in the same relative order.
- **3.3.1 Error Identification** — Form errors are identified in text (not just color).
- **3.3.2 Labels or Instructions** — Form inputs have labels or instructions.
- **3.3.3 Error Suggestion** — Errors include suggestions for correction.
- **3.3.4 Error Prevention (Legal, Financial, Data)** — Submissions are reversible, verified, or confirmed.
- **3.3.7 Redundant Entry** _(NEW in 2.2, A)_ — Information already entered in the session is auto-populated or available for selection. Check multi-step forms.
- **3.3.8 Accessible Authentication (Minimum)** _(NEW in 2.2, AA)_ — Auth doesn't require cognitive function tests (memorisation, transcription, puzzles) unless an alternative or object-recognition/personal-content exception exists. Check login flows, CAPTCHAs, password requirements.

### 4. Robust (WCAG Principle 4)

- **4.1.2 Name, Role, Value** — Custom widgets have proper ARIA roles, states, properties. Interactive elements have accessible names. Dynamic content uses `aria-live`.
- **4.1.3 Status Messages** — Status messages use `role="status"`, `role="alert"`, or `aria-live` so screen readers announce without focus.

_Note: SC 4.1.1 Parsing is removed in WCAG 2.2 — do not flag parsing/validation under this criterion._

### 5. Enhanced (Level AAA — flag as recommendations, not failures)

- **2.4.12 Focus Not Obscured (Enhanced)** — Focused element is entirely visible.
- **2.4.13 Focus Appearance** — Focus indicator at least 2px thick perimeter, at least 3:1 contrast between focused/unfocused.
- **3.3.9 Accessible Authentication (Enhanced)** — Same as 3.3.8 but no exceptions.

---

## Step F1: Classify findings

For each violation found, record:
- **WHERE**: `file:line` (or `file` + CSS selector if line-imprecise)
- **CRITERION**: SC number + name (e.g. `2.4.7 Focus Visible`)
- **WHAT**: what the violation is, in plain english
- **WHO**: who is affected (e.g. screen reader users, low-vision users, keyboard-only users, motor-impaired users)
- **FIX**: a concrete code-level fix — actual selectors, attributes, ARIA roles, contrast values to use (not "make it accessible")

Severity:
- **Critical** — Level A failure that blocks a task entirely (e.g. interactive element with no keyboard access, form input with no label, page with no `<title>`). Affected users literally cannot complete the flow.
- **High** — Level AA failure (e.g. contrast below 4.5:1, missing focus indicator, drag with no alternative, target less than 24x24px). Users can complete the task but with significant difficulty or workarounds.
- **Medium** — Partial AA failure or AA edge case (e.g. text spacing causes minor clipping, autocomplete missing on a non-critical input).
- **Low** — AAA recommendation, or stylistic accessibility polish (e.g. focus indicator could be thicker, skip link could be more prominent).

Do NOT flag:
- Speculative or theoretical issues that can't actually be triggered
- Style preferences unrelated to a specific SC
- SC 4.1.1 Parsing (removed in 2.2)

## Step F2: Create tasks

For every Critical / High / Medium violation, add one task to the task pane using the `tasks` tool (action: `add`). One task per violation.

**Low (AAA recommendations)**: do NOT auto-create tasks. List them inline in the report under `Recommendations` and ask the user which to convert.

Each task must be self-contained — a fix agent in a separate chat must execute it with no extra context. Include:
- Severity label (Critical / High / Medium)
- SC criterion (number + name)
- Exact `file:line` or `file` + selector
- Plain-english description of the violation
- A concrete code-level fix — actual attribute / role / class / contrast value to apply (not "improve accessibility")
- Affected user group (screen reader / low vision / keyboard-only / motor)
- Any related files to read first (design tokens, theme files, shared components)

Order: Critical then High then Medium.

If a violation is too ambiguous to fix concretely, mark it Skipped with a reason.

---

## Phase 2: Generate Playwright test file

After Phase 1 tasks are created, generate `tests/wcag-audit.spec.ts` for ongoing runtime verification. This file is a **real artifact** — not a report — and should run with the project's existing Playwright setup.

**Before writing**: read the project's existing Playwright config and any test files in `tests/` or `e2e/`. Match their import style, base URL, fixtures, and conventions. If the project is Electron, use `_electron.launch()` instead of `browser.newPage()`. If no Playwright setup exists, skip Phase 2 and note it in the report — don't auto-install.

### Required test categories

Group with `test.describe()` blocks per WCAG principle. Mark the 6 new WCAG 2.2 AA criteria with `// WCAG 2.2 NEW` comments.

#### A. Keyboard navigation (SC 2.1.1, 2.1.2, 2.4.3)

```typescript
test('all interactive elements are keyboard accessible', async ({ page }) => {
  const interactive = 'a[href], button, input, select, textarea, [tabindex="0"], [role="button"]';
  const elements = await page.$$(interactive);
  for (const el of elements) {
    await el.focus();
    const focused = await page.evaluate(() => document.activeElement?.tagName);
    // assert focus was received
  }
});

test('no keyboard traps', async ({ page }) => {
  const focusable = await page.$$('[tabindex], a[href], button, input, select, textarea');
  for (const el of focusable) {
    await el.focus();
    await page.keyboard.press('Tab');
    const escaped = await page.evaluate((orig) => document.activeElement !== orig, el);
    expect(escaped).toBe(true);
  }
});
```

#### B. Focus visibility (SC 2.4.7, 2.4.11 NEW)

```typescript
test('focus indicators are visible', async ({ page }) => {
  const interactive = await page.$$('a[href], button, input, select, textarea, [tabindex="0"]');
  for (const el of interactive) {
    await el.focus();
    const styles = await el.evaluate((e) => {
      const cs = getComputedStyle(e);
      return { outline: cs.outline, outlineWidth: cs.outlineWidth, boxShadow: cs.boxShadow };
    });
    const hasIndicator =
      (styles.outline !== 'none' && styles.outlineWidth !== '0px') ||
      styles.boxShadow !== 'none';
    expect(hasIndicator).toBe(true);
  }
});

// WCAG 2.2 NEW
test('focused elements not obscured by fixed/sticky elements (SC 2.4.11)', async ({ page }) => {
  const allFixed = await page.$$eval('*', (els) =>
    els
      .filter((e) => {
        const pos = getComputedStyle(e).position;
        return pos === 'fixed' || pos === 'sticky';
      })
      .map((e) => e.getBoundingClientRect().toJSON())
  );
  const focusable = await page.$$('a[href], button, input, select, textarea, [tabindex="0"]');
  for (const el of focusable) {
    await el.focus();
    const elBox = await el.boundingBox();
    if (!elBox) continue;
    for (const fixedBox of allFixed) {
      const overlaps =
        fixedBox.x < elBox.x + elBox.width &&
        fixedBox.x + fixedBox.width > elBox.x &&
        fixedBox.y < elBox.y + elBox.height &&
        fixedBox.y + fixedBox.height > elBox.y;
      if (overlaps) {
        const partiallyVisible =
          elBox.x < fixedBox.x ||
          elBox.x + elBox.width > fixedBox.x + fixedBox.width ||
          elBox.y < fixedBox.y ||
          elBox.y + elBox.height > fixedBox.y + fixedBox.height;
        expect(partiallyVisible).toBe(true);
      }
    }
  }
});
```

#### C. Target size (SC 2.5.8 NEW)

```typescript
// WCAG 2.2 NEW
test('interactive targets meet minimum 24x24px (SC 2.5.8)', async ({ page }) => {
  const targets = await page.$$('a[href], button, input, select, textarea, [role="button"], [tabindex="0"]');
  const undersized: string[] = [];
  for (const target of targets) {
    const box = await target.boundingBox();
    if (!box) continue;
    const isInline = await target.evaluate((e) => {
      return getComputedStyle(e).display === 'inline' && e.tagName === 'A';
    });
    if (isInline) continue;
    if (box.width < 24 || box.height < 24) {
      const id = await target.evaluate((e) => e.id || e.textContent?.trim().slice(0, 30) || e.tagName);
      undersized.push(`${id}: ${box.width}x${box.height}`);
    }
  }
  expect(undersized, `Undersized targets: ${undersized.join(', ')}`).toHaveLength(0);
});
```

#### D. Color contrast (SC 1.4.3, 1.4.11)

```typescript
test('text meets minimum contrast ratios (SC 1.4.3)', async ({ page }) => {
  const failures = await page.$$eval(
    'p, span, a, button, label, h1, h2, h3, h4, h5, h6, li, td, th',
    (els) => {
      function parseColor(c: string): [number, number, number] | null {
        const m = c.match(/rgba?\((\d+),\s*(\d+),\s*(\d+)/);
        return m ? [+m[1], +m[2], +m[3]] : null;
      }
      function luminance(r: number, g: number, b: number) {
        const [rs, gs, bs] = [r, g, b].map((c) => {
          c = c / 255;
          return c <= 0.03928 ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4);
        });
        return 0.2126 * rs + 0.7152 * gs + 0.0722 * bs;
      }
      function ratio(fg: [number, number, number], bg: [number, number, number]) {
        const l1 = luminance(...fg);
        const l2 = luminance(...bg);
        return (Math.max(l1, l2) + 0.05) / (Math.min(l1, l2) + 0.05);
      }
      const issues: string[] = [];
      for (const el of els) {
        const cs = getComputedStyle(el);
        if (cs.display === 'none' || cs.visibility === 'hidden') continue;
        if (!el.textContent?.trim()) continue;
        const fg = parseColor(cs.color);
        const bg = parseColor(cs.backgroundColor);
        if (!fg || !bg) continue;
        if (cs.backgroundColor === 'rgba(0, 0, 0, 0)') continue;
        const r = ratio(fg, bg);
        const fontSize = parseFloat(cs.fontSize);
        const isBold = parseInt(cs.fontWeight) >= 700;
        const isLarge = fontSize >= 24 || (fontSize >= 18.66 && isBold);
        const min = isLarge ? 3.0 : 4.5;
        if (r < min) {
          issues.push(`"${el.textContent.trim().slice(0, 30)}" — ${r.toFixed(2)}:1 (need ${min}:1)`);
        }
      }
      return issues;
    }
  );
  expect(failures, `Contrast failures:\n${failures.join('\n')}`).toHaveLength(0);
});
```

#### E. Dragging movements (SC 2.5.7 NEW)

```typescript
// WCAG 2.2 NEW
test('drag interactions have single-pointer alternatives (SC 2.5.7)', async ({ page }) => {
  const draggables = await page.$$('[draggable="true"], [data-draggable]');
  for (const el of draggables) {
    const hasAlternative = await el.evaluate((e) => {
      const parent = e.parentElement;
      return parent ? parent.querySelectorAll('button').length > 0 : false;
    });
    expect(hasAlternative).toBe(true);
  }
});
```

#### F. Hover/focus content (SC 1.4.13)

```typescript
test('hover content is dismissible, hoverable, persistent (SC 1.4.13)', async ({ page }) => {
  const triggers = await page.$$('[title], [data-tooltip], [aria-describedby]');
  for (const trigger of triggers) {
    await trigger.hover();
    await page.keyboard.press('Escape');
  }
});
```

#### G. ARIA and live regions (SC 4.1.2, 4.1.3)

```typescript
test('status messages use aria-live regions (SC 4.1.3)', async ({ page }) => {
  const liveRegions = await page.$$('[aria-live], [role="status"], [role="alert"]');
  expect(liveRegions.length).toBeGreaterThan(0);
});
```

#### H. Page structure (SC 3.1.1, 2.4.2, 2.4.1)

```typescript
test('page has lang attribute (SC 3.1.1)', async ({ page }) => {
  const lang = await page.$eval('html', (el) => el.getAttribute('lang'));
  expect(lang).toBeTruthy();
});

test('page has descriptive title (SC 2.4.2)', async ({ page }) => {
  const title = await page.title();
  expect(title.length).toBeGreaterThan(2);
});

test('page has landmarks or skip links (SC 2.4.1)', async ({ page }) => {
  const hasLandmarks = await page.$$eval('main, [role="main"], nav, [role="navigation"]', (els) => els.length > 0);
  const hasSkipLink = await page.$$eval('a[href^="#"]', (els) =>
    els.some((e) => e.textContent?.toLowerCase().includes('skip'))
  );
  expect(hasLandmarks || hasSkipLink).toBe(true);
});
```

#### I. Reflow (SC 1.4.10)

```typescript
test('content reflows at 320px without horizontal scroll (SC 1.4.10)', async ({ page }) => {
  await page.setViewportSize({ width: 320, height: 480 });
  const hasHorizontalScroll = await page.evaluate(
    () => document.documentElement.scrollWidth > document.documentElement.clientWidth
  );
  expect(hasHorizontalScroll).toBe(false);
});
```

#### J. Text spacing (SC 1.4.12)

```typescript
test('no content loss with adjusted text spacing (SC 1.4.12)', async ({ page }) => {
  const before = await page.evaluate(() => document.body.innerText);
  await page.addStyleTag({
    content: `* {
      line-height: 1.5em !important;
      letter-spacing: 0.12em !important;
      word-spacing: 0.16em !important;
    }
    p { margin-bottom: 2em !important; }`,
  });
  const after = await page.evaluate(() => document.body.innerText);
  expect(after.length).toBeGreaterThanOrEqual(before.length * 0.9);
});
```

---

## Step P1: Final report

Reply inline with:

```
Audited: <scope>
Files scanned: <N>
Violations found: <N> (<N> Critical, <N> High, <N> Medium, <N> Low)
Tasks created: <N> (Critical/High/Medium auto-tasked)
Recommendations: <N> (Low / AAA — listed below)
Playwright test file: tests/wcag-audit.spec.ts (<N> tests across <N> categories)  [or "skipped — no Playwright setup detected"]
Skipped: <N>
```

Then one line per task:

```
[Critical] [SC 1.1.1]  file:line — one sentence description
[High]     [SC 2.4.7]  file:line — one sentence description
[Medium]   [SC 1.4.12] file:line — one sentence description
```

Then any AAA recommendations / Low items awaiting decision:

```
Recommendations:
  [SC 2.4.13] file:line — focus indicator could be thicker
  [SC 3.3.9]  file:line — auth alternative recommended
```

Then any skipped:

```
Skipped: file:line — reason a concrete fix couldn't be written
```

After the report, ask:

> Convert any of the Recommendations into tasks? List the SC numbers or say none.

Run with: `npx playwright test tests/wcag-audit.spec.ts`

---

## Rules

- Only flag real, verifiable violations — no speculative concerns.
- Generate the Playwright test file even if static analysis found zero issues — the tests are ongoing regression protection.
- Compute contrast ratios from actual CSS values where possible. Don't guess.
- WCAG criteria are technology-agnostic — apply to Electron / desktop UIs too. Adapt the Playwright setup accordingly.
- Mark the 6 new WCAG 2.2 AA criteria clearly in tasks and test file (`// WCAG 2.2 NEW`).
- Match the project's existing Playwright config and test conventions before generating the file.


---

## Licence

Use it privately all you like. The moment you ship to a client, publish open source, or share it publicly, credit the original and link back to the repo.

© 2026 creativeprofit22 — CC BY 4.0
https://github.com/creativeprofit22/wcag-audit-command
