# Research sources and continuing currency

Primary sources reviewed 11 December 2026. Web support, library APIs, licences and standards
evolve: recheck the linked live documentation and exact feature/browser matrix at implementation
time. Baseline is a useful support signal, not a guarantee for older browsers, webviews,
assistive technology or every subfeature. WCAG 3 is under development; use WCAG 2.2 unless the
applicable requirement specifies otherwise.

## Design and accessible interaction

- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) — current accessible-design criteria.
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/practices/read-me-first/) —
  semantic widgets and the keyboard behaviours roles promise.
- [W3C reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html),
  [focus not obscured](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html),
  [target size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html),
  [dragging movements](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html)
  and [contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) — detailed
  thresholds, scope and exceptions.
- [W3C evaluating accessibility](https://www.w3.org/WAI/test-evaluate/tools/selecting/) —
  tools support but do not replace manual evaluation.
- [W3C Ethical Web Principles](https://www.w3.org/TR/ethical-web-principles/) — design that
  respects users, privacy and agency.

## Modern web platform

- [Web platform Baseline](https://web.dev/baseline) and
  [MDN compatibility guidance](https://developer.mozilla.org/en-US/docs/Glossary/Baseline/Compatibility) —
  assess support against the real browser matrix.
- [MDN container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Containment/Container_queries),
  [CSS anchor positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Anchor_positioning)
  and [scroll-driven animations](https://drafts.csswg.org/scroll-animations-1/) — responsive,
  context-aware layout and progressive scroll effects.
- [MDN View Transition API](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API),
  [Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API) and
  [`dialog`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog) —
  understand each capability's support and behaviour; popovers are non-modal. Experimental
  interest invokers must not be required for core interactions.
- [Reduced motion](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion),
  [IntersectionObserver](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
  and [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) —
  inclusive motion and efficient observation.

## Performance and security

- [Core Web Vitals](https://web.dev/articles/vitals) — field LCP, INP and CLS thresholds;
  [animation performance](https://web.dev/articles/animations-guide),
  [optimizing CLS](https://web.dev/articles/optimize-cls) and
  [long tasks](https://web.dev/articles/optimize-long-tasks) — practical measurement and fixes.
- [OWASP XSS prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
  and [CSP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) —
  safe rendering and defence in depth.
- [React Bits licence](https://github.com/DavidHDev/react-bits/blob/main/LICENSE.md) —
  inspect current restrictions on component/port redistribution and tool exports before use.

Inspiration galleries and vendor showcases are useful for aesthetic direction, not evidence
of accessibility, compatibility, performance or permission to copy assets. Prefer original
work and verify the rights of every reused image, font, sound and code component.
