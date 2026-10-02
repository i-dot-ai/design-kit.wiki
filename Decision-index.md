## Summary

| ID | Decision | Status | Source ID |
|---|---|---|---|
| [IDR-001](#idr-001--well-brand-products-according-to-the-needs-of-their-users) | We'll brand products according to the needs of their users | ACCEPTED | SITE-1 |
| [IDR-002](#idr-002--the-iai-brand-is-a-corporate-brand-and-is-not-applied-to-product-interfaces) | The i.AI brand is a corporate brand and is not applied to product interfaces | SUPERSEDED by IDR-001 | DS-001 |
| [IDR-003](#idr-003--products-are-branded-either-govuk-or-a-government-department) | Products are branded either GOV.UK or a government department | SUPERSEDED by IDR-001 | DS-002 |
| [ADR-001](#adr-001--well-use-an-adapted-version-of-the-govuk-design-system) | We'll use an adapted version of the GOV.UK Design System | ACCEPTED | SITE-2 |
| [ADR-002](#adr-002--well-only-extend-the-govuk-design-system-where-necessary) | We'll only extend the GOV.UK Design System where necessary | ACCEPTED | SITE-3 |
| [ADR-003](#adr-003--well-optimise-the-design-kit-for-use-by-ai-agents-as-well-as-humans) | We'll optimise the Design Kit for use by AI agents as well as humans | ACCEPTED | SITE-4 |
| [ADR-004](#adr-004--well-optimise-the-design-kit-for-designing-in-code-not-figma) | We'll optimise the Design Kit for designing in code, not Figma | ACCEPTED | SITE-5 |
| [ADR-005](#adr-005--well-provide-lightweight-framework-wrappers-around-plain-html) | We'll provide lightweight framework wrappers around plain HTML ⚠ | ACCEPTED | SITE-6 |
| [ADR-006](#adr-006--component-library-architecture-web-components-with-a-react-wrapper) | Component library architecture: Web Components with a React wrapper | SUPERSEDED by ADR-005 and ADR-037 | Draft ADR-011 |
| [ADR-007](#adr-007--well-assume-that-the-design-kit-will-not-have-a-dedicated-team) | We'll assume that the Design Kit will not have a dedicated team | ACCEPTED | SITE-7 |
| [IDR-004](#idr-004--three-brands-how-each-brand-looks) | Three brands: how each brand looks | ACCEPTED | Draft ADR-018 |
| [IDR-005](#idr-005--typeface-by-brand) | Typeface by brand | ACCEPTED | Draft ADR-019 |
| [IDR-006](#idr-006--brand-is-the-product-name-header-footer-typeface-brand-colour-and-logo) | Brand is the product name, header, footer, typeface, brand colour and logo | ACCEPTED | Draft ADR-027 |
| [IDR-007](#idr-007--brand-is-the-product-name-header-font-brand-colour-and-logo) | Brand is the product name, header, font, brand colour and logo | ACCEPTED, amended by IDR-006 | DS-003 |
| [ADR-008](#adr-008--extend-govuk-by-adding-built-from-what-already-exists) | Extend GOV.UK by adding, built from what already exists | ACCEPTED | Draft ADR-025 |
| [ADR-009](#adr-009--we-will-adapt-govuk-frontend-to-meet-our-needs) | We will adapt GOV.UK Frontend to meet our needs | ACCEPTED | DS-005 |
| [ADR-010](#adr-010--we-will-use-govuk-frontend-as-our-basis) | We will use GOV.UK Frontend as our basis | ACCEPTED | DS-004 |
| [ADR-011](#adr-011--we-will-document-where-we-have-departed-from-govuk-frontend-and-why) | We will document where we have departed from GOV.UK Frontend and why | ACCEPTED | DS-006 |
| [ADR-012](#adr-012--deviations-recorded-against-fixed-minimum-fields) | Deviations recorded against fixed minimum fields | ACCEPTED | Draft ADR-006 |
| [ADR-013](#adr-013--we-will-record-deviations-as-answers-to-pain-points-rather-than-starting-places-for-products) | We will record deviations as answers to pain points rather than starting places for products | ACCEPTED | DS-007 |
| [ADR-014](#adr-014--all-adapted-components-are-easily-reversible-to-gds) | All adapted components are easily reversible to GDS | ACCEPTED | Draft ADR-001 |
| [ADR-015](#adr-015--bespoke-components-will-remain-in-any-conversion-to-full-gds) | Bespoke components will remain in any conversion to full GDS | ACCEPTED | Draft ADR-002 |
| [ADR-016](#adr-016--new-components-will-be-standalone-as-part-of-the-iai-kit) | New components will be standalone as part of the i.AI kit | ACCEPTED | Draft ADR-007 |
| [ADR-017](#adr-017--target-govuk-frontend-v650) | Target GOV.UK Frontend v6.5.0 | ACCEPTED | Draft ADR-008 |
| [ADR-018](#adr-018--theme-with-tokens-css-variables-not-hardcoded-values) | Theme with tokens (CSS variables), not hardcoded values | ACCEPTED | Draft ADR-004 |
| [ADR-019](#adr-019--components-are-standard-or-experimental) | Components are standard or experimental | ACCEPTED | Draft ADR-029 |
| [ADR-020](#adr-020--every-component-carries-a-provenance-tag) | Every component carries a provenance tag | SUPERSEDED by ADR-019 | Draft ADR-005 |
| [ADR-021](#adr-021--the-kit-site-declares-what-is-canonical-and-what-is-derived) | The kit site declares what is canonical and what is derived | ACCEPTED | Draft ADR-013 |
| [ADR-022](#adr-022--we-will-develop-our-own-component-library-based-on-govuk-frontend) | We will develop our own component library based on GOV.UK Frontend | ACCEPTED | DS-008 |
| [ADR-023](#adr-023--component-library-ships-as-an-npm-package) | Component library ships as an npm package | SUPERSEDED | Draft ADR-020 |
| [ADR-024](#adr-024--does-the-frontend-package-bundle-govuk-frontend-or-hold-only-the-iai-extensions) | Does the frontend package bundle GOV.UK Frontend, or hold only the i.AI extensions? | TO DECIDE | Draft ADR-031 |
| [ADR-025](#adr-025--combine-govuk-and-iai-css-and-js-into-individual-files) | Combine GOV.UK and i.AI CSS and JS into individual files ⚠ | ACCEPTED in the draft; in question (ADR-024) | Draft ADR-012 |
| [ADR-026](#adr-026--we-will-hold-single-css-and-js-files-that-work-with-html-as-a-basis-of-the-component-library) | We will hold single CSS and JS files that work with HTML as a basis of the component library ⚠ | ACCEPTED | DS-009 |
| [ADR-027](#adr-027--one-npm-package-for-central-css-and-js) | One npm package for central CSS and JS ⚠ | ACCEPTED | CL-0002 |
| [ADR-028](#adr-028--which-frameworks-does-the-component-library-support) | Which frameworks does the component library support? | TO DECIDE | Draft ADR-032 |
| [ADR-029](#adr-029--are-iai-projects-built-in-astro) | Are i.AI projects built in Astro? | TO CONFIRM | Draft ADR-033 |
| [ADR-030](#adr-030--lightweight-framework-specific-wrappers) | Lightweight framework-specific wrappers ⚠ | ACCEPTED | DS-010 |
| [ADR-031](#adr-031--light-framework-packages) | Light framework packages ⚠ | ACCEPTED | CL-0003 |
| [ADR-032](#adr-032--component-library-react-is-the-first-framework-to-support-svelte-later) | Component library: React is the first framework to support, Svelte later | SUPERSEDED | Draft ADR-015 |
| [ADR-033](#adr-033--component-library-to-start-with-html) | Component library to start with HTML ⚠ | ACCEPTED | Draft ADR-010 |
| [ADR-034](#adr-034--component-library-import-structure) | Component library: import structure | ACCEPTED | Draft ADR-016 |
| [ADR-035](#adr-035--record-architecture-decisions) | Record architecture decisions | ACCEPTED | CL-0001 |
| [ADR-036](#adr-036--gallery-folder-for-working-in-and-testing-components) | Gallery folder for working in and testing components ⚠ | ACCEPTED | CL-0004 |
| [ADR-037](#adr-037--test-driven-agent-assisted-authoring) | Test driven, agent assisted authoring ⚠ | ACCEPTED | CL-0005 |
| [ADR-038](#adr-038--match-govuk-tests) | Match GOV.UK tests | ACCEPTED | CL-0006 |
| [ADR-039](#adr-039--iai-variant-tests) | i.AI variant tests ⚠ | ACCEPTED | CL-0007 |
| [ADR-040](#adr-040--match-expected-html-tests-for-new-components) | Match expected HTML tests for new components | ACCEPTED | CL-0008 |
| [ADR-041](#adr-041--behavioural-playwright-tests-for-new-components) | Behavioural Playwright tests for new components | ACCEPTED | CL-0009 |
| [ADR-042](#adr-042--visual-regression-tests) | Visual regression tests | ACCEPTED | CL-0010 |
| [ADR-043](#adr-043--accessibility-tests) | Accessibility tests | ACCEPTED | CL-0011 |
| [ADR-044](#adr-044--which-class-prefix-do-iai-additions-use) | Which class prefix do i.AI additions use? | TO DECIDE | Draft ADR-034 |
| [ADR-045](#adr-045--components-meet-wcag-22-aa) | Components meet WCAG 2.2 AA | ACCEPTED | Draft ADR-035 |
| [ADR-046](#adr-046--agents-read-github-directly-no-mcp-for-now) | Agents read GitHub directly; no MCP for now | ACCEPTED | Draft ADR-017 |
| [ADR-047](#adr-047--the-kit-is-called-the-iai-design-kit) | The kit is called the i.AI Design Kit | ACCEPTED | Draft ADR-023 |
| [ADR-048](#adr-048--multiple-routes-into-the-kit-never-ai-only) | Multiple routes into the kit, never AI-only | ACCEPTED | Draft ADR-024 |
| [ADR-049](#adr-049--design-to-build-follows-a-six-step-workflow) | Design-to-build follows a six-step workflow | ACCEPTED | Draft IDR-001 |
| [ADR-050](#adr-050--we-will-target-the-three-routes-used-in-iai) | We will target the three routes used in i.AI | ACCEPTED | DS-012 |
| [ADR-051](#adr-051--design-to-build-workflows-and-the-three-routes-the-kit-serves) | Design-to-build workflows and the three routes the kit serves | SUPERSEDED by ADR-050 | Draft IDR-015 |
| [ADR-052](#adr-052--all-three-design-to-build-workflows-are-formally-supported) | All three design-to-build workflows are formally supported | SUPERSEDED by ADR-050 | Draft IDR-004 |
| [IDR-008](#idr-008--content-principles-for-the-kit) | Content principles for the kit | ACCEPTED | Draft IDR-016 |
| [IDR-009](#idr-009--information-density-is-solved-per-product-through-layout-patterns) | Information density is solved per product through layout patterns | ACCEPTED | Draft ADR-028 |
| [IDR-010](#idr-010--tighter-spacing-and-higher-information-density) | Tighter spacing and higher information density | SUPERSEDED by IDR-009 | Draft ADR-003 |
| [IDR-011](#idr-011--one-thing-per-page-in-app-style-products) | One thing per page in app-style products | TO DECIDE | Draft ADR-030 |
| [IDR-012](#idr-012--horizontal-layout-option) | Horizontal layout option | ACCEPTED | Draft IDR-009 |
| [IDR-013](#idr-013--external-public-page-and-internal-app-structure) | External public page and internal app structure | ACCEPTED | Draft IDR-012 |
| [IDR-014](#idr-014--navigation-below-the-header-is-tailored-to-each-product) | Navigation below the header is tailored to each product | ACCEPTED | Draft IDR-013 |
| [IDR-015](#idr-015--toggle-omits-disabled-states) | Toggle omits disabled states | ACCEPTED | Draft IDR-002 |
| [IDR-016](#idr-016--toggle-built-on-an-accessible-pattern-with-a-precedent) | Toggle built on an accessible pattern with a precedent | ACCEPTED | Draft IDR-003 |
| [IDR-017](#idr-017--card-prominence-and-interactivity-are-independent-axes) | Card prominence and interactivity are independent axes | ACCEPTED | Draft IDR-005 |
| [IDR-018](#idr-018--clickable-cards-fill-on-hover) | Clickable cards fill on hover | ACCEPTED | Draft IDR-006 |
| [IDR-019](#idr-019--card-link-treatment) | Card link treatment | ACCEPTED | Draft IDR-007 |
| [IDR-020](#idr-020--card-icons-are-introduced-in-markup) | Card icons are introduced in markup | ACCEPTED | Draft IDR-008 |
| [IDR-021](#idr-021--adapted-components-subtle-variants) | Adapted components: subtle variants | ACCEPTED | Draft IDR-010 |
| [IDR-022](#idr-022--tertiary-button-built-from-existing-styles) | Tertiary button built from existing styles | ACCEPTED | Draft IDR-014 |
| [IDR-023](#idr-023--adapted-components-buttons) | Adapted components: buttons | SUPERSEDED by IDR-022 | Draft IDR-011 |
| [ADR-053](#adr-053--federated-high-trust-contribution-model) | Federated, high-trust contribution model | ACCEPTED | Draft ADR-021 |
| [ADR-054](#adr-054--we-will-design-a-maintenance-model-that-does-not-require-a-dedicated-team) | We will design a maintenance model that does not require a dedicated team | ACCEPTED | DS-013 |
| [ADR-055](#adr-055--current-decisions-are-accepted-as-of-2-october-2026) | Current decisions are accepted as of 2 October 2026 | ACCEPTED | Draft ADR-036 |
| [ADR-056](#adr-056--one-numbering-scheme-for-all-decisions) | One numbering scheme for all decisions | ACCEPTED | Draft ADR-037 |
| [ADR-057](#adr-057--the-site-carries-product-team-decisions-the-wiki-indexes-all-decisions) | The site carries product-team decisions; the wiki indexes all decisions | ACCEPTED | Draft ADR-026 |
| [ADR-058](#adr-058--decision-record-lives-in-the-repo-wiki) | Decision record lives in the repo wiki | SUPERSEDED by ADR-057 | Draft ADR-022 |
| [ADR-059](#adr-059--we-will-publish-all-guidance-and-rationale-on-the-design-kit-website) | We will publish all guidance and rationale on the design kit website | ACCEPTED, partly superseded by ADR-057 | DS-011 |
| [ADR-060](#adr-060--the-kit-is-written-once-for-both-human-and-agent-readers) | The kit is written once for both human and agent readers | ACCEPTED | Draft ADR-014 |

ADR is an architecture decision. IDR is an interaction design decision, including branding (see ADR-056).

A superseded decision sits directly below the decision that replaced it.

⚠ means one clause is pending a decision that is still to be made or confirmed.

---

## Decisions published on the design kit site

These are the seven main decisions that apply to i.AI product teams (ADR-057). They are published at `/principles/decision-record` on the site. The site page has no statuses or numbers; the SITE- numbers are used only in this wiki. Decisions they superseded sit directly after them and are not on the site.

### IDR-001 — We'll brand products according to the needs of their users
Status: ACCEPTED · Published on the site · Date: 29 September 2026 · Lives in: [design kit site, Principles → Decision record](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/principles/decision-record.mdx) · Source ID: SITE-1

**Summary.** Each product is branded according to the needs of its users. A product that is part of a public service on GOV.UK, or for use across the civil service, is branded GOV.UK. A product for internal use in a department is branded as that department. Internal i.AI products, early experiments from i.AI, and sites that promote i.AI as an organisation can be branded i.AI.

**Related.** IDR-002, IDR-003, IDR-007, IDR-004.

**Wiki note.** Supersedes IDR-002 and IDR-003 (resolved 2 October 2026). IDR-004 sets how each brand looks.

### IDR-002 — The i.AI brand is a corporate brand and is not applied to product interfaces
Status: SUPERSEDED by IDR-001 · Date: 4 September 2026 · Lives in: [design-system repo](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/decisions/corporate-brand-not-applied-to-products/index.mdx) · Source ID: DS-001

**Summary.** The i.AI brand is our corporate brand, designed to present i.AI as a modern place to work. Products aim to be easy to use, accessible and trustworthy, so the i.AI brand is not used on the products we build.

**Wiki note.** Superseded by IDR-001, which allows i.AI-branded products, and by IDR-004, which uses selected elements of the corporate brand. The repo file still says "proposal" and needs updating.

### IDR-003 — Products are branded either GOV.UK or a government department
Status: SUPERSEDED by IDR-001 · Date: 4 September 2026 · Lives in: [design-system repo](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/decisions/branding-determined-by-audience/index.mdx) · Source ID: DS-002

**Summary.** Two brands, chosen by audience: a government department for products for one department's use (i.AI counts as a department, using the generic header), or GOV.UK for the general public or use across the public sector. The department brand is the default; experimental products start there and can switch later.

**Wiki note.** Superseded by IDR-001, which adds i.AI as a third brand and gives early experiments the i.AI brand. The repo file still says "proposal" and needs updating.

**History.** First titled "Product branding is determined by audience"; retitled on 15 September 2026, when "can switch to GOV.UK later" became "can switch to a different department or GOV.UK later".

### ADR-001 — We'll use an adapted version of the GOV.UK Design System
Status: ACCEPTED · Published on the site · Date: 29 September 2026 · Lives in: [design kit site, Principles → Decision record](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/principles/decision-record.mdx) · Source ID: SITE-2

**Summary.** We use an adapted version of the GOV.UK Design System, adding the styles, components and patterns we need to build and brand our products. Some products must be branded GOV.UK, so using the GOV.UK Design System everywhere is simpler.

**Related.** ADR-010, ADR-009, ADR-002.

### ADR-002 — We'll only extend the GOV.UK Design System where necessary
Status: ACCEPTED · Published on the site · Date: 29 September 2026 · Lives in: [design kit site, Principles → Decision record](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/principles/decision-record.mdx) · Source ID: SITE-3

**Summary.** We only add things to the Design Kit if they meet a currently unmet need. New components and patterns are built from existing styles. Existing styles are not changed unless they form part of a brand.

**Related.** ADR-008, IDR-006, ADR-011, ADR-013, IDR-021, IDR-022.

**Wiki note.** ADR-008 holds the detail of how the kit extends GOV.UK. IDR-010's spacing change for every brand conflicted with this decision and was superseded by IDR-009 (resolved 2 October 2026).

### ADR-003 — We'll optimise the Design Kit for use by AI agents as well as humans
Status: ACCEPTED · Published on the site · Date: 29 September 2026 · Lives in: [design kit site, Principles → Decision record](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/principles/decision-record.mdx) · Source ID: SITE-4

**Summary.** The Design Kit is optimised for use by both humans and AI agents. AI helps small teams design in code and helps developers do design, but we do not want to build too much reliance on AI into our workflows.

**Related.** ADR-060, ADR-046, ADR-048.

### ADR-004 — We'll optimise the Design Kit for designing in code, not Figma
Status: ACCEPTED · Published on the site · Date: 29 September 2026 · Lives in: [design kit site, Principles → Decision record](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/principles/decision-record.mdx) · Source ID: SITE-5

**Summary.** The Design Kit is optimised for working in code. Figma is not supported. Designing in code lets us build, test and iterate faster, and maintaining a Figma version would need more resources than we have.

**Related.** ADR-050, ADR-051, ADR-046.

**Wiki note.** The kit provides no Figma version and no Figma MCP (ADR-046). Teams may still use Figma for visual exploration; the kit does not support it. ADR-050's "not focusing on Figma for now" is firmer here (resolved 2 October 2026).

### ADR-005 — We'll provide lightweight framework wrappers around plain HTML
Status: ACCEPTED · Published on the site · Date: 29 September 2026 · Lives in: [design kit site, Principles → Decision record](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/principles/decision-record.mdx) · Source ID: SITE-6

**Summary.** Components are lightweight framework wrappers around plain HTML. Nunjucks versions were rejected because Nunjucks is not used in i.AI outside prototyping. Generating components in multiple frameworks was rejected as fragile. Supported frameworks: React, Svelte, Solid.js and Web Components.

**Related.** ADR-026, ADR-030, ADR-031, ADR-037, ADR-023.

> **Pending (ADR-028).** ADR-031 (18 September) also lists Astro, and the code has an Astro package but no Web Components package. This decision (29 September) lists Web Components and not Astro.

### ADR-006 — Component library architecture: Web Components with a React wrapper
Status: SUPERSEDED by ADR-005 and ADR-037 · Date: August 2026 · Source ID: Draft ADR-011

**Decision.** Central JS and CSS files. Core components are authored as either HTML or Web Components when functionality is required (e.g. linking a hint with an aria-describedby). Where HTML structure is required for accessibility, pure HTML elements will not be wrapped in web components. A React wrapper is built first, to satisfy immediate project needs (see ADR-032).

**Why a decision was needed.** We currently have projects in Nunjucks, HTML, React and Svelte. There is a desire amongst the frontend team to move away from React due to the heavy overhead it brings in when not needed. A framework-native library would either serve a minority of products or require parallel implementations. The authoring format determines how the kit is distributed, maintained and consumed, so it had to be settled before components are built for reuse.

**Options considered.** Framework-native React library only · HTML plus CSS with copy-in markup · Web Components as the authoring format, with per-framework wrappers · Parallel implementations per framework · Limiting people to only HTML components.

**Rationale.** By starting with HTML and using web components for any functionality, we have a single place to update if needed for version updates to GOV.UK or general updates. Wrappers into React, Svelte or Solid for example then only need to be basic wrappers to class names. Safari does not support customised built-in components so we cannot have web components for every component but will need HTML for things like Table. React is wrapped first because the products with live delivery needs during this sprint are React, not because React has priority in the architecture (see ADR-032).

**Consequences.** The React wrapper is the only wrapper that exists initially. Every non-React repo either consumes the raw custom element or waits for a wrapper. Server-rendered and static-site products need checking against custom element hydration and progressive enhancement before adoption — GOV.UK Frontend's own progressive enhancement model assumes markup that works without JavaScript, and a Web Component does not by default.

**Why it was superseded.** The Web Components core was never adopted. Components are lightweight framework wrappers around plain HTML (ADR-005), authored with AI assistance and checked by tests (ADR-037). Whether Web Components remain one of the wrappers is open in ADR-028.

### ADR-007 — We'll assume that the Design Kit will not have a dedicated team
Status: ACCEPTED · Published on the site · Date: 29 September 2026 · Lives in: [design kit site, Principles → Decision record](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/principles/decision-record.mdx) · Source ID: SITE-7

**Summary.** The Design Kit will not have a dedicated team. It is designed so that supporting, maintaining and contributing to it is shared across teams.

**Related.** ADR-054, ADR-053.

**Wiki note.** ADR-053 holds the detail of the contribution and maintenance model. The site's [Contribute to the Design Kit](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/get-started/contribute-to-the-design-kit.mdx) and [Maintain the Design Kit](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/get-started/maintain-the-design-kit.mdx) pages carry it as guidance.

---

## Branding

IDR-001 sets which brand a product carries. IDR-004 sets how each brand looks, and IDR-005 sets the typeface.

### IDR-004 — Three brands: how each brand looks
Status: ACCEPTED · Date: 4 and 23 September 2026, aligned with IDR-001 and IDR-006 on 2 October 2026 · Source ID: Draft ADR-018

**Context.** Products were placed on an implicit spectrum from close to GOV.UK to far from it, with no shared vocabulary. Experimental products carrying the GOV.UK brand create reputational risk.

**Decision.** Brand is the six elements set out in IDR-006: the product name, header, footer, typeface, brand colour and logo. Every product carries one of three brands, chosen by the needs of its users (IDR-001), not by its stage: a prototype of a GOV.UK product carries GOV.UK branding.
- **GOV.UK:** products that form part of a public service on GOV.UK, or are for use across the civil service. Blue header with the crown, GDS Transport (see IDR-005), green buttons, and everything else as standard.
- **i.AI:** internal i.AI products, early experiments from i.AI, and sites that promote i.AI as an organisation. Light header with the i.AI logo, Inter, and pink as the single brand colour (the closest pink in the GOV.UK palette). i.AI-branded products draw on selected elements of the i.AI corporate brand (logo, typeface and colour) and should feel part of the i.AI corporate brand family, without copying ai.gov.uk exactly.
- **Departmental:** products for internal use in a specific department. The GOV.UK generic header with the department's logo, black by default, recoloured to the department's colour if they ask.

All three brands run the same kit functionality. They differ by theme only.

**Options considered.** Everything looks like GOV.UK · A bespoke theme for each department · One flexible template where the header, logo and colour are swapped.

**Rationale.** GOV.UK's own guidance says the brand is carried by the header, typeface and header colour, and GOV.UK Frontend's generic header is designed to be customised in this way. One flexible template avoids building a frontend for every department. The i.AI logo works better on a light background.

**Consequences.** The header component shows three versions (GOV.UK, i.AI, departmental), with guidance on adapting the departmental one. Branding guidance helps people choose a brand first, then shows how to apply it. The kit site is i.AI-branded and is the live example of this decision. ai.gov.uk will look like the odd one out for now. Pink must pass the contrast gate wherever it is used. IDR-013's public page keeps the GDS header for every brand, which is a conscious exception for i.AI-branded products. Departments may reject a header-only change and ask for their own design system; this is a hypothesis to test on the first departmental product.

Using the logo, typeface and colour from the corporate brand is a conscious departure from IDR-002's reasoning that the corporate brand is for presenting i.AI as an organisation, not for products. Only these selected elements are used, not the full corporate brand.

**Open.** How users respond to pink; it previously had internal pushback. Whether i.AI products keep standard blue links and green buttons, given GOV.UK brand guidance on using blue outside GOV.UK. Who decides which brand a new product carries.

**History.** The principle that all brands share the same functionality and differ by theme only came from Draft ADR-009, which was removed from the draft. On 2 October 2026 the opening sentence, "In government, a brand is carried mainly by the header, the typeface and the primary colour, together with the logo", was replaced with a reference to IDR-006, and the scope of each brand was reworded to match IDR-001: the i.AI brand previously covered "experiments, and products for other audiences", and GOV.UK covered "products for the public or for civil servants".

### IDR-005 — Typeface by brand
Status: ACCEPTED · Date: 24 September 2026, refined October 2026 · Source ID: Draft ADR-019

**Context.** The typeface was previously unresolved. GDS Transport is built into GOV.UK Frontend but is licensed for use on GOV.UK only.

**Decision.**
- **i.AI-branded products** use Inter, with the font stack Inter, Helvetica, Arial.
- **GOV.UK-branded products on the GOV.UK domain** use GDS Transport through GOV.UK Frontend defaults, with no overrides and no other fallback such as SF Pro.
- **Products that are not on the GOV.UK domain** use GOV.UK Frontend's fallback stack (Helvetica, Arial).

**Options considered.** i.AI: Helvetica Neue (no download cost) · Inter (the corporate typeface). GOV.UK: GDS Transport everywhere · GDS Transport on the GOV.UK domain only.

**Rationale.** Inter improves the experience for every user and completes the three primary brand elements: typeface, colour and logo. Helvetica Neue's advantages (no download, closer metrics) benefit the team only occasionally. The small risk of text reflowing when a product switches brand was accepted, because brand switches will be rare.

**Consequences.** Inter adds a font download. Switching brand needs a layout check.

**Open.** Confirm the GDS Transport and crown licensing position for civil servant tools hosted outside a GOV.UK service domain. The typeface for departmental products.

### IDR-006 — Brand is the product name, header, footer, typeface, brand colour and logo
Status: ACCEPTED · Date: 2 October 2026 · Amends IDR-007 · Source ID: Draft ADR-027

**Context.** Three sources defined brand differently. IDR-007 listed the product name, header, font, brand colour and logo. IDR-004 said brand is carried "mainly" by the header, typeface and primary colour, with the logo. ADR-014 limited branding differences to the header, font and brand colour. Under ADR-002, existing styles can only change if they form part of a brand, so this list decides what each brand may restyle.

**Decision.** Brand is a closed list of six elements: the product name, the header, the footer, the typeface, the brand colour and the logo. Changing these is enough to move a product between the three brands (IDR-001, IDR-004). Nothing else counts as brand.

**Options considered.** IDR-007's list · IDR-004's list without the product name · An open list ("mainly") decided case by case · IDR-007's list with the footer added.

**Rationale.** A closed list makes ADR-002 checkable: a style change either touches one of these elements or it needs a case of its own. The footer carries brand marks just as the header does, so it changes with the brand.

**Consequences.**
- The footer component needs a version for each brand, as the header already does (IDR-004).
- IDR-013's public page keeps the GDS header and footer for every brand, which remains a conscious exception for i.AI-branded products.
- IDR-007 in the design-system repo needs the footer added.
- ADR-014 and IDR-004 now point to this list.

**Open.** Whether "brand colour" extends to links and buttons in i.AI-branded and departmental products (see IDR-004).

### IDR-007 — Brand is the product name, header, font, brand colour and logo
Status: ACCEPTED, amended by IDR-006 · Date: 4 September 2026 · Lives in: [design-system repo](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/decisions/brand-is-header-font-colour-logo/index.mdx) · Source ID: DS-003

**Summary.** Brand is the product name, header, font, brand colour and logo. Changing these is enough to move between brands, so all products can use GOV.UK Frontend. Cites the Service Manual's list of what a product outside GOV.UK must not do: identify as part of GOV.UK, use the crown or GOV.UK logotype, use GDS Transport, suggest it is an official government website if it is not, or use the GOV.UK brand colours.

**Wiki note.** IDR-006 adds the footer and makes the list closed. The repo file still says "proposal" and needs updating. Its context refers to two brands (IDR-003), which IDR-001 has superseded.

**History.** First drafted on 15 September 2026 as "Brand is the header, the font, the brand colour and the logo. Nothing else counts as brand." Revised the same day to add the product name and the Service Manual list.

---

## GOV.UK Frontend as the basis

### ADR-008 — Extend GOV.UK by adding, built from what already exists
Status: ACCEPTED · Date: 4 and 7 September 2026 · Detail behind ADR-002 · Source ID: Draft ADR-025

**Context.** "Does it look like it was always in GOV.UK?" is too subjective a test. Teams were solving the same pain points repeatedly.

**Decision.** Every product starts from the GOV.UK Design System: both GOV.UK Frontend and its guidance and principles. The kit extends it by adding, not by changing the baseline. Styles (colour, borders, typography) are the fixed base and are reused. New components are assembled from existing styles, and new patterns from existing components. Where a product departs from GOV.UK, the departure is recorded as the answer to a specific pain point (ADR-012). The kit site states this as three steps: use what exists; make something new only when you need to; consider contributing it back.

**Options considered.** Adapt GOV.UK freely per product · A subjective "looks like GOV.UK" test · A layered rule (styles → components → patterns).

**Rationale.** A layered rule replaces taste with something checkable and keeps the GOV.UK feel even where code changes are large. Building on GOV.UK makes i.AI a good citizen: we can share components and fixes with other departments, and take theirs.

**Consequences.** Brand-new styles should be rare and need a strong case. The kit becomes the central register of product deviations. Where a pattern has already been solved, the kit can point to that product before the pattern is formalised. How components move from products into the kit is set out in ADR-053.

**Wiki note.** ADR-002 publishes the same rule, with one stated exception: existing styles can change where they form part of a brand (IDR-006).

### ADR-009 — We will adapt GOV.UK Frontend to meet our needs
Status: ACCEPTED · Date: 4 September 2026 · Lives in: [design-system repo](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/decisions/adapt-govuk-frontend-to-our-needs/index.mdx) · Source ID: DS-005

**Summary.** GOV.UK Frontend was made for informational websites and critical forms used rarely by the public. Our products are apps that civil servants use repeatedly for complex tasks, so we will adapt and extend GOV.UK Frontend to meet their needs.

**Wiki note.** Consistent with ADR-001 and ADR-002: "adapt" means adding what products need, and changing existing styles only where they are part of a brand.

**History.** Replaced, together with ADR-010, the repo record "Adapt the GOV.UK Design System" (24 August 2026, deleted 15 September 2026). That record proposed adapting GOV.UK for three pain points: *one thing per page* (now IDR-011), the *linear vertical layout* (now IDR-012 and IDR-014), and *components designed to draw attention* (now IDR-021 and IDR-022). On 15 September its own context was rewritten from "Every i.AI product that has used the GOV.UK Design System has needed to adapt it" to the current "apps" framing.

### ADR-010 — We will use GOV.UK Frontend as our basis
Status: ACCEPTED · Date: 4 September 2026 · Lives in: [design-system repo](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/decisions/build-from-govuk-frontend-first/index.mdx) · Source ID: DS-004

**Summary.** We will use GOV.UK Frontend as our basis.

**Related.** ADR-014, ADR-017, ADR-038.

**History.** First drafted on 15 September 2026 as "We will build from the GOV.UK Frontend first", then retitled and expanded the same day. Together with ADR-009, it replaced the record "Adapt the GOV.UK Design System" of 24 August 2026 (see ADR-009).

### ADR-011 — We will document where we have departed from GOV.UK Frontend and why
Status: ACCEPTED · Date: 4 September 2026 · Lives in: [design-system repo](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/decisions/document-departures-from-govuk/index.mdx) · Source ID: DS-006

**Summary.** We will document where we have departed from GOV.UK Frontend and why.

**Related.** ADR-012 sets the fields each departure is recorded against. ADR-013.

**History.** Originally referred to "the GOV.UK Design System"; changed to "GOV.UK Frontend" on 15 September 2026.

### ADR-012 — Deviations recorded against fixed minimum fields
Status: ACCEPTED · Date: August 2026 · Source ID: Draft ADR-006

**Context.** Deviations recorded inconsistently cannot be aggregated, and aggregation is the entire point.

**Decision.** Every departure from an established GOV.UK pattern is recorded against four fixed fields:
- the GOV.UK pattern departed from
- what the product needed that the pattern did not provide
- what was built instead
- what would need to be true to promote it to a general pattern

**Options considered.** Free-text notes · Fixed fields · Fields plus a severity rating.

**Rationale.** Accumulated deviations are the evidence base for defining emerging AI design patterns later. Without a consistent shape, that future work starts from opinion. The fourth field is what makes the record forward-looking rather than an apology log.

**Consequences.** Discipline cost at the point of deviation, when the team is mid-build and least inclined to write things down. If the record is not kept, the deferred AI patterns phase loses its foundation.

**Related.** ADR-011, ADR-013.

### ADR-013 — We will record deviations as answers to pain points rather than starting places for products
Status: ACCEPTED · Date: 4 September 2026 · Lives in: [design-system repo](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/decisions/deviations-as-answers-to-pain-points/index.mdx) · Source ID: DS-007

**Summary.** Departures from GOV.UK Frontend are recorded as answers to pain points, not as starting places for products. For example, a product should not start with a two panel layout, but can use one if a linear flow is making the app less usable.

**Related.** ADR-011, ADR-012, IDR-012.

**History.** On 18 September 2026 the example changed from "a product should not start with a side navigation, but can use one if a page is becoming too crowded" to the two panel layout example above.

### ADR-014 — All adapted components are easily reversible to GDS
Status: ACCEPTED · Date: August 2026, clarified October 2026 · Source ID: Draft ADR-001

**Context.** Products must support three target states: standing alone as i.AI, handed over as a GOV.UK product, handed over for a department's own adaptation. Keeping all functionality built off GDS Frontend means moving between these states is technically easy and quick.

**Decision.** Build entirely off GDS Frontend. Keep branding differences limited to header, font and brand colour changes. Keep changes as small as possible. Removing any adapted CSS, i.e. deleting every extension class, returns valid stock GOV.UK markup with no further edits required.

**Options considered.** Fork GOV.UK Frontend · Wrap and layer, preserving markup and class names · Compose from primitives with a separate token layer.

**Rationale.** Forking is bad for handover and maintenance. Wrapping keeps standard markup and class names intact, so a receiving team can strip the layer without a migration project. The same token layer that lets us re-theme lets them re-theme back to standard — which is why this decision resolves theming and handover together.

**Consequences.** This is the governing principle. It constrains every component build: no markup changes, no class renames, no structural departures from stock. "No further edits" is the exacting part.

**Clarification October 2026.** This decision governs components. Page layout and navigation are patterns built from stock components and are outside its scope (see IDR-012 and IDR-014).

**Amendment 2 October 2026.** "Header, font and brand colour changes" now means the brand elements listed in IDR-006: product name, header, footer, typeface, brand colour and logo.

### ADR-015 — Bespoke components will remain in any conversion to full GDS
Status: ACCEPTED · Date: August 2026 · Source ID: Draft ADR-002

**Context.** Otherwise when products move from i.AI to full GOV.UK they will break. Stating it without the limit would be a false promise to receiving departments. This is already being followed in Extract with the map component.

**Decision.** Where GOV.UK Frontend defines no equivalent component (e.g. a chart component), if a product is moving from i.AI to full GOV.UK, the component will have to remain as is.

**Options considered.** Claim reversibility universally · State the floor explicitly · Restrict the set to components with GOV.UK equivalents.

**Rationale.** Restricting the set defeats the purpose — new and novel work is the point.

**Consequences.** A receiving department stripping the layer gets valid stock markup for As-is and Adapted components, and New components as they are. They inherit those or replace them. This should be stated in handover, not discovered. Current instances: toggle and card.

**Wiki note.** The As-is, Adapted and New tags were superseded by ADR-019 (standard or experimental). The principle stands; the toggle is now a standard component that has no GOV.UK equivalent.

### ADR-016 — New components will be standalone as part of the i.AI kit
Status: ACCEPTED · Date: August 2026 · Source ID: Draft ADR-007

**Context.** The proof of concept with the card component's original build took DfE Frontend as its base. Removing a dependency on a base design system changes the component's architectural character.

**Decision.** Where a new component is needed and found to have been built by another department, the styles and JS will be copied into our system rather than adding that department's design system as a dependency.

**Options considered.** Extend the initial design system's component · Build standalone component · Wait for a GOV.UK Frontend component.

**Rationale.** More dependencies means more tracking and maintenance required. Implementing changes to multiple base systems would complicate implementation.

**Consequences.** This eliminates reversibility by subtraction as an architectural guarantee for the card. There is no upstream layer to strip back to. A receiving department gets a component that is ours, not an adaptation from another design system. This is the clearest live instance of the floor described in ADR-015, and it is a genuine cost, not a technicality.

### ADR-017 — Target GOV.UK Frontend v6.5.0
Status: ACCEPTED · Date: August 2026 · Source ID: Draft ADR-008

**Context.** Extends specific class names and variables which are version-bound.

**Decision.** The kit targets GOV.UK Frontend v6, specifically v6.5.0, and will set up automated tests to highlight when to bump versions.

**Options considered.** Pin to a version · Support a range · Track latest.

**Rationale.** This keeps the benefit of exploiting the maintenance work that goes on with GOV.UK Frontend.

**Consequences.** Products on earlier versions may require some refactoring if upgrading to the i.AI design kit. Jonny to verify which version each of the eight repos is on. Until that is known, the adoption cost in the impact estimate is unevidenced. However, it is expected to be minimal.

**Related.** ADR-038 provides the automated version check.

**Open (2 October 2026).** Nothing enforces v6.5.0 yet. The component-library packages accept `govuk-frontend` 6 or later, and the kit site uses `^6.4.0`. Whether to pin a minimum of 6.5.0 or amend this decision to cover the v6 range has been left open.

---

## Theming and component status

### ADR-018 — Theme with tokens (CSS variables), not hardcoded values
Status: ACCEPTED · Date: August 2026 · Source ID: Draft ADR-004

**Context.** Themeability is only achievable if it is enforced from the first component. Retrofitting it means rebuilding everything.

**Decision.** All visual values live in design tokens and CSS variables. No component carries a hardcoded visual value. Do not update the original GOV.UK Frontend component variables.

**Options considered.** Tokens throughout · Tokens for colour only · Hardcode and refactor later.

**Rationale.** This is the architectural constraint that keeps the visual identity conversation open. If components carry no hardcoded values, identity decisions can be made later without rework, and nobody's decision has been pre-empted. Switching themes means only updating tokens.

We do not want to update the original GOV.UK Frontend components' variables, to avoid having to maintain them.

**Consequences.** Styles are global, components are local. Every component build must be checked against this or the guarantee erodes quietly, one hardcoded hex at a time.

Original GOV.UK Frontend uses the link-colour variable for a lot more than just link colours; we have to work within this when theming i.AI-branded products.

### ADR-019 — Components are standard or experimental
Status: ACCEPTED · Date to confirm · Supersedes ADR-020 · Source ID: Draft ADR-029

**Decision.** Every component in the kit is either standard or experimental.
- **Standard:** anything that exists in the GOV.UK Design System, and/or is a standard component in the real world but is not in the GOV.UK Design System (for example, the toggle). Standard components carry no label.
- **Experimental:** components we have created but are less confident in (for example, an AI confidence score). Experimental components are labelled.

**Options considered.** Three provenance tags: As-is, Adapted and New (ADR-020) · Two statuses: standard and experimental.

**Rationale.** The label tells people and agents where to take care. Whether a component came from GOV.UK matters less to a team than whether it is proven.

**Consequences.**
- There is no Adapted tag. Under ADR-002, GOV.UK components are only extended with added variants or brand values, so they are standard.
- The label describes confidence, not origin. ADR-015 (bespoke components remain when a product converts to full GOV.UK) and ADR-021 (provenance per artefact) relied on ADR-020's tags; handover guidance now needs another way to show which standard components have no GOV.UK equivalent, such as the toggle.
- ADR-053's open question on component statuses and provenance tags is partly answered: the statuses are standard and experimental.

**Open.** How a component moves from experimental to standard. How a receiving department tells which components have no GOV.UK equivalent (ADR-015).

### ADR-020 — Every component carries a provenance tag
Status: SUPERSEDED by ADR-019 · Date: August 2026 · Source ID: Draft ADR-005

**Context.** A receiving department needs to know, per component, what they are inheriting and what stripping the layer would leave.

**Decision.** Every component in the set carries one of three provenance tags:
- As-is — GOV.UK Frontend defines it, values unchanged
- Adapted — GOV.UK Frontend defines it, values changed
- New — GOV.UK Frontend does not define it

**Options considered.** No tagging · Binary GOV.UK / Not GOV.UK · Three routes.

**Rationale.** The binary version does not account for components with a variant class or purely visual updates but would work perfectly with no edits in full GOV.UK. Three routes also give the extension mechanism something to be tested against.

**Consequences.** Tags must be maintained as GOV.UK Frontend changes upstream. A component tagged New today becomes Adapted when GOV.UK ships an equivalent, and nothing currently watches for that.

**Why it was superseded.** The As-is, Adapted and New tags have been replaced by two statuses, standard and experimental (ADR-019). Date of the change to confirm.

### ADR-021 — The kit site declares what is canonical and what is derived
Status: ACCEPTED · Date: August 2026, updated October 2026 · Source ID: Draft ADR-013

**Context.** ADR-060 names the site as the source of truth. That claim is worthless unless a reader arriving at a copy can tell it is a copy. The kit will exist at once in a design tool, in a package across eight repos, in pasted markup, in generated agent views, and in prototypes. Each looks authoritative in isolation. People resolve this by asking someone; agents cannot, and will treat a stale vendored copy as current.

**Decision.** The kit site states on the site itself what is canonical, what is derived, and where each derived copy comes from. Provenance is published per artefact, not assumed.

**Options considered.** Rely on convention · A single statement of canonical status on the front page · Per-artefact provenance published on the site · Machine-verifiable version stamps embedded in distributed artefacts.

**Rationale.** Convention fails the moment someone outside the team encounters the kit, which is the handover case. A front-page statement does not help a reader who arrived at a component page or a vendored file. Per-artefact provenance answers the question where it arises. Version stamps are the stronger form and the target state, deferred only because they are a property of the distribution mechanism, which is not yet decided. This extends ADR-020: provenance tagging says what you inherit relative to GOV.UK Frontend; this says what you are looking at relative to the kit. (ADR-020 has since been superseded by ADR-019.)

**Consequences.** The site becomes the register of where the kit legitimately lives, and nothing currently keeps that register accurate. Publishing provenance makes drift visible — a repo that is behind is publicly behind. Copy-paste distribution becomes the weakest route, since pasted markup carries no provenance and cannot be traced.

**Update October 2026.** The distribution mechanism is now decided: an npm package (ADR-022). Version stamps can move from target state to implementation. While research is under way there are two sites: the GOV.UK Prototype Kit site on Heroku is a research prototype, not canonical, and is the reference for updating the live kit site.

---

## Component library

### ADR-022 — We will develop our own component library based on GOV.UK Frontend
Status: ACCEPTED · Date: 4 September 2026 · Lives in: [design-system repo](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/decisions/develop-own-component-library/index.mdx) · Source ID: DS-008

**Summary.** We will develop our own component library based on GOV.UK Frontend, published as an npm package for the languages used in i.AI and recommended by i.AI frontend engineers.

**History.** First drafted on 15 September 2026 as "published as an npm package"; "for the languages used in i.AI and recommended by i.AI frontend engineers" was added the same day.

### ADR-023 — Component library ships as an npm package
Status: SUPERSEDED · Date: 4–18 September 2026 · Now recorded in ADR-022, ADR-027, ADR-031 and ADR-037 · Source ID: Draft ADR-020

**Decision (as drafted).** The component library is distributed as a basic npm package. Components were first produced by a generator from a single HTML source (4 September). Those generated components are the basis of the package, but the generator is no longer used to build components.

**Why a decision was needed.** Web Components could not be the core, because Safari does not support customised built-in elements; this breaks elements like tables, which need strict parent-child structure. On 4 September a shadcn-style generator was adopted that output React, Svelte and Solid wrappers from one HTML source, which teams copied into their repos with npx. Copied code carries no provenance and drifts from the source (ADR-021).

**Options considered.** Web Components with framework wrappers (ADR-006) · Generator plus copying code into each repo · npm package.

**Rationale.** A package gives one versioned source that teams update from, rather than code that is copied into each repo and edited locally.

**Consequences.** Teams can no longer fix a component directly in their own repo; fixes go upstream through ADR-053. The distribution question left open in ADR-021 is now settled, so per-artefact version stamps can proceed.

**Why it is a history entry.** The repos record the same move in more detail. ADR-022 publishes the library as an npm package. ADR-027 and ADR-031 make it one central package plus one package per framework, not a single basic package. ADR-037 (18 September) records the generator being dropped because its syntax grew too complex, in favour of AI-assisted authoring backed by tests. ADR-005 (29 September) publishes the same reasoning. The date of the change is 18 September 2026. The claim that the generated components became the basis of the package is not in any repo source and is unconfirmed.

### ADR-024 — Does the frontend package bundle GOV.UK Frontend, or hold only the i.AI extensions?
Status: TO DECIDE · Raised: 2 October 2026 · Source ID: Draft ADR-031

**Context.** ADR-025 (August 2026) combined GOV.UK and i.AI CSS and JS into one file each. ADR-027 (18 September 2026) holds only the i.AI extensions, with govuk-frontend as a separate dependency. ADR-026 fits either. The code follows ADR-027: `component-library-frontend` and every framework package declare `govuk-frontend` as a peer dependency. The kit site's own build combines them in `frontend/src/styles/govuk.scss`, as ADR-025 describes.

**Options.** Extensions only, with govuk-frontend installed alongside (ADR-027; what the code does) · Extensions-only packages plus a prebuilt combined CSS/JS file for plain-HTML products with no build step · Bundle govuk-frontend into the frontend package (ADR-025).

**Trade-off.** Bundling gives a three-step setup, a fixed import order and a fixed GOV.UK version, but i.AI must update the bundle whenever GOV.UK Frontend changes. Extensions only lets teams take GOV.UK fixes directly, but they must import files in the right order and use a compatible version (ADR-017).

**Decision.** Not yet made. Suggested owner: the engineers maintaining the component library.

**Related.** ADR-017, ADR-025, ADR-027, ADR-026, ADR-005.

### ADR-025 — Combine GOV.UK and i.AI CSS and JS into individual files
Status: ACCEPTED in the draft; in question (ADR-024) · Date: August 2026 · Source ID: Draft ADR-012

**Decision.** Combine the GOV.UK and the i.AI CSS and JS into respective single files.

**Options considered.** Keep as separate files.

**Rationale.** This simplifies the installation process from 4 steps to 3 and removes a point of failure where the style sheets are not imported in the right order. Also avoids mismatch of GOV.UK version which has been updated before we get a fix to i.AI extensions.

**Consequences.** We are in charge of updating the i.AI CSS and JS when the GOV.UK version is updated.

> **Pending (ADR-024).** ADR-027 and the component-library code hold only the extensions. The kit site's own build still combines them.

### ADR-026 — We will hold single CSS and JS files that work with HTML as a basis of the component library
Status: ACCEPTED · Date: 4 September 2026 · Lives in: [design-system repo](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/decisions/single-css-and-js-files-html-basis/index.mdx) · Source ID: DS-009

**Summary.** Like GOV.UK Frontend, the component library is based on single CSS and JavaScript files that work with plain HTML, so it can be used in any framework as long as the right HTML is rendered. i.AI engineers preferred this approach.

**Related.** ADR-005, ADR-030, ADR-033.

> **Pending (ADR-024).** "Single files" fits both a bundled and an extensions-only package.

**History.** Title extended on 15 September 2026 from "…work with HTML as a basis" to "…as a basis of the component library".

### ADR-027 — One npm package for central CSS and JS
Status: ACCEPTED · Date: 18 September 2026 · Lives in: [component-library repo](https://github.com/i-dot-ai/component-library/blob/main/docs/architecture/decisions/0002-one-npm-package-for-central-css-and-js.md) · Source ID: CL-0002

**Summary.** All CSS and JS needed for components lives in one package (`component-library-frontend`), holding only our extensions to govuk-frontend. Each component has its own SCSS file, packaged as one minified CSS file. Framework packages depend on govuk-frontend and component-library-frontend.

> **Pending (ADR-024).** Holding only the extensions conflicts with ADR-025's combined file.

### ADR-028 — Which frameworks does the component library support?
Status: TO DECIDE · Raised: 2 October 2026 · Source ID: Draft ADR-032

**Context.** The sources and the code disagree.

| Source | React | Svelte | Solid | Web Components | Astro |
|---|---|---|---|---|---|
| ADR-032 (Aug, superseded) | first | later | – | – | – |
| ADR-030 (15 Sept) | ✓ | ✓ | ✓ | ✓ | – |
| ADR-031 (18 Sept) | ✓ | ✓ | ✓ | ✓ | ✓ |
| ADR-005 (29 Sept, published) | ✓ | ✓ | ✓ | ✓ | – |
| Code, `packages/` (29 Sept) | ✓ | ✓ | ✓ | no package | ✓ |

ADR-036 counts five frameworks plus a central package; ADR-037 refers to four framework versions.

**Options.** Follow the code (React, Svelte, Solid, Astro) and update ADR-005 and ADR-030 · Follow ADR-005 (React, Svelte, Solid, Web Components), adding a Web Components package and dropping Astro or treating it as a host for the other wrappers · Support all five (ADR-031).

**Decision.** Not yet made. Suggested owner: the engineers maintaining the component library. Whatever is decided, ADR-005, ADR-030, ADR-031, ADR-036 and ADR-037 should then agree.

**Related.** ADR-005, ADR-030, ADR-031, ADR-036, ADR-037, ADR-029.

### ADR-029 — Are i.AI projects built in Astro?
Status: TO CONFIRM · Raised: 2 October 2026 · Source ID: Draft ADR-033

**Context.** ADR-031's context states "Projects in i.AI should be built in Astro. Many are built in Next." No decision records this. The cookie cutter and the component-library gallery (ADR-036) are both Astro projects, which suggests it is current practice. An earlier note referred to a "React over Astro" decision, which has not been found in any source.

**Decision.** To be confirmed or removed by engineering. If confirmed, record when and by whom it was decided.

**Related.** ADR-031, ADR-036, ADR-028.

### ADR-030 — Lightweight framework-specific wrappers
Status: ACCEPTED · Date: 4 September 2026 · Lives in: [design-system repo](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/decisions/lightweight-framework-wrappers/index.mdx) · Source ID: DS-010

**Summary.** Lightweight, framework-specific wrappers on top of the shared CSS and JS, for the frameworks i.AI engineers use or are recommended to use: React, Svelte, Solid.js and Web Components. Most products are in React, a few use Web Components and one is in Svelte; the frontend team recommends Solid.js as a slimmer alternative to React.

> **Pending (ADR-028).** ADR-031 and the code include Astro; the code has no Web Components package.

**History.** First drafted on 15 September 2026 with the rationale "Thin wrappers… let each team use them in their own framework, while the plain HTML, CSS and JavaScript stay the single source of truth"; rewritten the same day to list the frameworks.

### ADR-031 — Light framework packages
Status: ACCEPTED · Date: 18 September 2026 · Lives in: [component-library repo](https://github.com/i-dot-ai/component-library/blob/main/docs/architecture/decisions/0003-light-framework-packages.md) · Source ID: CL-0003

**Summary.** Lightweight framework wrappers are built for React, Solid, Svelte, Web Components and Astro to begin with, so the library is not too prescriptive to be used. Every component has to be built in all of them, which needs a maintainable approach.

> **Pending (ADR-028, ADR-029).** Adds Astro to the list in ADR-030 and ADR-005. Its context says "Projects in i.AI should be built in Astro", which is not recorded as a decision.

### ADR-032 — Component library: React is the first framework to support, Svelte later
Status: SUPERSEDED · Date: August 2026 · Source ID: Draft ADR-015

**Decision.** The first wrapper component library to be built is for React. A Svelte wrapper can come from work on Consult.

**Why a decision was needed.** Designing for all languages at once will slow progress; a priority had to be chosen.

**Options considered.** Designing for all languages that might be used. Force everyone to move to Svelte from React.

**Rationale.** The only project which uses Svelte at the moment is Consult; this is currently being worked on by Ekin who is helping create the component library. Therefore, any benefit of sharing the Svelte version will not be felt in any current project yet. All other projects are either HTML or React based.

**Consequences.** Svelte library will come later. Still a decision to be made to push engineers to a particular library.

**Why it was superseded.** All framework wrappers are now built together (ADR-030, ADR-031, ADR-005). Which frameworks is open in ADR-028.

### ADR-033 — Component library to start with HTML
Status: ACCEPTED · Date: August 2026 · Source ID: Draft ADR-010

**Context.** We need to decide which frameworks the component library supports, because that choice drives how the library is built and architected.

**Decision.** The components in the library will start as pure HTML. New components must be made so that someone can copy and paste the HTML markup in the same way that GOV.UK works now.

**Rationale.** This came out of a discussion with the rest of the Engineering team that using HTML was a preferable way of working for them. It also allows for simpler wrappers in frameworks later and is more of a continuation of how GOV.UK Frontend currently works.

**Consequences.** Frontend expertise is probably needed for adding new components to the design kit. However, we may be able to look at Claude skills to help with this.

> **To confirm (engineering).** Whether the copy-and-paste route still applies alongside the npm packages. ADR-026 bases the library on plain HTML, and ADR-040 makes every component match one expected HTML file, which would be the copyable markup.

### ADR-034 — Component library: import structure
Status: ACCEPTED · Date: August 2026 · Source ID: Draft ADR-016

**Context.** For the non-HTML component library, we need to decide whether components take their content as children or as props.

**Decision.** For the non-HTML component library, the structure of the component library should be imported with text added as children rather than props. E.g. a select would be used like so with individual components, rather than having one component:

```
<FormControl fullWidth>
  <InputLabel id="demo-simple-select-label">Age</InputLabel>
  <Select
    labelId="demo-simple-select-label"
    id="demo-simple-select"
    value={age}
    onChange={handleChange}
  >
    <MenuItem value={10}>Ten</MenuItem>
    <MenuItem value={20}>Twenty</MenuItem>
    <MenuItem value={30}>Thirty</MenuItem>
  </Select>
</FormControl>
```

**Options considered.** Keep each component as a single component and pass things such as an "items" prop for example.

**Rationale.** This is the most intuitive way to use components and reflects the way popular component libraries work in Material UI or shadcn. The simpler the final product is the more likely it is to be adopted.

**Consequences.** Requires manual splitting up of components, something that will have to be maintained.

### ADR-035 — Record architecture decisions
Status: ACCEPTED · Date: 18 September 2026 · Lives in: [component-library repo](https://github.com/i-dot-ai/component-library/blob/main/docs/architecture/decisions/0001-record-architecture-decisions.md) · Source ID: CL-0001

**Summary.** The component library records its architecture decisions as Architecture Decision Records, in the format described by Michael Nygard.

### ADR-036 — Gallery folder for working in and testing components
Status: ACCEPTED · Date: 18 September 2026 · Lives in: [component-library repo](https://github.com/i-dot-ai/component-library/blob/main/docs/architecture/decisions/0004-gallery-for-working-in-and-tests.md) · Source ID: CL-0004

**Summary.** The gallery folder is an Astro project, built from the cookie cutter and set up with the i.AI Design Kit, where components are built and immediately checked.

> **Pending (ADR-028).** "6 packages (the 5 frameworks…)" depends on the framework list.

### ADR-037 — Test driven, agent assisted authoring
Status: ACCEPTED · Date: 18 September 2026 · Lives in: [component-library repo](https://github.com/i-dot-ai/component-library/blob/main/docs/architecture/decisions/0005-test-driven-agent-assisted-authoring.md) · Source ID: CL-0005

**Summary.** Contributors are expected to use AI to build and extend components. A robust test framework gives deterministic confidence that components do what we want. This replaced the generator-script approach.

**Related.** This records why the generator described in ADR-023 was dropped.

> **Pending (ADR-028).** "The 4 framework versions" depends on the framework list.

---

## Testing

### ADR-038 — Match GOV.UK tests
Status: ACCEPTED · Date: 18 September 2026 · Lives in: [component-library repo](https://github.com/i-dot-ai/component-library/blob/main/docs/architecture/decisions/0006-match-govuk-tests.md) · Source ID: CL-0006

**Summary.** Tests take the expected output in each GOV.UK component's fixtures.json, map it to our component props, and check every framework matches. This also checks GOV.UK version bumps.

**Related.** ADR-017.

### ADR-039 — i.AI variant tests
Status: ACCEPTED · Date: 18 September 2026 · Lives in: [component-library repo](https://github.com/i-dot-ai/component-library/blob/main/docs/architecture/decisions/0007-i-ai-variant-tests.md) · Source ID: CL-0007

**Summary.** A configurable test checks that each i.AI variant prop produces the expected class.

**Related.** IDR-021.

> **Pending (ADR-044).** The example uses a `govuk-` prefix for an i.AI variant, while ADR-040 uses `iai-` for new components.

### ADR-040 — Match expected HTML tests for new components
Status: ACCEPTED · Date: 18 September 2026 · Lives in: [component-library repo](https://github.com/i-dot-ai/component-library/blob/main/docs/architecture/decisions/0008-match-expected-html-tests.md) · Source ID: CL-0008

**Summary.** New components are tested against a single expected.html file that every framework must match.

### ADR-041 — Behavioural Playwright tests for new components
Status: ACCEPTED · Date: 18 September 2026 · Lives in: [component-library repo](https://github.com/i-dot-ai/component-library/blob/main/docs/architecture/decisions/0009-behavioural-playwright-tests.md) · Source ID: CL-0009

**Summary.** Playwright tests assert the behaviour of new components, using a gallery page for each component in each framework.

### ADR-042 — Visual regression tests
Status: ACCEPTED · Date: 18 September 2026 · Lives in: [component-library repo](https://github.com/i-dot-ai/component-library/blob/main/docs/architecture/decisions/0010-visual-regression-tests.md) · Source ID: CL-0010

**Summary.** Playwright visual regression tests run on all components in all frameworks, using the gallery test pages.

### ADR-043 — Accessibility tests
Status: ACCEPTED · Date: 18 September 2026 · Lives in: [component-library repo](https://github.com/i-dot-ai/component-library/blob/main/docs/architecture/decisions/0011-accessibility-tests.md) · Source ID: CL-0011

**Summary.** Playwright axe accessibility tests run on all frameworks in the 4 main browsers, using the gallery test pages.

**Wiki note.** Amended by ADR-045: the standard is WCAG 2.2 AA, not 2.0. The repo file is also headed "10." although it is decision 11.

---

### ADR-044 — Which class prefix do i.AI additions use?
Status: TO DECIDE · Raised: 2 October 2026 · Source ID: Draft ADR-034

**Context.** No decision sets the convention. ADR-039's i.AI variant uses `govuk-checkboxes--subtle`; ADR-040's new component uses `iai-toggle__*`. A `govuk-` prefix on i.AI additions risks clashing with future GOV.UK classes and makes the i.AI layer harder to strip on handover (ADR-014, ADR-015).

**Options.** `iai-` for everything i.AI adds, including variants on GOV.UK components · `govuk-…--` for variants on GOV.UK components and `iai-` for new components, as a deliberate convention.

**Decision.** Not yet made. Suggested owner: the engineers maintaining the component library.

**Related.** ADR-014, ADR-039, ADR-040, IDR-019, IDR-021.

### ADR-045 — Components meet WCAG 2.2 AA
Status: ACCEPTED · Date: 2 October 2026 · Amends ADR-043 · Source ID: Draft ADR-035

**Context.** ADR-043 and the component library's CONTRIBUTING.md state WCAG 2.0. IDR-016 cites WCAG 2.2 AA, which is understood to be the current requirement for UK public sector websites.

**Decision.** Components in the kit meet WCAG 2.2 AA. Accessibility tests (ADR-043) and the contribution guide test and state against that level.

**Consequences.** ADR-043 and CONTRIBUTING.md need updating. Axe tests should be configured for WCAG 2.2 AA rules; automated tests cover only part of WCAG, so the accessibility reviewer (ADR-053) still checks the rest.

---

## Agents, routes and naming

### ADR-046 — Agents read GitHub directly; no MCP for now
Status: ACCEPTED · Date: August 2026 · Source ID: Draft ADR-017

**Context.** Agents need a way to reach the design kit content.

**Decision.** Agents get pointed directly to the design kit content in GitHub. Research an MCP only if needed for Figma.

**Options considered.** Creating an MCP which exposed the content of the design kit.

**Rationale.** Realised that using an MCP would involve getting a Claude agent to read an MCP which pointed to the content in GitHub. Can bypass this step and write skills to read GitHub directly. Also enables widest use, e.g. can be used in Claude. This has been tested and works well.

**Consequences.** Skills need to be developed and link with other efforts for centralised skills across i.AI.

**Amendment 2 October 2026.** The option to research an MCP for Figma is closed: the kit does not support Figma (ADR-004).

### ADR-047 — The kit is called the i.AI Design Kit
Status: ACCEPTED · Date: 4 September 2026 · Source ID: Draft ADR-023

**Context.** "Design system" carries preconceptions, for example that it restricts which colours people can use. The kit may do more or less than a design system.

**Decision.** The kit is named the i.AI Design Kit.

**Options considered.** i.AI Design System · i.AI Design Kit.

**Rationale.** A different word gives room to make it something new. The name can be changed later.

**Consequences.** The name can sound like a kit only for designers, so content must make clear it is for engineers too. The feedback channel is #iai-design-kit.

### ADR-048 — Multiple routes into the kit, never AI-only
Status: ACCEPTED · Date: 23 and 24 September 2026 · Source ID: Draft ADR-024

**Context.** Teams want a starting point generated for them rather than assembling components by hand, but some people will not want to work through AI.

**Decision.** The kit always offers a non-AI route alongside the AI-assisted one. The AI-assisted route is packaged as a skill that teams import into the tools they already use. The skill first asks which brand the product carries, then generates a starting page. Individual components and patterns remain available directly on the site. Guidance is written for AI agents in general, tested with Claude but not specific to it.

**Options considered.** AI-assisted route only · Site and components only · Both.

**Rationale.** Teams said they want AI to get them to a starting point, then to adjust it themselves. Offering only the AI route would exclude people who work differently.

**Consequences.** The skill needs to branch by brand, which the current skill does not yet do. Skills must be maintained alongside the site (ADR-046).

**Wiki note.** The site's *Design a prototype* page says the skill "has been tested with Claude, but should work with other AI agents", which matches this decision. ADR-050's "Claude skill" needs rewording in the repo.

### ADR-049 — Design-to-build follows a six-step workflow
Status: ACCEPTED · Date: August 2026 · Source ID: Draft IDR-001

**Context.** User research showed structurally different workflows with little common vocabulary, making comparison impossible.

**Decision.** All design-to-build workflows are described against a shared six-step spine: Trigger → Look → Route → Make → Check → Record.

**Options considered.** Describe each workflow in its own terms · Impose a shared spine · Map to an existing framework.

**Rationale.** A shared spine makes workflows comparable and locates where each one breaks. Three distinct workflows emerged under it — design skill in the loop, frontend skill only, no interface skill in the loop.

**Consequences.** Step 2, Look, is the highest-leverage point across every workflow. It determines whether a component gets rebuilt unnecessarily, and it currently has no defined tooling in any workflow. Any intervention that does not address Look is unlikely to move the rebuild metric.

**History.** The three research workflows were recorded as supported in ADR-052 (August 2026), then merged with the three routes in ADR-051. Both are superseded by ADR-050, which records the routes only. The research workflows remain here as the evidence base: a design skill in the loop, a frontend skill only, and no interface skill in the loop, found across nine sprint boards. The AI-led workflow has the least established tooling and the weakest habit of recording deviations, so it carries the highest risk of components being rebuilt.

### ADR-050 — We will target the three routes used in i.AI
Status: ACCEPTED · Date: 4 September 2026 · Lives in: [design-system repo](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/decisions/target-three-workflows/index.mdx) · Source ID: DS-012

**Summary.** To be used, the kit has to fit the ways people actually work in i.AI. It targets three routes:
1. a designer prototyping in code, using an agent skill that reads the design kit
2. an engineer starting a new product from the cookie cutter, using an agent setup that points to the design kit
3. engineers adding components to an existing product

Figma and the GOV.UK Prototype Kit are not supported (ADR-004).

**Wiki note.** The repo file calls these "workflows", words route 3 as "an engineer working alone on an existing project", names a "Claude skill" and "Claude setup", and says Figma is not a focus "for now". On 2 October 2026 it was agreed to call them routes, use the route 3 wording above, describe the skill as working with any agent (ADR-048), and follow ADR-004 on Figma. The repo file needs updating. The site's get-started pages match the three routes: *Design a prototype*, *Build a product interface* and *Update a product interface*.

**Related.** ADR-003, ADR-004, ADR-048, ADR-049.

**History.** First drafted on 15 September 2026 with "people were not using Figma or the GOV.UK Prototype Kit to prototype… We are not supporting Figma or the GOV.UK Prototype Kit"; softened the same day to "what we have chosen not to focus on for now". Supersedes ADR-052 and ADR-051.

### ADR-051 — Design-to-build workflows and the three routes the kit serves
Status: SUPERSEDED by ADR-050 · Date: 4 September 2026, merged October 2026 · Source ID: Draft IDR-015

**Decision.** i.AI formally supports all three design-to-build workflows found in research: a design skill in the loop, a frontend skill only, and no interface skill in the loop. None is deprecated and none is the default. The kit serves them through three routes:
1. designers prototyping in code
2. engineers starting a new product, using the cookie-cutter and a Claude.md file
3. engineers adding components to an existing product

**Rationale.** The workflows describe how people work; the routes describe where the kit meets them. Designers have largely moved component and feature work from Figma to AI-assisted prototyping in code. Figma is not retired, and is still used for visual exploration.

**Why it was superseded.** On 2 October 2026 it was agreed to record the routes only (ADR-050). The research workflows are kept as the evidence base in ADR-049's history. Its route 3 wording was kept in ADR-050.

### ADR-052 — All three design-to-build workflows are formally supported
Status: SUPERSEDED by ADR-050 · Date: August 2026 · Source ID: Draft IDR-004

**Decision.** i.AI formally supports all three workflows identified in research, including the experimental AI-led workflow. None is deprecated, and none is designated the default.

**Why a decision was needed.** Research found three structurally different workflows in active use across nine sprint boards. Supporting one and tolerating the others would either force teams off working practices or leave the AI-led route undocumented while still being used.

**Options considered.** Designate one supported workflow · Support two and treat the AI-led route as unofficial · Support all three.

**Consequences.** Guidance, tooling and the Look step must work across all three routes, not just the one closest to conventional design-to-build. The AI-led workflow is the one with the least established tooling and the weakest deviation-capture habit, so it carries the highest risk of components being rebuilt unsupported — which is the metric this work exists to move.

**Why it was superseded.** First merged into ADR-051 with the routes, then replaced by ADR-050, which records the routes only.

### IDR-008 — Content principles for the kit
Status: ACCEPTED · Date: 23 September 2026 · Source ID: Draft IDR-016

**Context.** The kit site is being written now, and its content is the largest time cost in the work.

**Decision.** Navigation labels fit on a single line. Icons are not used until they are genuinely needed. Where GOV.UK already provides guidance (the Service Manual, the GOV.UK Design System), the kit links to it rather than restating it.

**Options considered.** Restate GOV.UK guidance in the kit · Link to the canonical source.

**Rationale.** Single-line labels are easier to scan. Icons are often strong for the first item in a list and weak for the rest. The more guidance the kit writes, the more of it can become wrong; linking to GOV.UK makes GOV.UK responsible for keeping it current.

**Consequences.** Agents following the kit need to follow links out to GOV.UK sources, which ADR-060 did not anticipate. Skills (ADR-046) must be tested against linked content as well as kit content.

---

## Layout and navigation

### IDR-009 — Information density is solved per product through layout patterns
Status: ACCEPTED · Date: 2 October 2026 · Supersedes IDR-010 · Source ID: Draft ADR-028

**Context.** IDR-010 tightened spacing for every brand. That changes an existing GOV.UK style that is not part of a brand, which ADR-002 does not allow (IDR-006). IDR-010 itself asked whether it was a design decision already covered by IDR-012.

**Decision.** Stock GOV.UK spacing stays the default. Where a product's density causes a real problem, it is solved as an answer to that pain point (ADR-013), using the layout and navigation patterns in IDR-012 and IDR-014.

**Options considered.** Keep IDR-010 as a conscious exception to ADR-002 · Make denser spacing an opt-in token (ADR-018) · Fold density into layout patterns.

**Rationale.** Keeps ADR-002 without exceptions. The evidence for density came from specific products (Minute, Consult, Education), so it is better answered where it arises.

**Consequences.** GOV.UK-branded products are visually identical to stock GOV.UK again. Vertical spacing in complex tables, with Consult as the test case, still needs a pattern (IDR-014).

### IDR-010 — Tighter spacing and higher information density
Status: SUPERSEDED by IDR-009 · Date: August 2026 · Source ID: Draft ADR-003

**Decision.** All brands tighten spacing and raise information density relative to stock GOV.UK Frontend.

**Why a decision was needed.** GOV.UK Frontend is optimised for long-form, document-centric, linear services. i.AI builds more app and dashboard interfaces.

**Options considered.** Stock spacing · Tighter spacing for GOV.UK-branded products only · Density as a per-product theme option.

**Rationale.** The Minute learnings are the evidence: the main focus of the page could sit below the fold when a page had the header, phase banner, title, breadcrumb and toolbar all above the content. Pages with many actions are difficult. Managing layout density led to a cleaner UX in the case of Minute. Similar pain points and solutions were raised in Consult and Education previously, showing it is a repeated pain point that has been designed for.

**Consequences.** GOV.UK-branded products are no longer visually identical to stock GOV.UK. IDR-012 — side navigation adaptation needed for space-saving app navigation. The evidence base is thin. Density is most consequential for app-type and dashboard-type interfaces, and page templates for both are deferred out of this sprint. The change is being made where it is least tested. Vertical spacing in complex tables, rather than width, is the main problem in Consult (7 September).

**Open (at the time).** Is this a design decision rather than architecture, and already covered by IDR-012?

**Why it was superseded.** Changing spacing for every brand conflicts with ADR-002. Density is now solved per product through patterns (IDR-009).

### IDR-011 — One thing per page in app-style products
Status: TO DECIDE · Raised: 24 August 2026, reopened 2 October 2026 · Source ID: Draft ADR-030

**Context.** The GOV.UK pattern of one thing per page simplifies a flow for a first-time user, but loses the context of where you have come from and what you need to do. Editing or deleting an item becomes confusing if you have to leave the page the item is on. In Extract, an extraction can contain up to 100 TPOs, and reviewing each on its own page in a linear edit-and-review flow was unworkable. In Education, users needed a lot of context (lesson plans, conversation history, marking criteria) to answer questions. This was one of three pain points in the deleted repo record "Adapt the GOV.UK Design System" (24 August 2026). The other two are covered by IDR-012, IDR-014, IDR-021 and IDR-022.

**Decision.** Not yet made.

**Related.** ADR-013, IDR-012, ADR-012.

### IDR-012 — Horizontal layout option
Status: ACCEPTED · Date: August 2026 · Source ID: Draft IDR-009

**Context.** Problem of linear navigation came up in Minute, Consult and Education (and in the map in Extract too).

**Decision.** When linear navigation complicates the view and pushes content below the fold, use the side-navigation variant of the service navigation or document layouts used in our products.

**Options considered.** Restricting apps to only use linear navigation.

**Rationale.** This is a repeated pain point that we should document as a design pattern rather than duplicate the design thinking for each product.

Further rationale detail:
- On Minute, the linear structure (header, phase banner, service nav, breadcrumb, title, toolbar) meant the main point of the page was below the fold, reducing usability.
- In testing versions of Minute, some users did not know they could scroll down to actions that were below the fold.
- In Education, giving context for teachers to fill out tasks was not usable in a linear fashion and had to move to a horizontal two pane view.
- In Extract, needing context of overall planning document and multiple actions on the map and potential for 100 TPOs had to be laid out in a horizontal fashion.

**Consequences.** The thinking behind the linear flow is to keep applications as simple to use as possible; this must be maintained. It should also be made clear that a linear flow might be the best option for an application and to only switch to a horizontal format where needed. The simplification principle should be made clear in our principles.

**Related.** ADR-013, IDR-014.

### IDR-013 — External public page and internal app structure
Status: ACCEPTED · Date: August 2026, scope confirmed October 2026 · Source ID: Draft IDR-012

**Context.** People without access to a product need somewhere to find out about it.

**Decision.** Each project should have a publicly accessible sign in page with description of the app and pages including privacy policy, user guidance, accessibility etc. This page should be static HTML with a more classic GDS look including GDS header and footer.

There should then be the app itself on the internal app. This will have more of the "adapted" design system.

**Rationale.** Enables publicly accessible landing page where people without access can find out about the product and get contact info if they have enquiries.

**Consequences.** Clear guidance needed on the design kit, particularly the technical set up of this.

**Update October 2026.** This applies to products of every brand, including i.AI-branded products. This is a conscious exception to IDR-004.

### IDR-014 — Navigation below the header is tailored to each product
Status: ACCEPTED · Date: 7 September 2026 · Source ID: Draft IDR-013

**Context.** The standard GOV.UK header, navigation and footer take a lot of vertical space in data-heavy, app-style products. Product teams want to keep the header for legitimacy, but are flexible about navigation.

**Decision.** The header carries the brand and follows IDR-004. Navigation below the header, such as a sidebar or a customised top bar, is tailored to what each product needs.

**Options considered.** Standard service navigation only · Navigation tailored per product.

**Rationale.** The header is what carries the brand. Navigation is a usability question for each product. This builds on IDR-012.

**Consequences.** Navigation and layout are patterns built from stock components, so they are outside the scope of ADR-014. Wider templates are acceptable where there is a good reason, such as complex tables or maps. Vertical spacing in complex tables still needs work, using Consult as a test case (see IDR-010).

---

## Components

### IDR-015 — Toggle omits disabled states
Status: ACCEPTED · Date: August 2026 · Source ID: Draft IDR-002

**Context.** Disabled is a default expectation for a control component, so omitting it needs justification.

**Decision.** The toggle ships with no disabled state.

**Options considered.** Include disabled · Omit disabled · Include with mandatory explanatory text.

**Rationale.** Disabled controls do not communicate why an option is unavailable and are poorly served by assistive technology. GOV.UK Design System guidance is to omit the control or render it as static text with an explanation.

**Consequences.** Teams needing to show an unavailable option must either omit the toggle entirely or render static text plus explanation. This is more work at the point of use and will be asked about. The guidance needs to travel with the component.

### IDR-016 — Toggle built on an accessible pattern with a precedent
Status: ACCEPTED · Date: August 2026 · Source ID: Draft IDR-003

**Context.** GOV.UK Frontend has no toggle. Building one from scratch means re-solving accessibility problems others have solved.

**Decision.** The toggle is built on Kitty Giraudel's accessible toggle pattern (2021), with the Intelligence Community Design System taken as the closest precedent.

**Options considered.** Build from scratch · Giraudel's pattern · ICDS implementation · a third-party component library.

**Rationale.** ICDS is the most relevant external precedent given its internal-tools positioning, and it is WCAG 2.2 AA tested — closer to i.AI's context than public-facing service patterns. Giraudel's pattern is the underlying implementation and is well documented.

**Consequences.** Attribution is owed. Any accessibility claim inherits from the source and should be re-tested rather than assumed.

### IDR-017 — Card prominence and interactivity are independent axes
Status: ACCEPTED · Date: August 2026 · Source ID: Draft IDR-005

**Context.** Prior-art cards conflate the two — a card that looks prominent is usually also the one that is clickable. Teams need a high-prominence static card and a low-prominence clickable card, and a conflated model cannot express either.

**Decision.** The card is modelled on two axes that vary independently: prominence (how much visual weight the card carries) and interactivity (whether the whole card is clickable). Neither implies the other.

**Options considered.** A single variant scale from quiet to loud · Named presets per use case · Two independent switches.

**Rationale.** Two switches produce the full matrix from a small number of modifiers, and keep the component from growing a new named variant every time a product needs a combination that was not anticipated. Presets would have re-created the variant proliferation this work exists to remove.

**Consequences.** Every visual property has to be assigned to one axis or the other, and a property that tries to carry both breaks the model. The border is an example — see IDR-019. The combination matrix must be tested in full, not just the two obvious diagonal cases.

### IDR-018 — Clickable cards fill on hover
Status: ACCEPTED · Date: August 2026 · Source ID: Draft IDR-006

**Context.** The whole card is the hit area, so the hover affordance has to cover the whole card. A hover state applied only to the heading link would misrepresent what is clickable.

**Decision.** Cards on the interactive axis have a white background at rest and fill with ink on hover, reversing the text out.

**Options considered.** No card-level hover · Background tint · Border weight change · Full ink fill with text reversal.

**Rationale.** A full fill is unambiguous about the extent of the target. A tint or border change is easy to miss and, on the border in particular, would collide with the prominence axis.

**Consequences.** Reversed text has to clear contrast at both states, and so does the focus indicator sitting on a filled surface — focus-over-filled-card is untested. Touch and active states are undefined: hover does not exist on touch, so the affordance currently has no equivalent there. Any icon in the card has to reverse with the text.

### IDR-019 — Card link treatment
Status: ACCEPTED · Date: August 2026 · Source ID: Draft IDR-007

**Context.** Two separate problems. The underline had been removed on the assumption that the card border carried the affordance. And GOV.UK's default visited colour fires on cards that are navigation into an application, not links to content.

**Decision.** The heading link on a clickable card keeps its underline. Visited state is suppressed, using `govuk-link--no-visited-state` in the markup.

**Options considered.** Underline: remove on clickable cards, relying on the border · restore. Visited: inherit GOV.UK default · suppress via existing modifier · suppress via new card CSS.

**Rationale.** Removing the underline made the border do two jobs — signal prominence and signal interactivity — which breaks the two-axis model (IDR-017). Restoring the underline frees the border to carry prominence alone. Suppressing visited state via the existing GOV.UK modifier keeps the decision visible in the markup rather than buried in card CSS, and it is a stock class, so it survives subtraction.

**Consequences.** Visited state is genuinely lost, not restyled. A user cannot tell which cards they have already been to. That is acceptable where cards are navigation and wrong where they are links to content, and the component gives no signal about which case a team is in. The guidance has to travel with the component. Note: Layer 2 uses a dotted underline as its visited-link substitute; whether that applies here is undecided.

> **To check.** Whether "Layer 2" still means anything now that the old brand categories have gone.

### IDR-020 — Card icons are introduced in markup
Status: ACCEPTED · Date: August 2026 · Source ID: Draft IDR-008

**Context.** GOV.UK Frontend has no icon system, so an icon in a New component has no established route in.

**Decision.** The card icon is an optional slot filled with inline SVG in the markup, not a CSS background or icon font.

**Options considered.** CSS background image · Icon font · Inline SVG in markup · A kit icon component.

**Rationale.** Inline SVG inherits currentColor, so it reverses with the text on ink fill without a second rule. It also keeps the icon out of the card's CSS, so the card does not become the thing that defines an icon system by accident.

**Consequences.** Each consuming team supplies its own SVG, so icons will be inconsistent across the eight repos until a kit icon set exists. Accessible naming — or correct hiding — sits with the consuming team and is not enforced by the component. See also IDR-008: icons are not used until they are genuinely needed.

### IDR-021 — Adapted components: subtle variants
Status: ACCEPTED · Date: August 2026, condition added October 2026 · Source ID: Draft IDR-010

**Context.** Pain point of "loud" components often a secondary action, found across our products.

**Decision.** Subtle variants created for all input components. These should be used for actions on a page which are to be "found when needed" rather than "not to be missed".

**Rationale.** GDS was originally designed for forms which were often infrequently used and it was important to walk users through to not miss any input that should be filled out.

Our products often have a different use case. They are often apps to be used multiple times and have actions that will not need to be used on every visit. E.g. in Minute there is a "change data retention" option on the list of transcriptions. This does not need to be filled out every time a user is on the page, but having a subtle version allows users to easily change the setting when needed.

**Consequences.** Clear guidance is needed on the site to differentiate when the subtle version should be used as opposed to the normal versions.

**Update October 2026.** Subtle variants must be built from existing GOV.UK styles (ADR-008).

**Related.** ADR-039 tests the subtle variant classes.

### IDR-022 — Tertiary button built from existing styles
Status: ACCEPTED · Date: 7 September 2026 · Supersedes IDR-023 · Source ID: Draft IDR-014

**Context.** GOV.UK buttons are a repeated pain point in app-style interfaces. IDR-023 proposed rounding the corners and changing the background of two variants, which introduces new styles and changes the baseline.

**Decision.** Where a quieter action is needed, add a smaller, subtler tertiary button built from existing GOV.UK styles, rather than restyling the primary and secondary buttons.

**Options considered.** Restyle the existing variants (IDR-023) · Record IDR-023 as a deviation · Add a tertiary variant from existing styles.

**Rationale.** Adding a variant follows ADR-008: it extends rather than changes, and keeps the government feel. A tertiary button can sit inside control bars and editors where a full button is too loud.

**Consequences.** A tertiary button sits close to tags and chips visually, so the "tag looks like a button" problem noted in IDR-023 still needs solving. Contrast must be checked; the prototype has not been accessibility tested.

### IDR-023 — Adapted components: buttons
Status: SUPERSEDED by IDR-022 · Date: August 2026 · Source ID: Draft IDR-011

**Context.** Pain point of GDS buttons a repeated problem which should be designed for once.

**Decision.** Round the corners and update background to have 2 variants of button which work for all our use cases.

**Rationale.** The repo record "Buttons" held the detail:
- rounded corners, because they make buttons look more clickable (drawing on NHS research that rounded buttons were not confused with non-clickable components)
- the primary button background changed from green to GOV.UK blue `#1d70b8`, because in web apps the secondary button is often too quiet and the green too loud
- the secondary button background changed from `#f3f3f3` (contrast 1.1:1 against white) to GOV.UK light blue `#d2e2f1` (1.32:1), so it reads as interactive away from a primary button, for example in a toolbar

**Consequences.** Does not on its own address the tag looking like buttons issue.

---

## Contribution and maintenance

ADR-007 is the principle. ADR-053 is the detail, and the site's guidance pages carry it day to day.

### ADR-053 — Federated, high-trust contribution model
Status: ACCEPTED · Date: 7 September 2026, updated 2 October 2026 · Detail behind ADR-007 · Source ID: Draft ADR-021

**Context.** There is no dedicated design system team. People and skills move between products often, and the portfolio ranges from discovery to live and from internal to public-facing.

**Decision.** Anyone can contribute to the kit.
1. Check the kit and use what exists.
2. If something is genuinely new and viable (for example, needed by two or more teams), raise a pull request.
3. If you are unsure, build it locally and share it in #iai-design-kit.
4. Before raising a pull request, post a short, informal heads-up in #iai-design-kit. This is a sense check, not a sign-off.

Pull requests are reviewed asynchronously from three perspectives, and all three must approve before merge: maintainability (code quality, releases, GOV.UK Frontend updates), accessibility, and design. One person can cover more than one perspective. Maintainers scan the channel for duplicate work and candidates for promotion. Disputes are escalated to the Head of Profession.

**Options considered.** A fortnightly synchronous group that triages and decides (the Foundation vision paper) · A federated, asynchronous pull request model.

**Rationale.** It trades process certainty for delivery speed, and gatekeeping for agency. Any shared standard is a large improvement on the current position. Pull requests keep code, design and accessibility comments in one place and follow how engineers already work. The model can be tightened if quality problems actually appear, rather than adding gates for risks not yet seen.

**Consequences.** Errors are harder to undo in a shared kit than in one product, so the contribution guide and accessibility standards need to be clear. Designers and others less familiar with Git are supported through pairing and training. Some contributors will contribute far more than others. If debt builds up, a periodic clean-up can be scheduled. This replaces the ongoing model in the Foundation vision paper.

**Update 2 October 2026 (from the site guidance of 29 September).**
- **Core team.** A small number of named people who maintain the kit part-time alongside their product work. They merge, release and announce contributions, and can take over rework a contributor cannot do. This is not a dedicated team, so ADR-007 holds.
- Contributors keep using their own version while a contribution is reviewed, and swap to the kit version once it is published.
- Pull requests go to the component-library repo, using a template that asks for what a kit page needs.
- Components that are not accepted are recorded, with the reason, because they show where the kit falls short.
- Every 2 weeks, product repos are checked for locally built components worth adding.
- Every quarter, a named design person and a named frontend person spend time on kit debt: components below standard, missing or out-of-date guidance, GOV.UK Frontend changes, promoting experimental components to standard (ADR-019), and deprecations.

**Open.** Who is in the core team. Named reviewers for each perspective. The review deadline (the site guidance still says "[X working days]"). Who writes the decision record entry for an accepted contribution. Graduation criteria for local components. The component status question is answered by ADR-019 (standard or experimental).

### ADR-054 — We will design a maintenance model that does not require a dedicated team
Status: ACCEPTED · Date: 4 September 2026 · Lives in: [design-system repo](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/decisions/maintenance-model-without-dedicated-team/index.mdx) · Source ID: DS-013

**Summary.** The kit is maintained without a dedicated team, through a Slack channel for advice and contribution, a pull request system, and contribution guides that help people get as far as they can without help.

**Wiki note.** Consistent with ADR-007 and ADR-053.

**History.** First drafted on 15 September 2026 as "a regular open session to review proposals and changes, a set process for adding components, and a visible status for each component". Changed on 16 September 2026 to the Slack channel and pull request model, although ADR-053 records the change as agreed on 7 September.

---

## The decision record itself

### ADR-055 — Current decisions are accepted as of 2 October 2026
Status: ACCEPTED · Date: 2 October 2026 · Source ID: Draft ADR-036

**Context.** The repo decisions were marked "proposal" until signed off, the draft used ACCEPTED and PROPOSED, and the site shows no status. No sign-off process was defined.

**Decision.** Every decision in this record that is not superseded, still to decide or still to confirm is accepted as of 2 October 2026. From now on each entry carries one of: ACCEPTED, SUPERSEDED, TO DECIDE, TO CONFIRM.

**Consequences.** The status fields in the repo files need changing from "proposal" or "Proposed" to accepted. How future decisions move from proposal to accepted is not yet defined.

### ADR-056 — One numbering scheme for all decisions
Status: ACCEPTED · Date: 2 October 2026 · Source ID: Draft ADR-037

**Context.** Decisions carried five ID schemes: the site's seven (no numbers, SITE- in this wiki), the design-system repo (DS-), the component-library repo (CL-), and the draft's ADR- and IDR-.

**Decision.** Every decision in this wiki has one ID, with a prefix for the kind of decision:
- **ADR-** for architecture decisions: how the kit is built, structured, distributed, tested, governed and recorded, and how teams work with it.
- **IDR-** for interaction design decisions: how products look and behave, including branding, layout, navigation, components and content.

IDs were assigned in page order on 2 October 2026, with each prefix numbered separately. New decisions take the next free number for their prefix. The [Number map](#number-map) links each ID to the IDs used in the sources. Repo files keep their own numbers.

**Consequences.** Anyone following a repo number or an old draft number uses the map to find the entry. Links between repo files still use repo numbers. The draft's own ADR- and IDR- numbers do not match the current ones, so this wiki shows them as Draft ADR- and Draft IDR-.

**History.** Earlier on 2 October 2026 every decision was given a single DK- number. These were replaced the same day by ADR- and IDR- IDs; the Number map keeps the DK- numbers.

### ADR-057 — The site carries product-team decisions; the wiki indexes all decisions
Status: ACCEPTED · Date: 2 October 2026 · Supersedes ADR-058 · Partly supersedes ADR-059 · Amends ADR-060 · Source ID: Draft ADR-026

**Context.** Decisions were being recorded in three places: the design-system repo (published as site content), the component-library repo's ADRs, and a separate decision record draft. Where the record should live had changed four times (see History). Copying decisions between these places would create copies that drift apart (ADR-021).

**Decision.**
- The design kit site publishes the seven main decisions that apply to i.AI product teams building products (IDR-001 to ADR-007), on the Principles section at `/principles/decision-record`.
- The repo wiki holds all decisions about the work on the kit, and acts as the index. Decisions that already live in one of the two repos are listed with a summary and a link, not copied. Decisions not recorded in either repo are written in full in the wiki.
- Both repos keep and maintain their own decision files for now. Design-system decisions that are not among the seven stay in the repo but are not shown on the site. Component-library ADRs stay in that repo (ADR-035).

**Options considered.** All guidance and reasoning on the site (ADR-059, ADR-060) · Full record in the repo wiki (ADR-058) · A subpage of Principles on the site · Split between the site and the component-library repo, with no wiki · Product-team decisions on the site, with the wiki as an index over both repos.

**Rationale.** Product teams need the decisions that affect how they build, not the reasoning behind every part of the kit. Linking rather than copying keeps one copy of each decision, so the wiki and the repos cannot contradict each other.

**Consequences.**
- When a repo decision changes, its wiki summary and status need updating too.
- The design-system decisions IDR-002 to ADR-054 are already hidden: they are a content collection with no page route. One link still points to them: the button page's `decisionRecord` field links to `/decisions-record/buttons`, a record deleted on 9 September 2026.
- Several DS decisions are now summarised by one of the seven (for example ADR-054 by ADR-007). Where the two disagree, the difference is flagged on the SITE- entry.
- ADR-059 in the design-system repo needs editing to reflect this decision.
- ADR-060's "no separate copy of decisions" now means one copy per decision, spread across the site, the repos and the wiki.
- Agents reading the site (ADR-046) see only the seven site decisions. They need pointing to the wiki and repos for the rest.

**Open.** Whether "for now" for the repos has a review point.

**History.** Site navigation (August 2026) → full record in the repo wiki (ADR-058, 23 September) → a subpage of Principles on the site (24 September) → seven decisions published as a subpage of Principles in the repo (29 September) → repo wiki (confirmed October) → seven product-team decisions on the site, with the wiki as an index (2 October).

### ADR-058 — Decision record lives in the repo wiki
Status: SUPERSEDED by ADR-057 · Date: 23 September 2026, confirmed October 2026 · Source ID: Draft ADR-022

**Decision.** The full decision record lives in the kit repository's wiki, not in the site navigation. The decisions people need day to day are written into the site's guidance pages as guidance (for example, branding decisions on the branding page), with links to the record for the full reasoning. Draft and supplementary content can also live in the wiki.

**Why a decision was needed.** The decision record sat in the site navigation alongside Get started, Styles, Components and Patterns, but it is a different kind of content.

**Options considered.** Site navigation · Subpage of Principles on the site · Repo wiki.

**Rationale.** The record is team-level documentation. Site content is for everyday use; anyone who wants the reasoning behind a decision can follow the link.

**Consequences.** This was a conscious deviation from ADR-060. On 24 September the record was briefly moved to a subpage of Principles; that was reversed.

**Wiki note.** The design-system repo shows the seven decisions published as a subpage of Principles from 29 September 2026, so on the site the move was not reversed.

**Why it was superseded.** ADR-057 keeps the wiki but makes it an index that links to the decisions already in the two repos, instead of holding a full copy of the record.

### ADR-059 — We will publish all guidance and rationale on the design kit website
Status: ACCEPTED, partly superseded by ADR-057 · Date: 4 September 2026 · Lives in: [design-system repo](https://github.com/i-dot-ai/i-ai-design-system/blob/main/frontend/src/content/decisions/publish-guidance-on-design-kit-website/index.mdx) · Source ID: DS-011

**Summary.** We will publish all our guidance and the reasoning behind it on the design kit website, as one source of truth for people and agents.

**Wiki note.** Guidance still goes on the site. Under ADR-057 only the seven product-team decisions are published there, and the wiki indexes the rest. The repo file needs updating to match.

### ADR-060 — The kit is written once for both human and agent readers
Status: ACCEPTED · Date: August 2026 · Amended by ADR-057 · Source ID: Draft ADR-014

**Context.** Design skill, frontend skill and coding agents are all in the loop on the same builds. Agents already consume component code and guidance at Look and Make (ADR-049), and they consume whatever is easiest to reach. The default outcome is two bodies of documentation — prose for people, a machine-readable file for agents. Two bodies diverge, and the one agents read is the one nobody proofreads.

**Decision.** The kit is authored once, readable by both people and AI agents. There is no separate agent-facing copy of components, tokens, guidance or decisions. The kit site is the single source of truth for both. The site content is written in pure markup. Agent skills are primarily about how to read information on the site.

**Options considered.** Human-first documentation, agents parse as best they can · A separate agent-facing artefact maintained alongside · One authored source satisfying both · One authored source with agent views generated from it.

**Rationale.** The last two options are the same decision at different points in the pipeline: the human-readable artefact is the origin. Generation cannot drift from its source; a hand-maintained parallel copy can. Ruling out the separate artefact is the substance of this decision — it removes the failure mode where an agent builds against superseded guidance.

**Consequences.** Work needed to develop reliable skills that can read the site content properly. Wider work by Jenny and Jordy for centralising where these sorts of skills live. Need to consult as it builds.

**Update September 2026.** The site will be public in the long term (4 September); it is currently behind a login. Giving the site content to an agent has proved a useful test of whether the writing is clear.

**Amendment 2 October 2026 (ADR-057).** Decisions are no longer all on the site. The site carries the seven product-team decisions; the wiki indexes the rest and links to the repos. This is a conscious deviation from "the kit site is the single source of truth" for decisions. It keeps the substance of this decision: there is still one authored copy of each decision, not a separate agent-facing one.

---

## Fixes needed in the repos

Changes that decisions in this record call for, collected so they can be made in one pass.

| Repo | File or page | Change | Because of |
|---|---|---|---|
| design-system | `decisions/corporate-brand-not-applied-to-products` | Mark superseded by the site's branding decision | IDR-001 |
| design-system | `decisions/branding-determined-by-audience` | Mark superseded by the site's branding decision | IDR-001 |
| design-system | `decisions/brand-is-header-font-colour-logo` | Add the footer; make the list closed | IDR-006 |
| design-system | `decisions/publish-guidance-on-design-kit-website` | Reflect that the site carries seven decisions and the wiki indexes the rest | ADR-057 |
| design-system | `components/button/index.mdx` | `decisionRecord` links to `/decisions-record/buttons`, deleted on 9 September | ADR-057 |
| design-system | `get-started/contribute-to-the-design-kit.mdx` | PR template asks for "a provenance tag and status": ask for status (standard or experimental) only | ADR-019 |
| design-system | `get-started/contribute-to-the-design-kit.mdx` | Description says "How the kit forum decides…", left over from the synchronous model | ADR-053 |
| design-system | `get-started/maintain-the-design-kit.mdx` | Replace "[X working days]" with the agreed review deadline | ADR-053 |
| design-system | `get-started/maintain-the-design-kit.mdx` | Name the core team and quarterly debt owners | ADR-053 |
| design-system | `decisions/target-three-workflows` | Call them routes; route 3 = "engineers adding components to an existing product"; "Claude skill/setup" → agent skill/setup; Figma not supported rather than "not a focus for now" | ADR-050, ADR-004, ADR-048 |
| design-system | `decisions/*` (IDR-007 to ADR-054) | Change status from "proposal" to accepted | ADR-055 |
| component-library | `docs/architecture/decisions/0002`–`0011` | Change status from "Proposed" to Accepted | ADR-055 |
| component-library | `0011-accessibility-tests.md` | "WCAG 2.0" → "WCAG 2.2 AA"; heading "10." → "11." | ADR-045 |
| component-library | `CONTRIBUTING.md` | "WCAG 2.0 criteria" → "WCAG 2.2 AA" | ADR-045 |

---

## Number map

IDs were assigned in page order on 2 October 2026, with ADR- and IDR- numbered separately. They replace the DK- numbers assigned earlier the same day, which are listed here so older references can be followed. Source IDs are the numbers used in each source. The decision record draft used its own ADR- and IDR- numbers, which do not match the current ones, so they are shown as Draft ADR- and Draft IDR-. SITE- numbers were only ever used in this wiki; the site page lists its seven decisions without numbers. Draft ADR-009 was removed from the draft before reconciliation and has no ID; its principle is in IDR-004.

| ID | DK (earlier on 2 Oct) | Source ID | Source | Title |
|---|---|---|---|---|
| IDR-001 | DK-001 | SITE-1 | Design kit site | We'll brand products according to the needs of their users |
| IDR-002 | DK-012 | DS-001 | Design-system repo | The i.AI brand is a corporate brand and is not applied to product interfaces |
| IDR-003 | DK-013 | DS-002 | Design-system repo | Products are branded either GOV.UK or a government department |
| ADR-001 | DK-002 | SITE-2 | Design kit site | We'll use an adapted version of the GOV.UK Design System |
| ADR-002 | DK-003 | SITE-3 | Design kit site | We'll only extend the GOV.UK Design System where necessary |
| ADR-003 | DK-004 | SITE-4 | Design kit site | We'll optimise the Design Kit for use by AI agents as well as humans |
| ADR-004 | DK-005 | SITE-5 | Design kit site | We'll optimise the Design Kit for designing in code, not Figma |
| ADR-005 | DK-006 | SITE-6 | Design kit site | We'll provide lightweight framework wrappers around plain HTML |
| ADR-006 | DK-039 | Draft ADR-011 | Decision record draft (or added 2 Oct 2026) | Component library architecture: Web Components with a React wrapper |
| ADR-007 | DK-007 | SITE-7 | Design kit site | We'll assume that the Design Kit will not have a dedicated team |
| IDR-004 | DK-008 | Draft ADR-018 | Decision record draft (or added 2 Oct 2026) | Three brands: how each brand looks |
| IDR-005 | DK-009 | Draft ADR-019 | Decision record draft (or added 2 Oct 2026) | Typeface by brand |
| IDR-006 | DK-010 | Draft ADR-027 | Decision record draft (or added 2 Oct 2026) | Brand is the product name, header, footer, typeface, brand colour and logo |
| IDR-007 | DK-011 | DS-003 | Design-system repo | Brand is the product name, header, font, brand colour and logo |
| ADR-008 | DK-014 | Draft ADR-025 | Decision record draft (or added 2 Oct 2026) | Extend GOV.UK by adding, built from what already exists |
| ADR-009 | DK-015 | DS-005 | Design-system repo | We will adapt GOV.UK Frontend to meet our needs |
| ADR-010 | DK-016 | DS-004 | Design-system repo | We will use GOV.UK Frontend as our basis |
| ADR-011 | DK-017 | DS-006 | Design-system repo | We will document where we have departed from GOV.UK Frontend and why |
| ADR-012 | DK-018 | Draft ADR-006 | Decision record draft (or added 2 Oct 2026) | Deviations recorded against fixed minimum fields |
| ADR-013 | DK-019 | DS-007 | Design-system repo | We will record deviations as answers to pain points rather than starting places for products |
| ADR-014 | DK-020 | Draft ADR-001 | Decision record draft (or added 2 Oct 2026) | All adapted components are easily reversible to GDS |
| ADR-015 | DK-021 | Draft ADR-002 | Decision record draft (or added 2 Oct 2026) | Bespoke components will remain in any conversion to full GDS |
| ADR-016 | DK-022 | Draft ADR-007 | Decision record draft (or added 2 Oct 2026) | New components will be standalone as part of the i.AI kit |
| ADR-017 | DK-023 | Draft ADR-008 | Decision record draft (or added 2 Oct 2026) | Target GOV.UK Frontend v6.5.0 |
| ADR-018 | DK-024 | Draft ADR-004 | Decision record draft (or added 2 Oct 2026) | Theme with tokens (CSS variables), not hardcoded values |
| ADR-019 | DK-025 | Draft ADR-029 | Decision record draft (or added 2 Oct 2026) | Components are standard or experimental |
| ADR-020 | DK-026 | Draft ADR-005 | Decision record draft (or added 2 Oct 2026) | Every component carries a provenance tag |
| ADR-021 | DK-027 | Draft ADR-013 | Decision record draft (or added 2 Oct 2026) | The kit site declares what is canonical and what is derived |
| ADR-022 | DK-028 | DS-008 | Design-system repo | We will develop our own component library based on GOV.UK Frontend |
| ADR-023 | DK-038 | Draft ADR-020 | Decision record draft (or added 2 Oct 2026) | Component library ships as an npm package |
| ADR-024 | DK-029 | Draft ADR-031 | Decision record draft (or added 2 Oct 2026) | Does the frontend package bundle GOV.UK Frontend, or hold only the i.AI extensions? |
| ADR-025 | DK-030 | Draft ADR-012 | Decision record draft (or added 2 Oct 2026) | Combine GOV.UK and i.AI CSS and JS into individual files |
| ADR-026 | DK-031 | DS-009 | Design-system repo | We will hold single CSS and JS files that work with HTML as a basis of the component library |
| ADR-027 | DK-032 | CL-0002 | Component-library repo | One npm package for central CSS and JS |
| ADR-028 | DK-033 | Draft ADR-032 | Decision record draft (or added 2 Oct 2026) | Which frameworks does the component library support? |
| ADR-029 | DK-034 | Draft ADR-033 | Decision record draft (or added 2 Oct 2026) | Are i.AI projects built in Astro? |
| ADR-030 | DK-035 | DS-010 | Design-system repo | Lightweight framework-specific wrappers |
| ADR-031 | DK-036 | CL-0003 | Component-library repo | Light framework packages |
| ADR-032 | DK-037 | Draft ADR-015 | Decision record draft (or added 2 Oct 2026) | Component library: React is the first framework to support, Svelte later |
| ADR-033 | DK-040 | Draft ADR-010 | Decision record draft (or added 2 Oct 2026) | Component library to start with HTML |
| ADR-034 | DK-041 | Draft ADR-016 | Decision record draft (or added 2 Oct 2026) | Component library: import structure |
| ADR-035 | DK-042 | CL-0001 | Component-library repo | Record architecture decisions |
| ADR-036 | DK-043 | CL-0004 | Component-library repo | Gallery folder for working in and testing components |
| ADR-037 | DK-044 | CL-0005 | Component-library repo | Test driven, agent assisted authoring |
| ADR-038 | DK-045 | CL-0006 | Component-library repo | Match GOV.UK tests |
| ADR-039 | DK-046 | CL-0007 | Component-library repo | i.AI variant tests |
| ADR-040 | DK-047 | CL-0008 | Component-library repo | Match expected HTML tests for new components |
| ADR-041 | DK-048 | CL-0009 | Component-library repo | Behavioural Playwright tests for new components |
| ADR-042 | DK-049 | CL-0010 | Component-library repo | Visual regression tests |
| ADR-043 | DK-050 | CL-0011 | Component-library repo | Accessibility tests |
| ADR-044 | DK-051 | Draft ADR-034 | Decision record draft (or added 2 Oct 2026) | Which class prefix do i.AI additions use? |
| ADR-045 | DK-052 | Draft ADR-035 | Decision record draft (or added 2 Oct 2026) | Components meet WCAG 2.2 AA |
| ADR-046 | DK-053 | Draft ADR-017 | Decision record draft (or added 2 Oct 2026) | Agents read GitHub directly; no MCP for now |
| ADR-047 | DK-054 | Draft ADR-023 | Decision record draft (or added 2 Oct 2026) | The kit is called the i.AI Design Kit |
| ADR-048 | DK-055 | Draft ADR-024 | Decision record draft (or added 2 Oct 2026) | Multiple routes into the kit, never AI-only |
| ADR-049 | DK-056 | Draft IDR-001 | Decision record draft | Design-to-build follows a six-step workflow |
| ADR-050 | DK-057 | DS-012 | Design-system repo | We will target the three routes used in i.AI |
| ADR-051 | DK-058 | Draft IDR-015 | Decision record draft | Design-to-build workflows and the three routes the kit serves |
| ADR-052 | DK-059 | Draft IDR-004 | Decision record draft | All three design-to-build workflows are formally supported |
| IDR-008 | DK-060 | Draft IDR-016 | Decision record draft | Content principles for the kit |
| IDR-009 | DK-061 | Draft ADR-028 | Decision record draft (or added 2 Oct 2026) | Information density is solved per product through layout patterns |
| IDR-010 | DK-062 | Draft ADR-003 | Decision record draft (or added 2 Oct 2026) | Tighter spacing and higher information density |
| IDR-011 | DK-063 | Draft ADR-030 | Decision record draft (or added 2 Oct 2026) | One thing per page in app-style products |
| IDR-012 | DK-064 | Draft IDR-009 | Decision record draft | Horizontal layout option |
| IDR-013 | DK-065 | Draft IDR-012 | Decision record draft | External public page and internal app structure |
| IDR-014 | DK-066 | Draft IDR-013 | Decision record draft | Navigation below the header is tailored to each product |
| IDR-015 | DK-067 | Draft IDR-002 | Decision record draft | Toggle omits disabled states |
| IDR-016 | DK-068 | Draft IDR-003 | Decision record draft | Toggle built on an accessible pattern with a precedent |
| IDR-017 | DK-069 | Draft IDR-005 | Decision record draft | Card prominence and interactivity are independent axes |
| IDR-018 | DK-070 | Draft IDR-006 | Decision record draft | Clickable cards fill on hover |
| IDR-019 | DK-071 | Draft IDR-007 | Decision record draft | Card link treatment |
| IDR-020 | DK-072 | Draft IDR-008 | Decision record draft | Card icons are introduced in markup |
| IDR-021 | DK-073 | Draft IDR-010 | Decision record draft | Adapted components: subtle variants |
| IDR-022 | DK-074 | Draft IDR-014 | Decision record draft | Tertiary button built from existing styles |
| IDR-023 | DK-075 | Draft IDR-011 | Decision record draft | Adapted components: buttons |
| ADR-053 | DK-076 | Draft ADR-021 | Decision record draft (or added 2 Oct 2026) | Federated, high-trust contribution model |
| ADR-054 | DK-077 | DS-013 | Design-system repo | We will design a maintenance model that does not require a dedicated team |
| ADR-055 | DK-078 | Draft ADR-036 | Decision record draft (or added 2 Oct 2026) | Current decisions are accepted as of 2 October 2026 |
| ADR-056 | DK-079 | Draft ADR-037 | Decision record draft (or added 2 Oct 2026) | One numbering scheme for all decisions |
| ADR-057 | DK-080 | Draft ADR-026 | Decision record draft (or added 2 Oct 2026) | The site carries product-team decisions; the wiki indexes all decisions |
| ADR-058 | DK-083 | Draft ADR-022 | Decision record draft (or added 2 Oct 2026) | Decision record lives in the repo wiki |
| ADR-059 | DK-081 | DS-011 | Design-system repo | We will publish all guidance and rationale on the design kit website |
| ADR-060 | DK-082 | Draft ADR-014 | Decision record draft (or added 2 Oct 2026) | The kit is written once for both human and agent readers |

---

## Change history

| Topic | What changed | When | Now recorded in |
|---|---|---|---|
| Buttons | Rounded corners, blue primary, light blue secondary (repo record "Buttons" and IDR-023) → repo record deleted → tertiary button built from existing styles | 24 Aug → 7 Sept (IDR-022) → 9 Sept (repo record deleted) | IDR-022 |
| Deviation example | "Should not start with a side navigation" → "should not start with a two panel layout" | 15 Sept → 18 Sept | ADR-013 |
| Component authoring | Generator scripts producing framework versions from HTML-like source → AI-assisted authoring backed by tests | Before 18 Sept → 18 Sept | ADR-037 |
| Brands | Two brands, GOV.UK or department, with no i.AI product brand (IDR-002, IDR-003) → three brands including i.AI (IDR-004) → published as IDR-001; IDR-004's scope aligned to IDR-001 | 4/15 Sept → 23 Sept → 29 Sept → 2 Oct | IDR-001, IDR-004 |
| i.AI products and the corporate brand | Corporate brand not applied to products (IDR-002) → i.AI products do not need to align with the corporate brand → i.AI-branded products feel part of the corporate brand family, using selected elements | 4/15 Sept → 23 Sept → 2 Oct | IDR-004 |
| i.AI header | Black masthead → light header with the i.AI logo | 23 Sept | IDR-004 |
| i.AI brand colours | Pink and black → pink only | 23 Sept → 24 Sept | IDR-004 |
| Departmental header | Crest swap only → generic header, black by default, recoloured to the department's colour on request | 4 Sept → 23 Sept | IDR-004 |
| Adapt or add | Adapt GOV.UK for three pain points (repo record, deleted 15 Sept) → extend by adding, styles fixed (ADR-008) → "adapt and extend" (ADR-009) → adapted version that adds, changing styles only for brand (ADR-001, ADR-002) | 24 Aug → 4/7 Sept → 15 Sept → 29 Sept | ADR-002, ADR-008 |
| Workflows, routes and Figma | Three research workflows supported (ADR-052) + three user paths (4 Sept) → "not supporting Figma or the Prototype Kit" softened to "not focusing on for now" (ADR-050) → workflows and routes merged (ADR-051) → "We won't support Figma" (ADR-004) → routes only, Figma not supported by the kit | Aug / 4 Sept → 15 Sept → Oct draft → 29 Sept → 2 Oct | ADR-050, ADR-004 |
| Governance model | Fortnightly synchronous group with rotating roles (Foundation vision paper) → federated, asynchronous PR review (ADR-053) → repo still describes a regular open session (ADR-054 first draft) → Slack channel and PR model (ADR-054) → no dedicated team (ADR-007), with a part-time core team, fortnightly scan and quarterly debt time in the site guidance | Aug → 7 Sept → 15 Sept → 16 Sept → 29 Sept | ADR-007, ADR-053 |
| Component architecture and distribution | Web Components core with a React wrapper first (ADR-006, ADR-032) → generator from one HTML source, copied into repos with npx → npm package (ADR-022) → generator dropped for AI-assisted authoring with tests; central package plus one per framework (ADR-027, ADR-031, ADR-037) → published as wrappers around plain HTML (ADR-005) | Aug → 4 Sept → 4/15 Sept → 18 Sept → 29 Sept | ADR-022, ADR-027, ADR-037, ADR-005 |
| Frameworks | React first, Svelte later (ADR-032) → React, Svelte, Solid, Web Components (ADR-030) → plus Astro (ADR-031) → published without Astro (ADR-005); code has Astro and no Web Components | Aug → 15 Sept → 18 Sept → 29 Sept | ADR-028 (to decide) |
| Spacing and density | Tighter spacing for every brand (IDR-010) → stock spacing, density solved per product through patterns | Aug → 2 Oct | IDR-009 |
| Component labels | Provenance tags As-is, Adapted, New (ADR-020) → standard (no label) or experimental (labelled) | Aug → date to confirm | ADR-019 |
| One thing per page | Pain point in the repo record "Adapt the GOV.UK Design System" → record deleted, no decision → reopened as a decision to make | 24 Aug → 15 Sept → 2 Oct | IDR-011 |
| What counts as brand | Header, font, brand colour and logo, "nothing else" (IDR-007 first draft) → product name added (IDR-007) → "mainly" header, typeface, primary colour and logo (IDR-004) → closed list of six, adding the footer (IDR-006) | 15 Sept → 15 Sept → 23 Sept → 2 Oct | IDR-006 |
| Typeface for i.AI products | Unresolved → Helvetica Neue proposed → compare Helvetica Neue with Inter → Inter | Aug → 23 Sept → 24 Sept | IDR-005 |
| GDS Transport | "Cannot be used" → use GOV.UK Frontend defaults → use only on the GOV.UK domain | 23 Sept → 24 Sept → Oct 2026 | IDR-005 |
| Location of the decision record | Site navigation → full record in the repo wiki → subpage of Principles → repo wiki → seven product-team decisions on the site, wiki as index over both repos | Aug → 23 Sept → 24 Sept and 29 Sept → Oct → 2 Oct | ADR-057 |
| GOV.UK reference | "GOV.UK Design System" → "GOV.UK Frontend" in ADR-010 and ADR-011 | 15 Sept | ADR-010, ADR-011 |

---

## Still to decide or confirm

All conflicts between sources have been worked through (see the [Resolution log](#resolution-log)). These items were left for someone else to decide or confirm:

| Item | Status | Suggested owner |
|---|---|---|
| IDR-011 — One thing per page in app-style products | To decide | Design |
| ADR-024 — Does the frontend package bundle GOV.UK Frontend? | To decide | Component library engineers |
| ADR-028 — Which frameworks the component library supports | To decide | Component library engineers |
| ADR-029 — Are i.AI projects built in Astro? | To confirm | Engineering |
| ADR-033 — Does the copy-and-paste HTML route still apply? | To confirm | Engineering |
| ADR-017 — Pin GOV.UK Frontend at a minimum of 6.5.0, or allow any v6? | Open | Component library engineers |
| ADR-044 — Which class prefix i.AI additions use | To decide | Component library engineers |
| ADR-019 — Date the provenance tags were replaced by standard and experimental | To confirm | Design |
| IDR-019 — Whether "Layer 2" still means anything without the old brand categories | To check | Design |
| ADR-055 — How future decisions move from proposal to accepted | Open | Design and engineering leads |
