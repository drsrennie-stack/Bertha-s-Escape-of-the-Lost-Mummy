# Accessibility Compliance Notes

**Project:** Escape of the Lost Mummy (Neuroscience & Endocrine anatomy escape-room game)
**File covered:** escapeofthelostmummy_8.html
**Date:** August 4, 2026

---

## 1. WCAG version and target level

Target: WCAG 2.2 Level AA (floor), reaching AAA where achievable.

| Criterion | Level achieved | Notes |
|-----------|----------------|-------|
| 1.1.1 Non-text content | AA | Decorative SVG scenery, figures, and effect layers marked `aria-hidden="true"`; the Diagram Lab image carries a descriptive, per-diagram `alt`. |
| 1.3.1 Info and relationships | AA | Semantic `main` landmark, heading order, `role="progressbar"` HP bars with labelled values, `role="button"` on interactive tiles. |
| 1.4.3 Contrast (minimum) | AA (most text AAA) | Full audit in section 3. |
| 1.4.6 Contrast (enhanced) | AAA (partial) | Body copy, headings, and question text exceed 7:1; small gold labels meet AA but not AAA. |
| 1.4.11 Non-text contrast | AA | Borders, focus rings, and control edges exceed 3:1. |
| 2.1.1 Keyboard | AA | All flows operable by keyboard, including a click/keyboard fallback for the drag-and-drop match and Diagram Lab activities. |
| 2.4.1 Bypass blocks | AA | Skip link to `#main`. |
| 2.4.7 Focus visible | AA | Visible gold focus outline on every interactive element. |
| 2.5.7 Dragging movements | AA (2.2) | Every drag interaction has a single-pointer/keyboard alternative (tap a name, then tap its match). |
| 2.3.3 Animation from interactions | AAA | `prefers-reduced-motion: reduce` collapses animation and transition durations. |
| 4.1.2 Name, role, value | AA | ARIA roles/states on cards, chips, slots, toggles; `aria-pressed` reflects selection. |
| 4.1.3 Status messages | AA | `aria-live="polite"` on the feedback line and the gold pouch; HP bars update `aria-valuenow`/`aria-valuetext`. |

---

## 2. Files covered

- escapeofthelostmummy_8.html — single self-contained file (HTML, CSS, JS, embedded SVG and base64 images, Web Audio sound engine). No external assets except Google Fonts.

---

## 3. Color contrast audit

Ratios computed against representative solid panel/card/tile backgrounds (the live backgrounds are layered gradients that are equal or lighter, so real ratios are at least these values).

| Foreground | Background | Ratio | AA (4.5) | AAA (7) |
|------------|-----------|-------|----------|---------|
| Body text `#ece0c2` | panel `#34251a` | 11.23 | Pass | Pass |
| Dim body text `#c9b78f` | panel `#34251a` | 7.47 | Pass | Pass |
| Dim body text `#c9b78f` | card `#3d2c1c` | 6.76 | Pass | Fail (AA only) |
| Gold labels/eyebrows `#c9a227` | panel `#34251a` | 6.09 | Pass | Fail (AA only) |
| Bright-gold headings `#f5d572` | panel `#34251a` | 10.27 | Pass | Pass |
| Question text `#ece0c2` | answer tile `#41301d` | 9.61 | Pass | Pass |
| Correct feedback `#7fb98a` | panel `#34251a` | 6.46 | Pass | Fail (AA only) |
| Wrong feedback `#e0805f` | panel `#34251a` | 5.21 | Pass | Fail (AA only) |
| Button label `#201509` | gold button `#f0c04a` | 10.53 | Pass | Pass |
| Skip-link text `#201509` | gold `#f5d572` | 12.49 | Pass | Pass |

Non-text UI (control borders, dashed match slots, HP-bar tracks) exceeds the 3:1 non-text-contrast minimum.

Change note: the "wrong answer" feedback red was lightened from `#d1694a` (4.09, below AA) to `#e0805f` (5.21) so all body text clears AA.

---

## 4. Keyboard navigation flow verified

- Tab reaches the skip link first; activating it moves focus into the game.
- Intro, character select, topic select, map, final, and defeat screens: all buttons reachable and operable with Tab / Enter / Space.
- Character cards: focusable (`tabindex="0"`, `role="button"`), selectable with Enter/Space, `aria-pressed` reflects the choice. Verified programmatically in a headless Chromium run (selection enabled the confirm button via keyboard alone).
- Quiz answers are native `<button>` tablets: fully keyboard-operable, correct/incorrect state announced through the live feedback region.
- Match chambers and the Diagram Lab: drag-and-drop has a full keyboard/single-tap alternative. Tab to a name, press Enter to pick it up, Tab to its target, press Enter to drop. Instructions state this on-screen.
- Visible gold focus ring on all interactive elements; `:focus-visible` used so it does not appear on mouse use.

---

## 5. Screen reader testing

Structural/ARIA verification was performed in this session (headless Chromium + code review): landmark (`main`), heading hierarchy, live regions (`role="status"` + `aria-live="polite"` on feedback and pouch), progressbar semantics with live values, and `aria-pressed`/`aria-label` on interactive tiles were all confirmed present and updating.

A full manual pass with a production screen reader (NVDA on Windows or VoiceOver on macOS/iOS) has **not** yet been performed and is recommended before wide release — see limitations.

---

## 6. Known limitations and remediation plan

1. **No manual screen-reader pass yet.** ARIA is in place and validated structurally, but real NVDA/VoiceOver behavior (especially reading order during the animated combat sequences) should be confirmed by a human. Remediation: one manual NVDA + one VoiceOver pass; adjust `aria-live` politeness or add `aria-atomic` if announcements overlap.
2. **Timed trap event.** A random "unexpected trap" can deduct HP a few seconds after entering a chamber, independent of answering. This is a game mechanic, not a time limit on responding, and does not gate progress; flagged here for transparency against 2.2.1 (Timing Adjustable). If needed for a stricter interpretation, expose a setting to disable random traps.
3. **Diagram Lab labels are inferred.** The lettered answers are Claude's best inference from standard anatomy, not an official key. The on-screen disclaimer states this; verify against course materials before grading use.
4. **Small gold labels are AA, not AAA.** Eyebrow/label text at ~6:1 meets AA but not the 7:1 AAA target. Acceptable for non-essential labels; can be brightened if AAA is required throughout.
5. **Sound is decorative** and fully optional via the labelled Music toggle; no information is conveyed by audio alone.

---

## 7. Reviewer

Automated accessibility checks (contrast math, keyboard flow, ARIA presence, no-console-error run) completed in a Cowork session, August 4, 2026.
Human sign-off: Dr. Sharilyn Rennie (pending manual screen-reader pass per item 1 above).
