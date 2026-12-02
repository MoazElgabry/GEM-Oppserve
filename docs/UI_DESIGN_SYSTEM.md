# GEM-Oppserve interface design system

**Status:** Working implementation standard for the local pilot. This is a practical accessibility baseline, not a claim of WCAG 2.2 AA conformance.

## Product direction

The observatory is a place to discover useful opportunities, then investigate the evidence. The interface should lead with timely items, funding and fee-support status, and what remains unclear. Researchers should not need to maintain a profile or repeatedly search to benefit from it. Preferences and saved items stay in the browser; staff review is a separate protected workspace.

## Visual rules

- **Palette:** warm paper and quiet sage surfaces, deep green for primary text and actions, brass for small accents, and distinct borders to show where cards and sections begin and end. Status always has a text label as well as a color.
- **Typography:** use Manrope for display headings and DM Sans for interface text. Body copy is 16 px on wide screens and at least 14 px on compact screens. Supporting text is 13–14 px. Metadata, labels, and captions are at least 12 px; smaller type is reserved for decorative marks.
- **Brand mark:** use the project's own open-pages-and-discovery-spark mark. Avoid temple fronts, colonnades, and seal-like frames that could be mistaken for an institution's or bank's identity. Keep the mark identical in the public header, staff header, favicon, and installed-app icons; do not present it as the official Grand Egyptian Museum logo.
- **Spacing:** use a 4 px rhythm: 4, 8, 12, 16, 24, and 32 px. Give major sections more separation than controls within a section.
- **Surfaces:** cards use a white surface, visible border, 14–16 px radius, and a restrained shadow. Sections use a softly tinted surface or a clear top rule. Do not rely on a subtle background-color change alone to mark a boundary.
- **Controls:** interactive targets are at least 44 px high, including icon-only buttons. Icon-only controls use a fixed SVG box centered with grid placement; button and glyph sizing must not vary between component and shared styles. Inputs have visible labels, clear focus rings, and readable placeholders. Primary actions use one consistent deep-green treatment. Modal dialogs move focus inside, keep Tab navigation within the dialog, close on Escape, and return focus to the opener.
- **Focus and motion:** keyboard focus is visible across public, editorial, and operations views. Reduced-motion preferences suppress movement and transitions.

## Screen structure and behavior

- **First run:** a two-step setup asks about fields and interests, explains that choices stay on the device, and keeps the continue action visible after the choices.
- **Discover:** the landing view leads with opportunity discovery and reviewed funding/support signals. Cards keep event status, deadline, and support status distinct.
- **Browse:** search and common filters come first; less-used filters are progressive disclosure. Results remain visually separate, and an empty or unavailable state explains the next useful action.
- **Opportunity detail:** event facts, eligibility/fees, funding, and source evidence each have their own labeled group. The detail panel locks background scrolling, keeps a visible close control, and supports Escape.
- **Private alerts:** Telegram is an optional, separate connection. Topic selection is compact and easy to scan, privacy details can be expanded, and only the dialog scrolls while it is open.
- **Editorial work:** review queue, drafts, and source registry lead; public and archived catalogue records follow; system health and staff access come last. Editors see clear source evidence and draft/public states before actions. The sticky section bar marks the current section while scrolling.
- **Operations:** summaries, resource meters, feature controls, and source health are grouped into panels. Project estimates are distinguished from provider/account-wide limits.
- **Mobile:** navigation moves to a persistent bottom bar, long catalogues use a single column, cards retain their boundaries, controls remain finger-sized, and internal horizontal navigation is explicitly scrollable.

## Shared implementation

- `web/src/index.css` defines the semantic color, spacing, radius, typography, and control tokens.
- `web/src/design-system.css` is imported after the feature styles and applies the shared type scale, card surfaces, focus behavior, and responsive control rules across public, editorial, and operations screens. `web/src/ui/useModalFocus.ts` gives public dialogs the same focus-entry, keyboard-trap, Escape-close, and focus-return behavior.
- Header interests control: use a 44 px fixed button box and a 20 px SVG explicitly centered inside it. Feature styles should not set a competing size; this prevents the icon from drifting or shrinking at responsive breakpoints.
- Functional icons use the fixed-viewBox SVGs in `web/src/ui/Glyph.tsx`, with a fixed 20 px box and 16 px compact variant. Use these for buttons and labels instead of font glyphs so centering does not depend on font metrics; retain text glyphs only for non-interactive decoration.
- Component styles own each feature's layout and content-specific states. If a component needs a product-wide exception, update this document and the shared rule rather than adding another isolated visual patch.

