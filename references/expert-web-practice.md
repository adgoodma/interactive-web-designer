# Expert Web Practice — implementation and quality contract

Use with the main skill for every web build or redesign. Adapt examples to the user's
stack, requirements, existing design system and host rules. A prototype is not automatically
production-ready; state any unavailable verification or backend explicitly.

## 1. Discovery and art direction

Identify audience, key jobs, primary action, content, target browsers/devices, delivery
environment, data sensitivity, brand assets and measurable success. For an existing site,
inspect its architecture, routing, design tokens, interactions, data contracts, dependencies,
tests and constraints before changing anything. Protect working behaviour and user data.
Ask only for decisions that cannot reasonably be inferred.

Create a distinctive visual thesis suited to the content: define hierarchy, composition,
colour roles, type, rhythm, imagery, density, interaction and motion. Match the emotional
register to the audience: an editorial portfolio, enterprise dashboard, shop and public-service
form should not look or behave alike. Explore appropriate treatments such as editorial grids,
expressive typography, material texture, data-rich clarity or immersive scenes; avoid generic
gradient-card sameness and avoid imposing glass/animation on every product.

Define tokens for colour, type, spacing, radius, elevation, focus and motion. Use real supplied
content and authorised imagery; mark missing content clearly. Avoid fabricated testimonials,
customer logos, business metrics, sources and claims. Account for long strings, localization,
RTL, touch, low bandwidth, dark/high-contrast modes and text enlargement when relevant.

## 2. HTML, layout and progressive enhancement

- Start with a useful document: language, title, landmarks, logical headings, real links for
  navigation, buttons for actions, descriptive labels and semantic tables/forms. Use native
  controls before adding ARIA. No interactive-looking control may be inert.
- Use intrinsic Grid/Flex layouts, `minmax(0, 1fr)`, flexible media and `clamp()` deliberately.
  Add container size queries when a component responds to its own container; declare containment
  on an ancestor and leave a useful base layout. Prefer logical CSS properties for RTL.
- Check the exact browser target and subfeature using Baseline/compatibility tables. Anchor
  positioning, popover, scroll timelines and same-/cross-document view transitions have
  different support. Use `@supports` or the specific API check plus a practical fallback;
  syntax support does not guarantee correct rendering. Never user-agent-sniff as proof.
- Non-modal popovers are not dialogs. For modal UI prefer `<dialog>.showModal()` where suitable;
  provide a label, focus placement, Escape/close and focus restoration. For menus, tabs and
  comboboxes follow the relevant WAI-ARIA Authoring Practices keyboard pattern; do not apply
  menu roles to ordinary navigation. Expose open/selected/invalid states accurately.
- Essential content and navigation must work if animation, script or a network enhancement
  fails. Provide meaningful no-JS behaviour where the product and implementation allow it,
  not a false promise that every application works without JavaScript.

## 3. Interaction recipes and integration

Design each interaction as **trigger → state → feedback → recovery**:

| Pattern | Required behaviour |
|---|---|
| Navigation and mobile drawer | Working destinations, active state, keyboard and touch, close/Escape and appropriate focus return. Use modal behaviour only for a genuinely modal drawer. |
| Accordion and tabs | Use native `details` where appropriate; otherwise accessible names, correct expanded/selected states, keyboard behaviour and persistent readable panel content. |
| Form | Visible labels, appropriate input types/autocomplete, inline field errors and error summary as needed, loading/success/failure states, server-side validation and duplicate-submission protection. A static demo must not claim real submission. |
| Search, filter, sort | Define one source of truth; compute actual results, announce result count when useful, handle empty/loading/error, preserve focus and provide reset. Do not fake live results. |
| Data visualisation | Accurate units, time range and source; usable table/text alternative, keyboard-accessible controls and non-colour cues. Test filtering and calculations against known examples, including zero and missing values. |
| Drag, canvas, 3D | Provide a single-pointer non-drag alternative as well as keyboard access; text equivalents for meaningful content; offer static fallback and recover from failed graphics context. |
| Feedback and async actions | Distinguish pending, success and error; avoid disruptive announcements and repeated submissions. Honour actual backend results. |

For an existing site, follow its framework, styling, routing, content security policy (CSP),
dependency, i18n and test conventions. Wire real state/actions through established interfaces.
Do not silently replace content, send data, install dependencies, add tracking, publish or change
server configuration without the required authorization. If no backend is supplied, mark
client-side-only functionality and retain honest failure/placeholder states.

