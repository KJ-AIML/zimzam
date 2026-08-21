# Zimzam Design System

This document captures the visual language already implemented in Zimzam. It is descriptive, not aspirational: use it to extend the product without drifting away from its current character.

## 1. Design thesis

Zimzam is a dark, native-feeling interface for technical work. Its character comes from restraint:

- near-black surfaces with very small tonal steps;
- Geist typography, compact controls, and dense but calm layouts;
- hairline boundaries and low-alpha interaction washes instead of heavy cards;
- color reserved for identity, status, and actions that need attention;
- diagrams and code-oriented details rendered with monospaced type;
- motion that is short, quiet, and functional.

The product UI and the marketing site share typography, darkness, precision, and violet identity, but they use color at different intensities:

- **Product UI:** overwhelmingly neutral. Indigo and semantic colors are sparse signals.
- **Marketing:** black-purple atmosphere with violet as a visible brand accent.

Do not copy marketing glow, gradients, or purple density into normal product surfaces.

## 2. Principles

### Dark by construction

The interface is always dark. Depth is created through adjacent neutral surfaces, not large shadows or high-contrast borders.

### Numbers drive layout; colors are paint

Layout values remain independent from theme colors. Spacing, radius, and sizing should be reusable without knowing which surface or semantic color is applied.

### Quiet chrome, clear content

Navigation and shell surfaces should recede. Conversation, code, diffs, status, and decisions carry visual priority.

### Hairlines before containers

Prefer a shared frame, section divider, or subtle border over wrapping every item in its own card. Use raised surfaces only when elevation communicates behavior: menus, dialogs, popovers, and truly discrete cards.

### State outranks decoration

Semantic color communicates working, completed, warning, destructive action, or agent identity. It should not become ambient decoration.

### Native behavior

Use platform conventions for navigation, menus, sheets, toolbars, swipe actions, focus, and accessibility. Custom styling should refine the native structure, not fight it.

## 3. Foundations

### 3.1 Product color tokens

The application theme is achromatic except for accents and semantic states.

| Token | Source value | Use |
|---|---:|---|
| `bg` | `#060606` | Main content background |
| `surface` | `#0d0d0d` | Shell, sidebar, list background |
| `surfaceRaised` | `oklch(0.235 0 0)` | Popovers, dialogs, raised cards |
| `elementHover` | `rgba(255,255,255,.06)` | Hover and pressed wash |
| `elementActive` | `rgba(255,255,255,.10)` | Selected or active wash |
| `border` | `rgba(255,255,255,.08)` | Default hairline |
| `borderStrong` | `rgba(255,255,255,.14)` | Focused or raised edge |
| `text` | `oklch(0.922 0 0)` | Primary text |
| `textMuted` | `oklch(0.708 0 0)` | Secondary text |
| `textFaint` | `oklch(0.556 0 0)` | Metadata, hints, tertiary labels |
| `accent` | `oklch(0.673 0.182 276.935)` | Primary indigo signal |
| `accentStrong` | `oklch(0.585 0.233 277.117)` | Strong/pressed accent |
| `danger` | `oklch(0.704 0.191 22.216)` | Destructive state |
| `dangerSoft` | `oklch(0.808 0.114 19.571)` | Softer destructive text/detail |
| `warning` | `oklch(0.828 0.189 84.429)` | Offline, caution |
| `statusWorking` | `oklch(0.718 0.202 349.761)` | Active agent work |
| `statusCompleted` | `oklch(0.765 0.177 163.223)` | Successful completion |
| `claudeBrand` | `#d97757` | Claude identity only |

Markdown and code-specific colors:

| Token | Source value | Use |
|---|---:|---|
| `inlineCodeText` | `oklch(0.811 0.111 293.571)` | Inline code text |
| `inlineCodeWash` | Violet 400 at 12% | Inline code background |
| `tokenKeyword` | `oklch(0.709 0.129 20)` | Keywords |
| `tokenString` | `oklch(0.770 0.110 168)` | Strings |
| `tokenNumber` | `oklch(0.780 0.120 80)` | Numbers |