## Operations hierarchy follow-up — 2026-12-02

- The independent review found that the Operations preview made administrators scan metrics, resource panels, and source leads before reaching the editorial review action. The preview now places a compact “Next editorial action” panel directly below the heading with a clear queue action; metrics and guardrails follow, and source leads remain collapsed until requested.
- The reviewer re-checked the change and confirmed the hierarchy issue is addressed; no further source-level accessibility issue was found. The change is recorded in the design plan and affects presentation only. `npm run build` and `npm run lint` pass; lint reports the existing 12 warnings. The Codex browser is unavailable in this session, so the changed layout has not been visually checked at desktop or phone widths. This is not a rendered accessibility or reflow verification.

## Review checklist

For each screen and state, review desktop and a phone viewport:

1. Can a person identify the page purpose, current state, and next useful action at a glance?
2. Are section and card boundaries obvious without relying on color alone?
3. Is any meaningful text below the minimum sizes, low contrast, clipped, or crowded?
4. Are all interactive targets at least 44 px and keyboard focus visible?
5. Does a dialog have one scroll area, an obvious close action, a usable phone layout, and a complete keyboard focus loop?
6. When a dense table becomes stacked cards or rows on phones, does each value keep its field label visible and exposed to assistive technology?
7. Are loading, empty, unavailable, selected, disabled, and review-required states explained?
8. Does the screen preserve the discovery-first flow and keep evidence and uncertainty visible?

## Latest review record — 2026-12-02

- Reviewed the 430 px phone preview across discovery, browse, opportunity details, Telegram setup, operations, and editorial review. Cards, facts, funding status, evidence, and next actions were distinct and readable after the shared type and surface pass.
- An independent source review identified missing modal focus containment/return, no current-section cue in the staff navigation, and Telegram helper copy below the mobile size floor. Those changes are implemented; dialog entry, Tab containment, Escape close, and focus return were checked interactively in both dialogs.
- The frontend-only `/admin` preview deliberately has no staff API, so it displays its unavailable-state screen. Populated staff forms and the active section indicator still need a phone walkthrough against a synthetic staff session before claiming their rendered behavior is fully verified.
- `npm run build` passes. `npm run lint` passes with existing warnings in unrelated worker, `App.tsx`, and editor code; this UI pass adds none.

## Telegram panel refinement — 2026-12-02

- Moved the alert setup dialog onto the shared canvas, border, radius, text, focus, and primary-action tokens in `web/src/design-system.css`, so it follows the same surface language as opportunity details and staff cards.
- Replaced the permanent “already connected” callout with a collapsed disclosure after topic selection. The setup steps now lead with topic choice, while replacement behavior and data sharing remain available before continuing.
- Group labels now name each set of checkboxes, and the selected-topic count is announced as it changes. On phone widths, topics are a single full-width stack and the main action stays visible while scrolling.
- The local browser surface was unavailable in this turn, so this update is build-checked but not visually re-inspected at 430 px. A fresh dialog walk-through, keyboard loop, 200% zoom/reflow, and screen-reader check remain part of pilot readiness; this is still a practical baseline, not a WCAG conformance claim.

## Independent UI review follow-up — 2026-12-02

- A code-only reviewer found that the staff access roster hides its column headings below tablet width, so role and status appear without visible field names. Each phone-sized row now renders “Account reference”, “Role”, “Status”, and “Actions” labels while retaining the desktop column headings and row/cell roles.
- Build and lint are the verification gate for this markup change; a populated roster still needs a rendered phone/tablet walkthrough and assistive-technology review. No rendered behavior is claimed here.
- The reviewer re-checked the implementation and confirmed the labels address the reported gap without breaking the table-cell structure. Their review was also code-only.

## Catalogue state copy review — 2026-12-02

- An independent source review found that the footer called listings examples even when the page identified the catalogue as live and reviewed. The footer now reflects live, cached, illustrative, and unavailable catalogue states; the reviewer confirmed the wording is consistent with each state.
- This was a source-level review. The Codex browser tab could not be inspected by this session, so updated footer rendering, populated staff views, contrast, overflow/reflow, keyboard traversal, and assistive-technology behavior remain unverified.

## Contrast review follow-up — 2026-12-02

