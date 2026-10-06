## Summary

Jump to a topic:

- [Decision record](#decision-record)
- [Brand](#brand)
- [GOV.UK basis and handover](#govuk-basis-and-handover)
- [Theming and component status](#theming-and-component-status)
- [Component library](#component-library)
- [Testing and accessibility](#testing-and-accessibility)
- [Using the kit](#using-the-kit)
- [Layout and navigation](#layout-and-navigation)
- [Components](#components)
- [Contribution and maintenance](#contribution-and-maintenance)

### Decision record

| ID | Decision | Status |
|---|---|---|
| ADR-001 | The site carries product-team decisions; the wiki indexes all decisions | ACCEPTED |

### Brand

| ID | Decision | Status |
|---|---|---|
| IDR-001 | We'll brand products according to the needs of their users | ACCEPTED |
| IDR-002 | Brand is the product name, header, service navigation, footer, typeface, brand colour and logo | ACCEPTED |
| IDR-003 | Three brands: how each brand looks | ACCEPTED |

### GOV.UK basis and handover

| ID | Decision | Status |
|---|---|---|
| ADR-002 | Start with the GOV.UK Design System | ACCEPTED |
| ADR-003 | Extend GOV.UK only where needed | ACCEPTED |
| ADR-004 | Target GOV.UK Frontend v6.5.0 | ACCEPTED |

### Theming and component status

| ID | Decision | Status |
|---|---|---|
| ADR-005 | Theme with tokens (CSS variables), not hardcoded values | ACCEPTED |
| ADR-006 | Components are standard or experimental | ACCEPTED |

### Component library

| ID | Decision | Status |
|---|---|---|
| ADR-007 | We will develop our own component library based on GOV.UK Frontend | ACCEPTED |
| ADR-008 | Component library to start with HTML | ACCEPTED |
| ADR-009 | Single CSS and JS files that work with HTML as the basis of the component library ⚠ | ACCEPTED |
| ADR-010 | Combine GOV.UK and i.AI CSS and JS into individual files ⚠ | ACCEPTED in the draft; in question (ADR-011) |
| ADR-011 | Does the frontend package bundle GOV.UK Frontend, or hold only the i.AI extensions? | TO DECIDE |
| ADR-012 | Lightweight framework-specific wrappers ⚠ | ACCEPTED |
| ADR-013 | We'll provide lightweight framework wrappers around plain HTML ⚠ | ACCEPTED |
| ADR-014 | Which frameworks does the component library support? | TO DECIDE |
| ADR-015 | Are i.AI projects built in Astro? | TO CONFIRM |
| ADR-016 | Component library: import structure | ACCEPTED |
| ADR-017 | Which class prefix do i.AI additions use? | TO DECIDE |
| CL-0001 to CL-0005 | Recorded in the component-library repo | – |

### Testing and accessibility

| ID | Decision | Status |
|---|---|---|
| CL-0006 to CL-0011 | Recorded in the component-library repo | – |
| ADR-018 | Components meet WCAG 2.2 AA | ACCEPTED |

### Using the kit

| ID | Decision | Status |
|---|---|---|
| ADR-019 | The kit is called the i.AI Design Kit | ACCEPTED |
| ADR-020 | We'll optimise the Design Kit for use by AI agents as well as humans | ACCEPTED, amended by ADR-001 |
| ADR-021 | Agents read GitHub directly; no MCP for now | ACCEPTED |
| ADR-022 | The kit is accessible by humans and AI | ACCEPTED |
| ADR-023 | We'll optimise the Design Kit for designing in code, not Figma | ACCEPTED |
| ADR-024 | We will target the three routes used in i.AI | ACCEPTED |
| IDR-004 | Content principles for the kit | ACCEPTED |

### Layout and navigation

| ID | Decision | Status |
|---|---|---|
| IDR-005 | Horizontal layout option | ACCEPTED |
| IDR-006 | Information density is solved per product through layout patterns | ACCEPTED |
| IDR-007 | One thing per page in app-style products | TO DECIDE |
| IDR-008 | External public page and internal app structure | ACCEPTED |

### Components

| ID | Decision | Status |
|---|---|---|
| IDR-009 | Toggle: an accessible pattern with no disabled state | ACCEPTED |
| IDR-010 | Card prominence and interactivity are independent axes | ACCEPTED |
| IDR-011 | Clickable cards fill on hover | ACCEPTED |
| IDR-012 | Card link treatment | ACCEPTED |
| IDR-013 | Card icons are introduced in markup | ACCEPTED |
| IDR-014 | Subtle variants of input components | ACCEPTED |
| IDR-015 | Tertiary button built from existing styles | ACCEPTED |

### Contribution and maintenance

| ID | Decision | Status |
|---|---|---|
| ADR-025 | We'll assume that the Design Kit will not have a dedicated team | ACCEPTED |
| ADR-026 | Federated, high-trust contribution model | ACCEPTED |

---

## The decision record

### ADR-001 — The site carries product-team decisions; the wiki indexes all decisions
Status: ACCEPTED · Date: 2 October 2026 · Amends ADR-020 · Source: Draft ADR-026

**Context.** Decisions were recorded in three places: the design-system repo, the component-library repo and a separate draft. Copying between them creates copies that drift apart.

**Decision.**
- The design kit site publishes the seven decisions that apply to product teams, at /principles/decision-record: IDR-001, ADR-002, ADR-003, ADR-013, ADR-020, ADR-023 and ADR-025. ADR-002, ADR-003, ADR-020 and ADR-025 merge other decisions; the site carries only its own part of each.
- The repo wiki indexes all decisions. Design-system decisions are listed with a summary and a link. Component-library decisions are linked only. Decisions in neither repo are written in full here.
- Both repos keep their own decision files.

**Consequences.** When a repo decision changes, its wiki entry needs updating. Agents reading the site see only the seven decisions and need pointing to the wiki and repos for the rest.

**Open.** Whether the repos keeping their own files has a review point.

---

## Brand

### IDR-001 — We'll brand products according to the needs of their users
Status: ACCEPTED · Published on the site · Date: 29 September 2026 · Source: SITE-1

**Summary.** Each product is branded according to the needs of its users. A product that is part of a public service on GOV.UK, or for use across the civil service, is branded GOV.UK. A product for internal use in a department is branded as that department. Internal i.AI products, early experiments from i.AI, and sites that promote i.AI as an organisation can be branded i.AI.

### IDR-002 — Brand is the product name, header, service navigation, footer, typeface, brand colour and logo
Status: ACCEPTED · Date: 6 October 2026 · Source: new; merges Draft ADR-019, Draft ADR-027, DS-003 and Draft IDR-013

**Context.** Under ADR-003, existing styles can only change where they form part of a brand, so this list decides what each brand may restyle.

**Decision.** Brand is a closed list of seven elements: the product name, header, service navigation, footer, typeface, brand colour and logo. Changing these is enough to move a product between the three brands. Nothing else counts as brand.

*Typeface.*
- i.AI-branded products use Inter, with the font stack Inter, Helvetica, Arial.
- GOV.UK-branded products on the GOV.UK domain use GDS Transport through GOV.UK Frontend defaults, with no overrides and no other fallback.
- Products not on the GOV.UK domain use GOV.UK Frontend's fallback stack (Helvetica, Arial).

*Navigation.* The service navigation is styled by brand. What it contains, and any further navigation such as a sidebar or a customised top bar, is tailored to each product. Wider templates are acceptable where there is a good reason, such as complex tables or maps.

**Rationale.** A closed list makes ADR-003 checkable: a style change either touches one of these elements or needs a case of its own. The header, service navigation and footer all carry brand marks. Teams want the header for legitimacy but need flexibility in navigation for data-heavy products. Inter completes the i.AI brand's typeface, colour and logo. GDS Transport is licensed for the GOV.UK domain only.

**Consequences.**
- The header, service navigation and footer components each need a version for each brand.
- Inter adds a font download, and switching brand needs a layout check.

**Open.**
- Whether brand colour extends to links and buttons in i.AI-branded and departmental products.
- The GDS Transport and crown licensing position for civil servant tools outside a GOV.UK service domain.
- The typeface for departmental products.

### IDR-003 — Three brands: how each brand looks
Status: ACCEPTED · Date: 4 and 23 September 2026, aligned 2 October 2026 · Source: Draft ADR-018

**Context.** Products sat on an implicit spectrum from close to GOV.UK to far from it, with no shared vocabulary. Experimental products carrying the GOV.UK brand create reputational risk.

**Decision.** Every product carries one of three brands, chosen by the needs of its users (IDR-001), not by its stage: a prototype of a GOV.UK product carries GOV.UK branding. Each brand changes only the elements in IDR-002.

- **GOV.UK:** blue header with the crown, GDS Transport, green buttons, everything else standard.
- **i.AI:** light header with the i.AI logo, Inter, and pink as the single brand colour (the closest pink in the GOV.UK palette). Uses selected elements of the i.AI corporate brand (logo, typeface, colour) so products feel part of the corporate brand family, without copying ai.gov.uk exactly.
- **Departmental:** the GOV.UK generic header with the department's logo, black by default, recoloured to the department's colour on request.

All three brands run the same kit functionality and differ by theme only.

**Rationale.** GOV.UK Frontend's generic header is designed to be customised this way. One flexible template avoids building a frontend for every department. The i.AI logo works better on a light background.

**Consequences.**
- Branding guidance helps people choose a brand first, then shows how to apply it.
- The kit site is i.AI-branded and is the live example of this decision. ai.gov.uk will look like the odd one out for now.
- Pink must pass the contrast gate wherever it is used.
- The external public page (IDR-008) keeps the GDS header and footer for every brand, a conscious exception for i.AI-branded products.
- Departments may reject a header-only change and ask for their own design system; to be tested on the first departmental product.

**Open.** How users respond to pink, which has had internal pushback. Whether i.AI products keep standard blue links and green buttons. Who decides which brand a new product carries.

---

## GOV.UK basis and handover

### ADR-002 — Start with the GOV.UK Design System
Status: ACCEPTED · Date: 6 October 2026 · Published on the site as "We'll use an adapted version of the GOV.UK Design System" · Source: merges SITE-2, DS-004 and DS-005

**Decision.** Every product starts from the GOV.UK Design System: GOV.UK Frontend as the code basis, and its guidance and principles. We adapt it by adding the styles, components and patterns our products need (ADR-003).

**Rationale.** Some products must be branded GOV.UK, so using the GOV.UK Design System everywhere is simpler. GOV.UK Frontend was made for informational websites and forms used rarely by the public; our products are apps civil servants use repeatedly for complex tasks, so it needs extending. Building on GOV.UK lets us share components and fixes with other departments, and take theirs.

### ADR-003 — Extend GOV.UK only where needed
Status: ACCEPTED · Date: 6 October 2026 · Published on the site as "We'll only extend the GOV.UK Design System where necessary" · Source: merges SITE-3, DS-006, DS-007, Draft ADR-001, Draft ADR-002, Draft ADR-006, Draft ADR-007 and Draft ADR-025

**Decision.**

*Add, don't change.* We only add to the kit to meet a currently unmet need: use what exists; make something new only when you need to; consider contributing it back. Styles (colour, borders, typography) are the fixed base. New components are built from existing styles, and new patterns from existing components. Existing styles change only where they form part of a brand (IDR-002).

*Record every departure.* Departures from GOV.UK Frontend are recorded as answers to pain points, not starting places. For example, a product should not start with a two panel layout, but can use one if a linear flow is making the app less usable. Each departure is recorded against four fields:
- the GOV.UK pattern departed from
- what the product needed that the pattern did not provide
- what was built instead
- what would need to be true to promote it to a general pattern

*Keep it reversible.* Products must be able to stand alone as i.AI, be handed over as a GOV.UK product, or be handed to a department. Components wrap and layer GOV.UK Frontend rather than fork it: no markup changes, no class renames. Deleting every extension class returns valid stock GOV.UK markup with no further edits. This applies to components; layout and navigation are patterns built from stock components and are outside it.

*Components with no GOV.UK equivalent* (for example a toggle, card or chart) stay as they are when a product converts to full GOV.UK. Where another department has already built one, we copy its styles and JS into the kit rather than depend on that department's design system.

**Rationale.** A layered rule replaces a subjective "does it look like GOV.UK?" test with something checkable. Consistently recorded departures are the evidence base for future AI design patterns. Wrapping keeps standard markup, so a receiving team can strip the layer without a migration project.

**Consequences.**
- Brand-new styles should be rare and need a strong case.
- The kit becomes the central register of product departures. Recording them costs effort mid-build, when teams are least inclined.
- Handover must state which components have no GOV.UK equivalent; the receiving team inherits or replaces them. The card has no upstream layer to strip back to.

### ADR-004 — Target GOV.UK Frontend v6.5.0
Status: ACCEPTED · Date: August 2026 · Source: Draft ADR-008

**Decision.** The kit targets GOV.UK Frontend v6.5.0, with automated tests (CL-0006) to flag when to bump versions.

**Rationale.** The kit extends version-bound class names and variables, and pinning keeps the benefit of GOV.UK's maintenance work.

**Consequences.** Products on earlier versions may need some refactoring. Which version each of the eight repos is on is still to be verified.

**Open.** Nothing enforces v6.5.0 yet: the packages accept govuk-frontend 6 or later and the kit site uses ^6.4.0. Pin a minimum of 6.5.0, or amend this decision to cover v6.

---

## Theming and component status

### ADR-005 — Theme with tokens (CSS variables), not hardcoded values
Status: ACCEPTED · Date: August 2026 · Source: Draft ADR-004

**Decision.** All visual values live in design tokens and CSS variables. No component carries a hardcoded visual value. GOV.UK Frontend's own component variables are not updated.

**Rationale.** Switching theme means only updating tokens, so brand decisions can change without rework. Leaving GOV.UK's variables alone avoids maintaining them.

**Consequences.** Every component build must be checked against this. GOV.UK Frontend uses the link-colour variable for more than links, which constrains theming i.AI-branded products.

### ADR-006 — Components are standard or experimental
Status: ACCEPTED · Date to confirm · Source: Draft ADR-029

**Decision.** Every component is standard or experimental.
- **Standard:** in the GOV.UK Design System, or a standard component in the real world that GOV.UK lacks (for example, the toggle). No label.
- **Experimental:** components we are less confident in (for example, an AI confidence score). Labelled.

**Rationale.** The label tells people and agents where to take care. Whether a component is proven matters more to a team than where it came from.

**Open.** How a component moves from experimental to standard. How a receiving department tells which components have no GOV.UK equivalent (ADR-003).

---

## Component library

Decisions recorded in the component-library repo are listed at the end of this section, not copied.

### ADR-007 — We will develop our own component library based on GOV.UK Frontend
Status: ACCEPTED · Date: 4 September 2026 · Source: DS-008 (design-system repo)

**Summary.** We develop our own component library based on GOV.UK Frontend, published as an npm package for the languages used in i.AI and recommended by i.AI frontend engineers.

### ADR-008 — Component library to start with HTML
Status: ACCEPTED · Date: August 2026 · Source: Draft ADR-010

**Decision.** Components start as pure HTML. New components must allow the markup to be copied and pasted, as GOV.UK Frontend does.

**Rationale.** The engineering team preferred HTML. It allows simpler framework wrappers and continues how GOV.UK Frontend works.

**Consequences.** Adding components probably needs frontend expertise, possibly helped by AI skills.

**To confirm.** Whether the copy-and-paste route still applies alongside the npm packages.

### ADR-009 — Single CSS and JS files that work with HTML as the basis of the component library ⚠
Status: ACCEPTED · Date: 4 September 2026 · Source: DS-009 (design-system repo)

**Summary.** Like GOV.UK Frontend, the library is based on single CSS and JS files that work with plain HTML, so it works in any framework that renders the right HTML.

**Pending (ADR-011).** "Single files" fits both a bundled and an extensions-only package.

### ADR-010 — Combine GOV.UK and i.AI CSS and JS into individual files ⚠
Status: ACCEPTED in the draft; in question (ADR-011) · Date: August 2026 · Source: Draft ADR-012

**Decision.** Combine the GOV.UK and i.AI CSS and JS into one file each.

**Rationale.** Cuts installation from four steps to three, fixes import order, and avoids a GOV.UK version mismatch with i.AI extensions.

**Consequences.** We update the combined files whenever GOV.UK Frontend changes.

### ADR-011 — Does the frontend package bundle GOV.UK Frontend, or hold only the i.AI extensions?
Status: TO DECIDE · Raised: 2 October 2026 · Source: Draft ADR-031

**Context.** ADR-010 combines GOV.UK and i.AI files. CL-0002 holds only the i.AI extensions, with govuk-frontend as a peer dependency, and the code follows it. The kit site's own build combines them.

**Options.** Extensions only (CL-0002) · Extensions only, plus a prebuilt combined file for plain-HTML products with no build step · Bundle govuk-frontend (ADR-010).

**Trade-off.** Bundling gives a fixed import order and GOV.UK version, but i.AI must rebuild for every GOV.UK release. Extensions only lets teams take GOV.UK fixes directly, but they must import in the right order and use a compatible version (ADR-004).

**Suggested owner.** Component library engineers.

### ADR-012 — Lightweight framework-specific wrappers ⚠
Status: ACCEPTED · Date: 4 September 2026 · Source: DS-010 (design-system repo)

**Summary.** Lightweight framework wrappers sit on top of the shared CSS and JS, for React, Svelte, Solid.js and Web Components. Most products are in React, a few use Web Components and one uses Svelte; the frontend team recommends Solid.js as a slimmer alternative to React.

**Pending (ADR-014).** CL-0003 and the code include Astro; the code has no Web Components package.

### ADR-013 — We'll provide lightweight framework wrappers around plain HTML ⚠
Status: ACCEPTED · Published on the site · Date: 29 September 2026 · Source: SITE-6

**Summary.** Components are lightweight framework wrappers around plain HTML. Nunjucks was rejected because it is used in i.AI only for prototyping. Generating components in multiple frameworks was rejected as fragile. Supported frameworks: React, Svelte, Solid.js and Web Components.

**Pending (ADR-014).** CL-0003 and the code include Astro; the code has no Web Components package.

### ADR-014 — Which frameworks does the component library support?
Status: TO DECIDE · Raised: 2 October 2026 · Source: Draft ADR-032

| Source | React | Svelte | Solid | Web Components | Astro |
|---|---|---|---|---|---|
| ADR-012 (15 Sept) | ✓ | ✓ | ✓ | ✓ | – |
| CL-0003 (18 Sept) | ✓ | ✓ | ✓ | ✓ | ✓ |
| ADR-013 (29 Sept, published) | ✓ | ✓ | ✓ | ✓ | – |
| Code, packages/ (29 Sept) | ✓ | ✓ | ✓ | no package | ✓ |

**Options.** Follow the code (React, Svelte, Solid, Astro) · Follow ADR-013 (React, Svelte, Solid, Web Components) · Support all five.

**Suggested owner.** Component library engineers. Whatever is decided, ADR-012, ADR-013, CL-0003, CL-0004 and CL-0005 should then agree.

### ADR-015 — Are i.AI projects built in Astro?
Status: TO CONFIRM · Raised: 2 October 2026 · Source: Draft ADR-033

**Context.** CL-0003 states "Projects in i.AI should be built in Astro". No decision records this, though the cookie cutter and the component gallery (CL-0004) are Astro projects.

**Suggested owner.** Engineering, to confirm or remove. If confirmed, record when and by whom it was decided.

### ADR-016 — Component library: import structure
Status: ACCEPTED · Date: August 2026 · Source: Draft ADR-016

**Decision.** In the framework libraries, content is passed as children rather than props. For example, a select is built from individual components:

```jsx
<FormControl fullWidth>
  <InputLabel id="age-label">Age</InputLabel>
  <Select labelId="age-label" id="age" value={age} onChange={handleChange}>
    <MenuItem value={10}>Ten</MenuItem>
    <MenuItem value={20}>Twenty</MenuItem>
  </Select>
</FormControl>
```

**Rationale.** This is how popular libraries such as Material UI and shadcn work, so it is intuitive and easier to adopt.

**Consequences.** Components must be split up by hand and maintained that way.

### ADR-017 — Which class prefix do i.AI additions use?
Status: TO DECIDE · Raised: 2 October 2026 · Source: Draft ADR-034

**Context.** CL-0007's i.AI variant uses `govuk-checkboxes--subtle`; CL-0008's new component uses `iai-toggle__*`. A `govuk-` prefix on i.AI additions risks clashing with future GOV.UK classes and makes the i.AI layer harder to strip at handover (ADR-003).

**Options.** `iai-` for everything i.AI adds · `govuk-…--` for variants on GOV.UK components and `iai-` for new components, as a deliberate convention.

**Suggested owner.** Component library engineers.

### Recorded in the component-library repo

See `docs/architecture/decisions/` in the component-library repo.

| ID | Decision | Note |
|---|---|---|
| CL-0001 | Record architecture decisions | |
| CL-0002 | One npm package for central CSS and JS ⚠ | Extensions only; in question (ADR-011) |
| CL-0003 | Light framework packages ⚠ | Framework list pending (ADR-014, ADR-015) |
| CL-0004 | Gallery folder for working in and testing components ⚠ | Framework count pending (ADR-014) |
| CL-0005 | Test driven, agent assisted authoring ⚠ | Framework count pending (ADR-014) |

---

## Testing and accessibility

### Recorded in the component-library repo

| ID | Decision | Note |
|---|---|---|
| CL-0006 | Match GOV.UK tests | Provides ADR-004's version check |
| CL-0007 | i.AI variant tests ⚠ | Class prefix pending (ADR-017) |
| CL-0008 | Match expected HTML tests for new components | |
| CL-0009 | Behavioural Playwright tests for new components | |
| CL-0010 | Visual regression tests | |
| CL-0011 | Accessibility tests | Amended by ADR-018 |

### ADR-018 — Components meet WCAG 2.2 AA
Status: ACCEPTED · Date: 2 October 2026 · Amends CL-0011 · Source: Draft ADR-035

**Decision.** Components meet WCAG 2.2 AA, the current requirement for UK public sector websites. Accessibility tests and the contribution guide test and state against that level.

**Consequences.** CL-0011 and CONTRIBUTING.md need updating from WCAG 2.0. Axe covers only part of WCAG, so the accessibility reviewer (ADR-026) checks the rest.

---

## Using the kit: naming, routes and agents

### ADR-019 — The kit is called the i.AI Design Kit
Status: ACCEPTED · Date: 4 September 2026 · Source: Draft ADR-023

**Decision.** The kit is named the i.AI Design Kit.

**Rationale.** "Design system" carries preconceptions, such as restricting which colours people can use. A different word gives room to make something new. The name can change later.

**Consequences.** Content must make clear the kit is for engineers too. The feedback channel is #iai-design-kit.

### ADR-020 — We'll optimise the Design Kit for use by AI agents as well as humans
Status: ACCEPTED, amended by ADR-001 · Published on the site · Date: 29 September 2026, merged 6 October 2026 · Source: merges SITE-4 and Draft ADR-014

**Decision.** The Design Kit is optimised for both humans and AI agents, and is authored once for both. There is no separate agent-facing copy of components, tokens, guidance or decisions. Site content is written in pure markup, and agent skills are mainly about how to read it.

**Rationale.** AI helps small teams design in code and helps developers do design, but we do not want to build too much reliance on AI into our workflows. A hand-maintained agent copy drifts from the human one, and the copy agents read is the one nobody proofreads.

**Consequences.** Skills need to read site content reliably. The site is behind a login now and will be public in the long term. Under ADR-001, decisions are spread across the site, wiki and repos, but each still has one copy.

### ADR-021 — Agents read GitHub directly; no MCP for now
Status: ACCEPTED · Date: August 2026 · Source: Draft ADR-017

**Decision.** Agents are pointed directly to the kit content in GitHub, through skills. No MCP. No Figma MCP either, as the kit does not support Figma (ADR-023).

**Rationale.** An MCP would only point the agent to the same GitHub content. Reading GitHub directly works in more tools, and has been tested.

**Consequences.** Skills need building and linking with centralised skills work across i.AI.

### ADR-022 — The kit is accessible by humans and AI
Status: ACCEPTED · Date: 23 and 24 September 2026 · Source: Draft ADR-024

**Decision.** The kit always offers a non-AI route alongside the AI-assisted one. The AI-assisted route is a skill teams import into the tools they already use: it asks which brand the product carries (IDR-001), then generates a starting page. Components and patterns stay available directly on the site. Guidance is written for AI agents in general, tested with Claude but not specific to it.

**Rationale.** Teams want AI to get them to a starting point, then adjust it themselves. An AI-only route would exclude people who work differently.

**Consequences.** The current skill does not yet branch by brand. Skills must be maintained alongside the site.

### ADR-023 — We'll optimise the Design Kit for designing in code, not Figma
Status: ACCEPTED · Published on the site · Date: 29 September 2026 · Source: SITE-5

**Summary.** The Design Kit is optimised for working in code. Figma is not supported. Designing in code lets us build, test and iterate faster, and maintaining a Figma version would need more resources than we have. Teams may still use Figma for visual exploration.

### ADR-024 — We will target the three routes used in i.AI
Status: ACCEPTED · Date: 4 September 2026 · Source: DS-012 (design-system repo)

**Summary.** The kit targets the three routes people use in i.AI:
- a designer prototyping in code, using an agent skill that reads the design kit
- an engineer starting a new product from the cookie cutter, using an agent setup that points to the design kit
- engineers adding components to an existing product

Figma and the GOV.UK Prototype Kit are not supported (ADR-023). The site's get-started pages match the routes: Design a prototype, Build a product interface, Update a product interface.

### IDR-004 — Content principles for the kit
Status: ACCEPTED · Date: 23 September 2026 · Source: Draft IDR-016

**Decision.** Navigation labels fit on a single line. Icons are not used until genuinely needed. Where GOV.UK already provides guidance, the kit links to it rather than restating it.

**Rationale.** Single-line labels are easier to scan. Icons are often strong for the first item in a list and weak for the rest. The less guidance the kit writes, the less of it can become wrong.

**Consequences.** Agents need to follow links out to GOV.UK, so skills must be tested against linked content too.

---

## Layout and navigation

### IDR-005 — Horizontal layout option
Status: ACCEPTED · Date: August 2026 · Source: Draft IDR-009

**Decision.** When linear navigation complicates the view and pushes content below the fold, use the side-navigation variant of the service navigation, or the two-pane layouts used in our products.

**Rationale.** A repeated pain point, so it should be a pattern rather than re-solved per product:
- In Minute, the header, phase banner, service navigation, breadcrumb, title and toolbar pushed the main content below the fold; some users did not know they could scroll to actions.
- In Education, teachers needed context alongside tasks, which forced a two-pane view.
- In Extract, the planning document, map actions and up to 100 TPOs needed a horizontal layout.

**Consequences.** A linear flow stays the default and may be the best option; switch only where needed. The simplicity principle should be stated in the kit's principles.

### IDR-006 — Information density is solved per product through layout patterns
Status: ACCEPTED · Date: 2 October 2026 · Source: Draft ADR-028

**Decision.** Stock GOV.UK spacing stays the default. Where density causes a real problem in a product, it is solved as an answer to that pain point (ADR-003), using the horizontal layout (IDR-005) and product-specific navigation (IDR-002).

**Rationale.** Changing spacing for every brand would change a non-brand style, which ADR-003 does not allow. The evidence (Minute, Consult, Education) is product-specific.

**Consequences.** GOV.UK-branded products stay visually identical to stock GOV.UK. Vertical spacing in complex tables still needs a pattern, with Consult as the test case.

### IDR-007 — One thing per page in app-style products
Status: TO DECIDE · Raised: 24 August 2026, reopened 2 October 2026 · Source: Draft ADR-030

**Context.** One thing per page simplifies a flow for first-time users but loses context. In Extract, reviewing up to 100 TPOs one per page was unworkable. In Education, users needed lesson plans, conversation history and marking criteria together to answer questions.

**Suggested owner.** Design.

### IDR-008 — External public page and internal app structure
Status: ACCEPTED · Date: August 2026, scope confirmed October 2026 · Source: Draft IDR-012

**Decision.** Each product has a publicly accessible, static HTML sign-in page describing the app, with privacy policy, user guidance and accessibility pages. It uses the classic GOV.UK look, with the GDS header and footer, for every brand. This is a conscious exception to IDR-003. The app itself sits behind it.

**Rationale.** People without access can find out about the product and who to contact.

**Consequences.** The kit needs clear guidance, especially on the technical set-up.

---

## Components

### IDR-009 — Toggle: an accessible pattern with no disabled state
Status: ACCEPTED · Date: August 2026 · Source: merges Draft IDR-002 and Draft IDR-003

**Decision.** The toggle is built on Kitty Giraudel's accessible toggle pattern (2021), with the Intelligence Community Design System (ICDS) as the closest precedent. It has no disabled state.

**Rationale.** GOV.UK Frontend has no toggle, and building one from scratch would re-solve solved accessibility problems. ICDS serves internal tools and is WCAG 2.2 AA tested; Giraudel's pattern is the well-documented underlying implementation. Disabled controls do not say why an option is unavailable and are poorly served by assistive technology; GOV.UK guidance is to omit the control or show static text with an explanation.

**Consequences.** Attribution is owed, and accessibility claims must be re-tested, not assumed. Teams needing to show an unavailable option must omit the toggle or show static text plus explanation; the guidance needs to travel with the component.

### IDR-010 — Card prominence and interactivity are independent axes
Status: ACCEPTED · Date: August 2026 · Source: Draft IDR-005

**Decision.** The card varies on two independent axes: prominence (visual weight) and interactivity (whether the whole card is clickable).

**Rationale.** Teams need high-prominence static cards and low-prominence clickable ones. Two switches cover every combination without a new named variant each time.

**Consequences.** Every visual property belongs to one axis only. The full combination matrix must be tested.

### IDR-011 — Clickable cards fill on hover
Status: ACCEPTED · Date: August 2026 · Source: Draft IDR-006

**Decision.** Clickable cards are white at rest and fill with ink on hover, reversing the text out.

**Rationale.** A full fill shows the whole card is the target. A border change would clash with the prominence axis (IDR-010).

**Consequences.** Reversed text and focus-over-fill must pass contrast; focus-over-fill is untested. Touch and active states are undefined. Icons must reverse with the text.

### IDR-012 — Card link treatment
Status: ACCEPTED · Date: August 2026 · Source: Draft IDR-007

**Decision.** The heading link on a clickable card keeps its underline. Visited state is suppressed with `govuk-link--no-visited-state` in the markup.

**Rationale.** Relying on the border for interactivity would make it signal both axes (IDR-010). The stock modifier keeps the decision visible in markup and survives stripping at handover.

**Consequences.** Users cannot tell which cards they have visited: fine for navigation into an app, wrong for links to content. The guidance must travel with the component. Whether Layer 2's dotted visited underline applies here is undecided.

**To check.** Whether "Layer 2" still means anything now the old brand categories have gone.

### IDR-013 — Card icons are introduced in markup
Status: ACCEPTED · Date: August 2026 · Source: Draft IDR-008

**Decision.** The card icon is an optional slot filled with inline SVG in the markup.

**Rationale.** Inline SVG inherits currentColor, so it reverses on hover without extra CSS, and the card does not become an icon system by accident.

**Consequences.** Each team supplies its own SVG, so icons will vary until a kit icon set exists. Accessible naming or hiding sits with the consuming team.

### IDR-014 — Subtle variants of input components
Status: ACCEPTED · Date: August 2026, condition added October 2026 · Source: Draft IDR-010

**Decision.** Input components have subtle variants, built from existing GOV.UK styles (ADR-003), for actions to be found when needed rather than not to be missed.

**Rationale.** GOV.UK was designed for infrequent forms where nothing should be missed. Our apps are used repeatedly, with actions not needed on every visit, such as Minute's "change data retention" setting.

**Consequences.** The site must explain when to use the subtle versions.

### IDR-015 — Tertiary button built from existing styles
Status: ACCEPTED · Date: 7 September 2026 · Source: Draft IDR-014

**Decision.** Where a quieter action is needed, use a smaller, subtler tertiary button built from existing GOV.UK styles, rather than restyling the primary and secondary buttons.

**Rationale.** It extends rather than changes GOV.UK (ADR-003), and fits inside control bars and editors where a full button is too loud.

**Consequences.** A tertiary button sits visually close to tags, so the "tag looks like a button" problem still needs solving. Contrast has not been tested.

---

## Contribution and maintenance

### ADR-025 — We'll assume that the Design Kit will not have a dedicated team
Status: ACCEPTED · Published on the site · Date: 29 September 2026, merged 6 October 2026 · Source: merges SITE-7 and DS-013

**Summary.** The Design Kit will not have a dedicated team. Supporting, maintaining and contributing to it is shared across teams, through a Slack channel for advice and contribution, a pull request system, and contribution guides that help people get as far as they can without help. ADR-026 holds the detail.

### ADR-026 — Federated, high-trust contribution model
Status: ACCEPTED · Date: 7 September 2026, updated 2 October 2026 · Source: Draft ADR-021

**Decision.** Anyone can contribute.
- Check the kit and use what exists.
- If something is new and viable (for example, needed by two or more teams), raise a pull request to the component-library repo, using its template. If unsure, build it locally and share it in #iai-design-kit.
- Post a short heads-up in #iai-design-kit before raising a pull request. This is a sense check, not a sign-off.
- Pull requests are reviewed asynchronously for maintainability, accessibility and design; all three must approve. One person can cover more than one.
- Disputes go to the Head of Profession.
- A small part-time core team merges, releases and announces contributions, and can take over rework.
- Contributors use their own version until the kit version is published.
- Rejected components are recorded with the reason.
- Every 2 weeks, product repos are checked for local components worth adding.
- Every quarter, a named design person and frontend person spend time on kit debt, including promoting experimental components to standard (ADR-006).

**Rationale.** Trades process certainty for delivery speed, and gatekeeping for agency. Pull requests keep code, design and accessibility comments in one place. The model can be tightened if quality problems appear.

**Consequences.** Errors are harder to undo in a shared kit, so guides and accessibility standards must be clear. People less familiar with Git get pairing and training.

**Open.** Who is in the core team. Named reviewers for each perspective. The review deadline. Who writes the decision record entry for an accepted contribution. Graduation criteria for local components.

---

## Still to decide or confirm

| Item | Status | Suggested owner |
|---|---|---|
| IDR-007 — One thing per page in app-style products | To decide | Design |
| ADR-011 — Does the frontend package bundle GOV.UK Frontend? | To decide | Component library engineers |
| ADR-014 — Which frameworks the component library supports | To decide | Component library engineers |
| ADR-015 — Are i.AI projects built in Astro? | To confirm | Engineering |
| ADR-008 — Does the copy-and-paste HTML route still apply? | To confirm | Engineering |
| ADR-004 — Pin GOV.UK Frontend at a minimum of 6.5.0, or allow any v6? | Open | Component library engineers |
| ADR-017 — Which class prefix i.AI additions use | To decide | Component library engineers |
| ADR-006 — Date standard and experimental statuses were agreed | To confirm | Design |
| IDR-012 — Whether "Layer 2" still means anything | To check | Design |

## Fixes needed in the repos

| Repo | File or page | Change | Because of |
|---|---|---|---|
| design-system | decisions/corporate-brand-not-applied-to-products | Mark superseded by the site's branding decision | IDR-001 |
| design-system | decisions/branding-determined-by-audience | Mark superseded by the site's branding decision | IDR-001 |
| design-system | decisions/brand-is-header-font-colour-logo | Add service navigation and footer; make the list closed | IDR-002 |
| design-system | DS-004 to DS-007 decision files | Note they are merged into "Start with GOV.UK" and "Extend GOV.UK only where needed" | ADR-002, ADR-003 |
| design-system | DS-013 decision file | Note it is merged into "We'll assume that the Design Kit will not have a dedicated team" | ADR-025 |
| design-system | decisions/publish-guidance-on-design-kit-website | Reflect that the site carries seven decisions and the wiki indexes the rest | ADR-001 |
| design-system | components/button/index.mdx | decisionRecord links to /decisions-record/buttons, deleted on 9 September | ADR-001 |
| design-system | get-started/contribute-to-the-design-kit.mdx | PR template asks for "a provenance tag and status": ask for status only | ADR-006 |
| design-system | get-started/contribute-to-the-design-kit.mdx | Description says "How the kit forum decides…" | ADR-026 |
| design-system | get-started/maintain-the-design-kit.mdx | Replace "[X working days]" with the agreed review deadline | ADR-026 |
| design-system | get-started/maintain-the-design-kit.mdx | Name the core team and quarterly debt owners | ADR-026 |
| design-system | decisions/target-three-workflows | Call them routes; reword route 3; "Claude skill/setup" → agent skill/setup; Figma not supported | ADR-024, ADR-023, ADR-022 |
| component-library | 0011-accessibility-tests.md | "WCAG 2.0" → "WCAG 2.2 AA"; heading "10." → "11." | ADR-018 |
| component-library | CONTRIBUTING.md | "WCAG 2.0 criteria" → "WCAG 2.2 AA" | ADR-018 |

## Number map

IDs were reassigned on 6 October 2026. This maps every ID from the 2 October record to where the decision is now.

| Old ID | Source ID | Now |
|---|---|---|
| IDR-001 | SITE-1 | IDR-001 |
| IDR-002 | DS-001 | Removed, superseded by IDR-001 |
| IDR-003 | DS-002 | Removed, superseded by IDR-001 |
| ADR-001 | SITE-2 | Merged into ADR-002 |
| ADR-002 | SITE-3 | Merged into ADR-003 |
| ADR-003 | SITE-4 | Merged into ADR-020 |
| ADR-004 | SITE-5 | ADR-023 |
| ADR-005 | SITE-6 | ADR-013 |
| ADR-006 | Draft ADR-011 | Removed, superseded by ADR-013 and CL-0005 |
| ADR-007 | SITE-7 | Merged into ADR-025 |
| IDR-004 | Draft ADR-018 | IDR-003 |
| IDR-005 | Draft ADR-019 | Merged into IDR-002 |
| IDR-006 | Draft ADR-027 | Superseded by IDR-002 |
| IDR-007 | DS-003 | Superseded by IDR-002 |
| ADR-008 | Draft ADR-025 | Merged into ADR-003 |
| ADR-009 | DS-005 | Merged into ADR-002 |
| ADR-010 | DS-004 | Merged into ADR-002 |
| ADR-011 | DS-006 | Merged into ADR-003 |
| ADR-012 | Draft ADR-006 | Merged into ADR-003 |
| ADR-013 | DS-007 | Merged into ADR-003 |
| ADR-014 | Draft ADR-001 | Merged into ADR-003 |
| ADR-015 | Draft ADR-002 | Merged into ADR-003 |
| ADR-016 | Draft ADR-007 | Merged into ADR-003 |
| ADR-017 | Draft ADR-008 | ADR-004 |
| ADR-018 | Draft ADR-004 | ADR-005 |
| ADR-019 | Draft ADR-029 | ADR-006 |
| ADR-020 | Draft ADR-005 | Removed, superseded by ADR-006 |
| ADR-021 | Draft ADR-013 | Removed |
| ADR-022 | DS-008 | ADR-007 |
| ADR-023 | Draft ADR-020 | Removed, superseded by ADR-007, CL-0002, CL-0003 and CL-0005 |
| ADR-024 | Draft ADR-031 | ADR-011 |
| ADR-025 | Draft ADR-012 | ADR-010 |
| ADR-026 | DS-009 | ADR-009 |
| ADR-027 | CL-0002 | CL-0002 (component-library repo) |
| ADR-028 | Draft ADR-032 | ADR-014 |
| ADR-029 | Draft ADR-033 | ADR-015 |
| ADR-030 | DS-010 | ADR-012 |
| ADR-031 | CL-0003 | CL-0003 (component-library repo) |
| ADR-032 | Draft ADR-015 | Removed, superseded by ADR-012 and ADR-013 |
| ADR-033 | Draft ADR-010 | ADR-008 |
| ADR-034 | Draft ADR-016 | ADR-016 |
| ADR-035 | CL-0001 | CL-0001 (component-library repo) |
| ADR-036 | CL-0004 | CL-0004 (component-library repo) |
| ADR-037 | CL-0005 | CL-0005 (component-library repo) |
| ADR-038 | CL-0006 | CL-0006 (component-library repo) |
| ADR-039 | CL-0007 | CL-0007 (component-library repo) |
| ADR-040 | CL-0008 | CL-0008 (component-library repo) |
| ADR-041 | CL-0009 | CL-0009 (component-library repo) |
| ADR-042 | CL-0010 | CL-0010 (component-library repo) |
| ADR-043 | CL-0011 | CL-0011 (component-library repo) |
| ADR-044 | Draft ADR-034 | ADR-017 |
| ADR-045 | Draft ADR-035 | ADR-018 |
| ADR-046 | Draft ADR-017 | ADR-021 |
| ADR-047 | Draft ADR-023 | ADR-019 |
| ADR-048 | Draft ADR-024 | ADR-022 |
| ADR-049 | Draft IDR-001 | Removed |
| ADR-050 | DS-012 | ADR-024 |
| ADR-051 | Draft IDR-015 | Removed, superseded by ADR-024 |
| ADR-052 | Draft IDR-004 | Removed, superseded by ADR-024 |
| IDR-008 | Draft IDR-016 | IDR-004 |
| IDR-009 | Draft ADR-028 | IDR-006 |
| IDR-010 | Draft ADR-003 | Removed, superseded by IDR-006 |
| IDR-011 | Draft ADR-030 | IDR-007 |
| IDR-012 | Draft IDR-009 | IDR-005 |
| IDR-013 | Draft IDR-012 | IDR-008 |
| IDR-014 | Draft IDR-013 | Merged into IDR-002 |
| IDR-015 | Draft IDR-002 | Merged into IDR-009 |
| IDR-016 | Draft IDR-003 | Merged into IDR-009 |
| IDR-017 | Draft IDR-005 | IDR-010 |
| IDR-018 | Draft IDR-006 | IDR-011 |
| IDR-019 | Draft IDR-007 | IDR-012 |
| IDR-020 | Draft IDR-008 | IDR-013 |
| IDR-021 | Draft IDR-010 | IDR-014 |
| IDR-022 | Draft IDR-014 | IDR-015 |
| IDR-023 | Draft IDR-011 | Removed, superseded by IDR-015 |
| ADR-053 | Draft ADR-021 | ADR-026 |
| ADR-054 | DS-013 | Merged into ADR-025 |
| ADR-055 | Draft ADR-036 | Removed |
| ADR-056 | Draft ADR-037 | Removed |
| ADR-057 | Draft ADR-026 | ADR-001 |
| ADR-058 | Draft ADR-022 | Removed, superseded by ADR-001 |
| ADR-059 | DS-011 | Removed |
| ADR-060 | Draft ADR-014 | Merged into ADR-020 |