#### Product color rules

1. Default to neutrals.
2. Use translucent white for borders and interaction washes so they adapt to nearby surfaces.
3. Never use accent color as a broad selected-row fill; a neutral active wash is calmer.
4. Keep status indicators small: dots, compact labels, icons, or narrow highlights.
5. Brand colors identify an agent; they do not recolor the surrounding component.
6. Red is reserved for destructive intent or failure, not emphasis.

### 3.2 Marketing color tokens

The landing page uses a subtly purple-tinted black palette:

| Token | Value | Use |
|---|---:|---|
| `--bg` | `#06040a` | Page background |
| `--bg-raise` | `#0c0913` | Raised marketing surface |
| `--ink` | `#ece7f7` | Primary copy |
| `--dim` | `#9c92b5` | Body copy |
| `--faint` | `#5d5178` | Metadata and quiet icons |
| `--line` | `#241c36` | Primary border |
| `--line-soft` | `#1a1428` | Subtle divider |
| `--purple` | `#8b5cf6` | Main CTA and brand signal |
| `--purple-hi` | `#b79df9` | Hover and highlight |
| `--purple-deep` | `#5b34b8` | Selection and deep accent |

Marketing may use restrained violet glow, gradient text, dot grids, and animated connector lines. Keep these effects away from routine product screens.

### 3.3 Typography

Primary family: **Geist**  
Technical family: **Geist Mono**

Use Geist for headings, controls, navigation, and prose. Use Geist Mono for version labels, metadata, code, identifiers, captions, timings, and diagram annotations.

Recommended hierarchy inferred from the implementation:

| Role | Size | Weight | Notes |
|---|---:|---:|---|
| Marketing display | 38–58 px | 600 | `1.05` line-height, `-0.035em` tracking |
| Marketing section title | 21–40 px | 600 | Tight tracking, balanced wrapping |
| Product title | 14–18 pt | 600 | Compact; avoid oversized app headings |
| Product body | 13–15 pt | 400 | Comfortable transcript reading |
| Product control | 13–14 pt | 500–600 | Short labels |
| Metadata | 11–12.5 pt | 400–500 | Often muted or mono |
| Code | 12–14 pt | 400 | Geist Mono |

Typography rules:

- Use no more than three levels of emphasis in one region.
- Prefer weight and tone before changing size.
- Headings use tight negative tracking; body copy does not.
- Body line-height should sit around `1.55–1.65`.
- Avoid all-caps labels unless the text is genuinely machine-like metadata.

### 3.4 Spacing

The product uses a 4-point base:

| Token | Value |
|---|---:|
| `spaceXS` | 4 |
| `spaceSM` | 8 |
| `spaceMD` | 12 |
| `spaceLG` | 16 |

Compose larger distances from the same rhythm: 20, 24, 32, 40, and 48. Product UI should generally stay compact. Marketing sections can expand to 72–140 px vertically.

### 3.5 Radius

| Token | Value | Use |
|---|---:|---|
| `controlRadius` | 6 | Inputs, compact buttons, small controls |
| `panelRadius` | 10 | Cards, popovers, sheets |
| `bubbleRadius` | 16 | Conversation bubbles |
| Capsule | 999 | Filters, agent nodes, status pills |

Avoid applying one large radius to everything. Radius indicates component type and elevation.

### 3.6 Borders and elevation

- Default border: 1 px low-alpha hairline.
- Strong border: focus, raised edge, or important separation.
- Shadows are dark and broad, used mainly for floating or showcase elements.
- Product surfaces should rely more on tonal separation than glow.
- Marketing screenshots may use a deep black shadow plus a faint violet halo.
- Do not create nested borders around every row and child object.

## 4. Layout language

### Product shell

