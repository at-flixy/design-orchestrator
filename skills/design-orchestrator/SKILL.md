---
name: design-orchestrator
description: "Select and coordinate installed design skills for website and app UI/UX work, including redesigns, prototypes, motion and accessibility reviews. Use for landing pages, dashboards, mobile flows and focused visual fixes. Skip backend-only changes, documents, standalone graphics and discussion of skills."
---

# Design Orchestrator

Choose the smallest set of specialists that will improve the requested outcome, then do the work. Keep the choice internal except for a brief skill notice or when the user asks for a recommendation. A routing question alone calls for advice only.

## Decide before loading specialists

Identify the deliverable, the person using it and their main action. Inspect the relevant existing screen, components, tokens, design instructions and reference material when available. A SaaS pricing page sells a product. Its billing settings help a user manage it. Route by the action, even when both live in the same repo.

Honor explicit skills, exclusions, existing conventions and the user's scope. A review stays read-only. “Review and fix” authorizes the requested fixes and retest in the same run. A small local correction can use the existing component pattern directly. Skip unrelated design work, even when a backend task mentions a screen.

Pick **one lead per distinct deliverable**. Start with the most specific matching outcome below. Add a specialist only for a separate requirement or demonstrated risk. A page and its embedded demo usually share a lead. A public site and an operational dashboard may need different ones.

| Requested outcome | Lead and boundary |
|---|---|
| Text concepts only, e.g. “give me three hero ideas without code” | Use `frontend-design` for web composition or `interface-design` for product flows. Return ideas in the requested form. Skip implementation, images, pickers and browser runs. |
| Faithfully implement an approved screenshot or mockup | `image-to-code`. Preserve layout, copy, assets and interaction intent. A mood reference alone permits original composition. |
| Compare working UI alternatives, e.g. “show three variants with a switcher” | `prototype`. Isolate exploration, vary structure or behavior, respect the requested count and scope. One prototype, a list of ideas or “choose for me” alone does not require a picker. Integrate only when authorized, including a choice explicitly delegated to you. |
| Find failures with extreme or missing values, long localized text, empty or crowded lists | `break-ui`. Use synthetic fixtures in an isolated preview. Keep toggles out of shipped code. For read-only review use an existing preview or temporary browser state. |
| Audit web code for keyboard access, focus, forms or interface standards | `web-design-guidelines`. Follow the installed version’s instructions for obtaining its rules. Report concrete locations. Check browser behavior when available. For screenshot-only feedback distinguish visible issues from untested behavior. |
| Critique visual hierarchy, simplify a cluttered UI, or refine existing spacing, type and copy | `impeccable`. Stay within the brief and the existing visual system. |
| Apple-style web interactions, interruptible sheets, swipe or drag momentum | `apple-design`. Mobile width alone is insufficient. Follow platform conventions for native apps. |
| Button feedback, tooltips, popover details and general component interaction polish | `emil-design-eng`. For a new transition use `animate`, for dropped frames on web use `animation-performance`, for a motion audit across a codebase use `improve-animations`. On native platforms use the project's motion APIs and profiler. |
| Product screens, dashboards, settings, admin tools, mobile navigation, data-entry workflows | `interface-design`. Preserve information density, navigation, permissions and task-critical actions. |
| New public landing or campaign page with creative freedom and a compatible stack | `design-taste-frontend`. Use the constraints below. |
| Original site or page bound to a brand, framework or layout incompatible with Taste | `frontend-design`. Also use for original web compositions outside the categories above. |
| Choose UX patterns, compare palettes, typography, charts or platform guidance | `ui-ux-pro-max`. Query only the relevant domains. Reuse project tokens where defined. |
| Document the existing UI as DESIGN.md | `design-md`. Only create a design-system document when requested. |

## Combine without conflicts

- Check the active skill catalog first. Read the chosen specialist’s `SKILL.md` only if available. Follow relevant references relative to that skill. If a sibling link is missing, resolve by skill name in the catalog. For duplicates prefer project guidance, then the user's Codex copy. Load one copy. If the specialist is missing, use a compatible installed skill or work directly from the project conventions. Flag any material limitation. Never claim to have used a missing skill, install dependencies without a request, or recursively run this router.
- Give each specialist a distinct job. For example, use `interface-design` for a members list and `break-ui` for its requested overflow checks. A visual review plus keyboard audit can pair `impeccable` with `web-design-guidelines`. Avoid stacking competing page styles. Reassess when the user changes from exploring to implementing or reviewing.
- Protect supplied copy, contact details, brand, data and working behavior. Prefer a compatible lead over imposing a skill's default theme, demo data, framework conversion, extra approval step or output format. Ask only about consequential unresolved choices. The design request alone does not authorize deployment, publication, paid services or changes to live data.
- For Taste, check compatibility before choosing it. Apply the following kit-specific guidance only if the installed version uses these tools. Prefer `frontend-design` for strict branding, server-rendered requirements, reduced effects or a production page whose real content conflicts with the kit. Run any kit scripts by their actual paths against a local build in a dedicated workspace with a disposable browser profile. Check parent folders for active `.taste-skill` runs. Keep its assets and gate state isolated, and run its checks explicitly. Never send private content to asset searches.

## Verify the requested outcome

For implementation, run targeted project checks and exercise the changed path. Inspect the rendered result at relevant desktop and narrow widths for web, or on the target device or emulator for native UI. Check affected states such as keyboard focus, loading, empty results, recovery after error, long values and reduced motion. For a reference, compare at the same viewport. Fix and retest within scope. For an audit report findings without changing the project. Distinguish observed results, simulated data and unverified behavior.