## 4. Motion, rendering and performance

Choose native CSS or Web Animations for simple motion; adopt a library only when its benefit
outweighs bundle, runtime, support and licence costs. Start with a complete static state.
Use view transitions/scroll timelines as enhancement with direct-update fallback. Offer controls
to pause persistent auto-motion when applicable; never hide core content awaiting an observer,
preloader, animation or network request. Do not hijack native scrolling by default.

Respect `prefers-reduced-motion` in CSS and JavaScript, including preference changes; replace
nonessential large movement, scaling, parallax and scroll effects with static states or subtle
fades. Disable pointer-only effects on coarse/touch pointers. Never autoplay sound; require an
explicit action, offer mute, and respect system permissions. Avoid flashing that risks seizures.
Profile rather than assume that any property is GPU-composited: `transform` and `opacity` are
often cheaper; blur, masks, `clip-path`, filters and large translucent layers can be costly.
Clean up event listeners, observers, timers, animation frames, workers and graphics resources.
Pause nonessential animation offscreen or when the page is hidden.

Budget page weight, fonts, media, scripts, main-thread work and network requests. Size responsive
images, reserve dimensions to prevent shifts, do not lazy-load the likely LCP image, and load
noncritical media or 3D only when useful. Measure and report, never promise 60fps unmeasured.
For websites with field data, target LCP ≤2.5 s, INP ≤200 ms and CLS ≤0.1 at the 75th percentile
segmented by mobile/desktop. Lab measurements diagnose, but are not field results.

## 5. Accessibility and safety

Target WCAG 2.2 AA unless the applicable requirement is stricter. Verify keyboard operation and
logical focus order; focus visibly indicated and not completely obscured by sticky UI; body text
contrast ≥4.5:1 and qualifying large text ≥3:1, with applicable exceptions; non-text contrast;
reflow at 320 CSS pixels except essential two-dimensional content; and target size ≥24×24 CSS
pixels or an applicable exception. Larger targets are preferable. Do not use colour alone.
Test reduced motion, forced colours, contrast preferences, zoom and screen readers where available.
Automated accessibility checks help but cannot establish full conformance.

Treat user, remote and file data as untrusted. Prefer `textContent` and safe DOM APIs; validate
URLs and use context-aware encoding or an established sanitizer when HTML is necessary. A CSP
is defence-in-depth, not a replacement for XSS prevention. No secrets in client code. Minimise
data collection, use explicit consent for optional sensors/audio/tracking, and follow the
deployment's privacy and permission model.

## 6. Portable HTML and embedded sites

When a standalone file is requested, inline required CSS/JS and authorised assets, avoid CDNs,
remote fonts, build-only imports and live endpoints unless explicitly required; verify with
network disconnected. Avoid unnecessary `localStorage`, navigation popups and downloads. If
local persistence is necessary, handle storage being unavailable and explain its scope.

For an existing host, preserve its CSP and embedding rules: preview environments may sandbox
scripts, same-origin storage, downloads or navigation. Test in the actual target environment
and report limitations; do not claim a static preview is interactive when scripts are blocked.
Choose a supported hosting/deployment option with the user rather than bypassing restrictions.

## 7. Definition of done

1. Trace the primary journey and every requested control end-to-end, including reset, dismissal,
   validation, loading, empty, success and error. Verify actual calculations on known fixtures.
2. Render desktop, tablet and narrow mobile; test 320 CSS-pixel reflow, touch, long content,
   keyboard-only, focus visibility, reduced motion and relevant light/dark or high-contrast modes.
3. Use relevant existing tests and lint/build tools; add focused tests for changed behaviour.
   Run automated accessibility checks when available, plus manual keyboard and visual inspection.
   Profile expensive animation and load behaviour if applicable.
4. Verify actual browser/deployment, no unexpected console errors, broken assets, unexpected
   network requests or horizontal overflow. Check host-specific sandbox/CSP and offline behaviour
   when promised. Test fallback with relevant capability unavailable.
5. Confirm the deliverable exists at the requested destination; distinguish measured results
   from targets and report any untested environments or unsupported features. Never claim
   compliance, production readiness, offline operation or live data without evidence.