- Main content sits on `bg`; navigation and list shell sit on `surface`.
- Lists are plain, compact, and attention-sorted.
- Rows align to a stable content rail.
- Toolbars use native placement and compact 44 pt touch targets.
- Secondary system states such as reconnecting remain quiet and do not shift content.
- On mobile, desktop tabs collapse into session lists and native navigation.
- Archive behavior maps to native swipe actions rather than persistent chrome.

### Marketing layout

- Content wrapper: maximum width `1140px`, with `32px` desktop gutters and `20px` mobile gutters.
- Hero: asymmetric two-column layout; copy left, generative/ASCII brand art right.
- Showcase screenshot may use a wider `1240px` frame.
- Feature content is grouped into one composition with shared alignment, not a collection of detached cards.
- Diagrams use a faint grid, hairline connectors, small capsules, and a stronger central hub.
- Responsive breakpoints collapse complex two-column compositions at roughly 900 px.

## 5. Components

### Buttons

Primary:

- solid violet on marketing pages;
- compact, medium weight;
- 8 px radius;
- hover shifts lighter, without scaling or excessive glow.

Secondary/ghost:

- transparent background;
- hairline border;
- muted text that brightens on hover.

Product actions should usually remain neutral unless they are primary, destructive, or status-bearing.

### Rows and selection

- Default row has no visible container beyond its parent surface.
- Hover uses `elementHover`.
- Selection uses `elementActive`.
- Primary label uses `text`; supporting data uses `textMuted` or `textFaint`.
- Status appears as a small leading/trailing indicator, never a full-row colored background.

### Pills and capsules

Use for filters, agent/device nodes, and concise status. Keep:

- a single-line label;
- 7–13 px internal spacing depending on density;
- hairline border;
- near-black fill;
- small icon or dot;
- no saturated fill unless it is an explicit action.

### Panels, menus, and dialogs

- Use `surfaceRaised`.
- Use `panelRadius`.
- Separate internal groups with hairlines.
- Prefer one shared outer panel to multiple floating cards.
- Dialog entrance is quick and calm; modal hierarchy should come from elevation and focus, not huge scale changes.

### Composer

The composer is a high-priority working control:

- sits close to transcript content;
- uses a distinct but quiet surface;
- attachments and supporting actions remain subordinate to the text entry;
- send/stop state must be immediately legible;
- maintain a full touch target even when visual controls are compact.

### Transcript and markdown

- Optimize for long-form scanning.
- Keep user/agent distinction clear without saturated chat-bubble colors.
- Inline code uses the violet text/wash pair.
- Code blocks use mono type and semantic syntax colors.
- Tool calls, elapsed time, and working state should be compact metadata.
- Preserve generous line-height even when surrounding controls are dense.

### Status

| State | Treatment |
|---|---|
| Working | Small pink signal, animated only when useful |
| Completed | Small emerald confirmation |
| Warning/offline | Amber dot plus faint explanatory text |
| Reconnecting | Neutral mini spinner and faint label |
| Destructive/error | Red icon, text, or compact treatment |
| Connected/normal | Usually no persistent badge |

Normal operation should be visually silent.

### Diagrams

- Use thin neutral connector lines and sparse violet animated segments.
- Nodes are small near-black capsules with hairline borders.
- Center hubs can be larger, raised, and lightly haloed.
- Dot grids must fade at the edges.
- Diagrams explain topology; avoid decorative complexity without meaning.

## 6. Motion

| Motion | Duration | Curve / behavior |
|---|---:|---|
| Signature fade-in | 500 ms | cubic-bezier(0.16, 1, 0.3, 1), Y 4 → 0 |
| Quick fade | 150 ms | standard ease |
| Menu in | 140 ms | standard ease |
| Dialog in | 180 ms | standard ease |
| Resize | 200 ms | ease-out |
| Collapse | 180 ms | ease-out |
| Resort | 260 ms | cubic-bezier(0.22, 1, 0.36, 1) |
| Hover fade | 150 ms | cubic-bezier(0.4, 0, 0.2, 1) |
| Working gradient period | 750 ms | continuous |
| Brand pulse period | 2.4 s | continuous |