- The independent code-only review identified low-contrast Telegram category labels and Operations Preview metric/support labels. Shared styles now use a darker text-accent token for Telegram labels and status accents, and the standard secondary text color for operations metrics, status labels, tabs, and footer text.
- The chosen Telegram label color measures 5.85:1 against the near-white dialog surface; the operations secondary color measures 6.42:1 against the white metric cards. These are checked palette pairings, not a claim of WCAG conformance; rendered states still need browser verification.
- The same pass replaced the discovery render-time clock read with an hourly-updated state and fixed the missing Browse-failure dependency for opening shared opportunity links. Build and lint pass; existing set-state-in-effect and control-character-regex warnings remain.

## Staff detail readability follow-up — 2026-12-02

- A source-level sweep found a small set of editorial/source-review details still inheriting their legacy 8–10 px component sizes: source-category badges, discovery notes, resource forecast text, a linked draft action, and a linked-source suggestion action. The shared staff rules now set those to 12–14 px and preserve 44 px action targets.
- The Worker and browser production build passes. Lint exits successfully with the existing 12 warnings; this CSS-only change adds none.
- Codex browser access remains unavailable in this chat, so populated staff views and the alert panel still need visual review at phone/tablet widths, plus keyboard, zoom/reflow, and screen-reader checks before pilot readiness can be claimed.

## Shared type-scale sweep — 2026-12-02

- A cross-screen CSS sweep also caught undersized branding labels on the public and operations headers. The shared stylesheet now keeps those labels readable, including the operations back-to-catalogue action, across responsive breakpoints.
- The sweep confirmed the remaining sub-12 px rules belong to hidden legacy selectors, non-text symbols, or components with later readable overrides. This is source evidence only; final rendered spacing and reflow still need the Codex browser review.

## Rendered mobile follow-up — 2026-12-02

- The Codex browser is available again. At 430 px, the operations and editorial development previews have clear panel boundaries and readable hierarchy. Operations source links were visibly too small; they now render at 13 px with a 44 px minimum target. The revised operations view was re-opened and each source link measured at 13 px and at least 44 px tall.
- The Telegram setup panel was inspected at 430 px and 360 px. Its topic rows remain readable and stack cleanly, the action strip now has a visible top border and shared surface, and the page has no horizontal overflow at either width. Escape closes the panel from its close control. The `/admin` route displays the expected frontend-only unavailable state because the staff API is not connected.
- This validates the public alert panel and the synthetic operations/editorial previews only. A populated staff workspace still needs a phone walkthrough. Keyboard focus containment/return, zoom/reflow at 200%, and screen-reader checks remain open; this is a practical baseline, not a WCAG conformance claim.
- `npm run build` passes after these changes. No hosted service, account, or live alert was used.

## Onboarding clarity and icon alignment follow-up — 2026-12-02

- First-run onboarding now leads with the main title and removes the extra slogan, explanatory paragraph, promise list, and duplicate local-storage note. The header carries one concise device-storage statement.
- The footer now separates project identity from a headed “Your local data” group. Download and clear actions look and read as buttons, with comfortable touch targets; clearing still asks for confirmation.
- Replaced the public app's functional Unicode font glyphs (including field, navigation, search, saved-heart, arrow, refresh, close, and evidence marks) with fixed-size SVG line icons. The Telegram modal close and link actions use the same component. Staff-specific SVG icons retain the shared stroke style.
- Rendered the onboarding page at 430 px and 320 px, the discovery page at 430 px, and the Telegram alert modal at 430 px using isolated local Chromium profiles and synthetic/local data. `document.documentElement.scrollWidth` matched each viewport. The discovery save control measured 44 × 44 px with a centered 21 × 21 px heart icon; the Telegram close control measured 44 × 44 px with a centered 16 × 16 px SVG. The 430 px onboarding render shows the footer grouping and clear button labels.
- An independent reviewer checked the onboarding hierarchy and the shared public/Telegram icon component. They found no material source or rendered issues in the supplied 430 px screenshots.
- `npm run build` passes. `npm run lint` exits successfully with the existing 12 warnings documented in `BUILD_RUNBOOK.md`; no new warning was introduced. This does not establish 200% zoom/reflow, full keyboard task completion, screen-reader output, or WCAG conformance. No live account, data, notification, or deployment was used.

## Staff, settings, and discovery polish — 2026-12-02

