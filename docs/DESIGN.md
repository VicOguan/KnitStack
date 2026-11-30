# KnitStack design system

KnitStack stays free for everyone. "Premium" means it looks and feels as polished as a paid academy.
The look is the neon-on-black explainer style, used with restraint. Tokens live at the top of `src/styles.css`.

## Type

| Role | Font | Notes |
| --- | --- | --- |
| Headings, buttons, numbers | Space Grotesk 500 to 700 | `--f-head`; tight letter spacing on large sizes |
| Body text, navigation | Inter 400 to 700 | `--f-body` |
| Code, file names, counters | JetBrains Mono 400 and 600 | `--f-mono` |
| Small labels inside diagrams and cards | Architects Daughter | `--f-hand` via `.hand`; never for headings or paragraphs |

## Colour roles

| Token | Use it for | Don't use it for |
| --- | --- | --- |
| `--accent` (cyan) | Main buttons, links, the current nav item, focus inside the app | Decoration |
| `--yellow` | XP, progress, the keyboard focus ring | Buttons |
| `--blue`, `--purple`, `--green`, `--red`, `--orange` | Diagram parts, level accents, pass and fail states | Page chrome or buttons |
| `--muted` | Secondary text (meets WCAG AA on `--bg`) | Anything a learner must read to continue |

## Glow

`.neon` boxes are flat outlines by default. Add `.glow` (or use an active state such as `aria-pressed="true"`) only for the one element that matters most on a screen.

## Spacing

Use the scale `--s-1` to `--s-6`: 4, 8, 16, 24, 40 and 64 px.

## Buttons

- `.btn-main`: one per view, the next step. Cyan with dark text.
- `.btn-ghost`: everything else.
- `.btn-cyan`: outlined secondary action.
- Minimum height 44 px (38 px for `.btn-sm`) so they are easy to tap.