Motion rules:

- Motion explains arrival, reordering, expansion, progress, or focus.
- Avoid bounce, overshoot, and large translations.
- Hover transitions should stay around 150–200 ms.
- Do not animate stable system status.
- Honor reduced-motion settings. Stop connector flows and marquees; preserve access to all content.

## 7. Iconography and imagery

- Product icons are simple line icons with consistent stroke weight.
- Default icons are muted; brighten only on hover or active state.
- Agent brand marks may retain their identity color but should be contained.
- Marketing imagery combines real product screenshots with technical ASCII/dither art.
- ASCII art uses Geist Mono, disabled ligatures, violet density gradients, and soft radial masks.
- Avoid generic 3D blobs, glassmorphism, neon cyberpunk treatments, and stock illustrations.

## 8. Accessibility

- Maintain minimum 44 pt touch targets on mobile.
- Never rely on color alone for status; pair it with text, an icon, position, or motion.
- Provide labels for icon-only controls.
- Respect reduced motion.
- Ensure muted text remains readable; reserve `textFaint` for nonessential information.
- Keep keyboard focus visible with `borderStrong` or an equivalent clear outline.
- Menus, sheets, navigation, and destructive actions should use native semantics where possible.
- Content hidden from visual motion must remain available through scrolling or static layouts.

## 9. Responsive behavior

- At narrow widths, collapse columns rather than squeezing content.
- Hide nonessential ASCII hero art below roughly 900 px.
- Stack marketing feature rows and move copy before diagrams.
- Scale diagram chips and hubs down while keeping labels legible.
- Reduce page gutters from 32 px to 20 px below 640 px.
- Keep primary actions visible and avoid overfilling the navigation bar.
- Product navigation should transform according to platform conventions, not merely shrink.

## 10. Do and do not

### Do

- Build with near-black neutral layers.
- Align content to a few stable rails.
- Use Geist and Geist Mono consistently.
- Let semantic colors remain scarce and meaningful.
- Prefer shared panels and hairline divisions.
- Use compact controls with proper hit targets.
- Keep motion subtle and accessible.
- Validate new screens against both dense and empty states.

### Do not

- Turn the product UI purple because the landing page is purple.
- Add neon green or other unrelated accent colors.
- Use glow around normal controls.
- Put every datum inside a rounded card.
- Use heavy borders to compensate for weak hierarchy.
- Make selected rows compete with warning or completion states.
- introduce oversized headings into the native app.
- Animate purely to make the interface feel busy.
- substitute generic dashboard patterns for the transcript-first workflow.

## 11. Implementation checklist

Before merging a new UI:

- [ ] Uses existing theme tokens; no unexplained one-off colors.
- [ ] Follows the 4-point spacing rhythm.
- [ ] Uses the correct radius by component type.
- [ ] Primary, secondary, and faint text hierarchy is clear.
- [ ] Selection remains neutral and semantic status remains dominant.
- [ ] Normal operation is visually quiet.
- [ ] Hover, focus, pressed, loading, empty, error, and disabled states exist.
- [ ] Touch targets and icon labels are accessible.
- [ ] Reduced motion is respected.
- [ ] Mobile layout transforms intentionally.
- [ ] Marketing-only glow, gradient, ASCII, and dense violet treatment have not leaked into product chrome.

## 12. Source map

This system was extracted primarily from:

- `apps/ios/Zeron/Theme/Theme.swift`
- `apps/ios/Zeron/Theme/Motion.swift`
- `apps/ios/Zeron/Views/HomeView.swift`
- `apps/ios/Zeron/Composer/ComposerView.swift`
- `apps/ios/Zeron/Transcript/`
- `apps/ios/Zeron/Markdown/`
- `apps/landing/public/index.html`

When implementation and this document diverge, treat the implementation as evidence, then update both deliberately.