- Simplified staff navigation to “Back to Discover,” removed redundant signed-out page/card copy, and aligned the refresh action with the heading. The refresh control uses the shared SVG glyph. At 430 px it measures 101 × 44 px with an 18 × 18 px centered icon; at 320 px the controls stack without overflow.
- Removed the repeated device-storage notice from the public header and detail/alert copy. The concise “Your data”/“Your local data” note now appears with data controls in settings/sidebar and onboarding footer.
- Added a restrained divider and distinct warm surface before Funding & fee support to separate this editorial purpose from the preceding discovery section.
- Set the Edit interests control to a fixed grid centering rule. At 1440 px, the button measures 42 × 42 px and its 20 × 20 px icon is centered. The independent screenshot review confirmed this alignment and also checked the staff and 320/430 px screens; it found no material issue.
- The preview available during this pass did not contain rendered support-section opportunity cards, so the new funding divider was confirmed in source/style only at that point. A later phone-width capture with the synthetic fellowship card is recorded below.

## Reduced-motion navigation follow-up — 2026-12-02

- The source-suggestion action in the staff review flow now chooses automatic scrolling when `prefers-reduced-motion: reduce` is active, matching staff section navigation. This closes a source-identified mismatch where an explicit smooth-scroll request bypassed the shared reduced-motion CSS rule.
- `npm run build` passes. `npm run lint` exits successfully with the same 12 existing warnings and no new warning. The Codex browser preview is running at `http://127.0.0.1:5175/`; this change is source/build checked, not browser-interaction verified. Full keyboard task completion, 200% zoom/reflow and screen-reader checks remain open.

## Public screen navigation and focus follow-up — 2026-12-02

- Discover, All opportunities, and Saved now move keyboard focus to the active page heading when the screen changes, including changes restored from the URL/history. Initial load and ordinary filter/query updates do not steal focus. Scrolling follows the reduced-motion setting.
- If opening an opportunity changes the screen while its detail dialog is active, heading focus is deferred; when that dialog closes, focus moves to the new screen heading. Same-screen dialog close continues to return focus to its opener.
- `npm run build` passes and lint exits successfully with the existing 12 warnings. Independent source review found no material issue in the focus lifecycle. This is not yet a rendered keyboard interaction check; full keyboard completion, 200% zoom/reflow, and screen-reader output remain open.

## Rendered navigation and reflow check — 2026-12-02

- An isolated headless Chromium session against the local synthetic UI preview verified that Discover-to-Browse and Discover-to-Saved focus the visible screen heading. Opening an opportunity kept focus inside its dialog; closing it focused the Browse heading. With reduced motion emulated, the navigation requested `auto` scrolling.
- The onboarding view had no horizontal overflow at 320 px or 430 px and at 720 CSS px with device-pixel ratio 2. Discover also had no overflow at 720 CSS px / DPR 2; the opportunity dialog had no overflow at 430 px. The 720 CSS px / DPR 2 setup emulates the viewport and pixel scale of 200% desktop zoom; it is not a native browser zoom setting.
- The browser used an isolated profile and fictional development records; it made no Worker/API writes and used no accounts. These checks verify rendered focus state and responsive bounds, not complete keyboard-only task completion, native zoom behavior, or assistive-technology output.

## Funding section visual check — 2026-12-02

- Rendered the support section with its synthetic fellowship card at 430 × 932. The diamond divider separates it from the preceding deadline card, and the support heading, explanation, action, and card sit inside a distinct warm panel. The document has no horizontal overflow (`scrollWidth` 415 px at a 430 px viewport).
- Screenshot: [funding-support-card-430.png](ui-evidence/funding-support-card-430.png). The item is clearly marked fictional and was served by the local development preview only.

## Interests control alignment follow-up — 2026-12-03

- Removed the duplicate interests-button dimensions from component and mobile styles. The shared control is now fixed at 44 × 44 px with a 20 × 20 px SVG placed at the grid center; global border-box sizing keeps the visible circle and hit target on the same box.
- An independent source review confirmed the SVG artwork is symmetric around its viewBox center and found no remaining sizing/position override. It also found the heart, close, and refresh controls use fixed centered glyph boxes.
- `npm run build` passes. The local preview responds, but this session could not capture a rendered screenshot; optical alignment remains unverified until the user-facing preview is inspected. This is not an accessibility-conformance claim.

## Original brand symbol follow-up — 2026-12-03

- Replaced the colonnade motif, which could be confused with an institutional or financial logo, with an open book and discovery spark. The icon communicates research and discovery without copying the museum's official identity.
- Reused the mark in the public and staff headers, SVG favicon, Apple touch icon, and all three PWA icon sizes. The old purple Vite favicon was replaced too.
- Added a `v=2` cache-busting query to the active logo, favicon, Apple touch icon, and manifest icon URLs so browsers and installed-app manifest refreshes do not reuse the replaced colonnade artwork.
- The updated raster icons were rendered from the same vector drawing and visually checked at 180 px and 512 px. Browser-header rendering remains subject to the local preview check.
