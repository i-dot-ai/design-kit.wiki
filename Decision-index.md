# Decision index

## Summary

| ID | Decision | Status | Source |
|---|---|---|---|
| [DS-004](#ds-004--we-will-use-govuk-frontend-as-our-basis) | We will use GOV.UK Frontend as our basis | Proposal | Design-system repo |
| [DS-006](#ds-006--we-will-document-where-we-have-departed-from-govuk-frontend-and-why) | We will document where we have departed from GOV.UK Frontend and why | Proposal | Design-system repo |
| [ADR-006](#adr-006--deviations-recorded-against-fixed-minimum-fields) | Deviations recorded against fixed minimum fields | ACCEPTED | Decision record draft |
| [DS-007](#ds-007--we-will-record-deviations-as-answers-to-pain-points-rather-than-starting-places-for-products) | We will record deviations as answers to pain points rather than starting places for products | Proposal | Design-system repo |
| [ADR-001](#adr-001--all-adapted-components-are-easily-reversible-to-gds) | All adapted components are easily reversible to GDS ⚠ | ACCEPTED | Decision record draft |
| [ADR-002](#adr-002--bespoke-components-will-remain-in-any-conversion-to-full-gds) | Bespoke components will remain in any conversion to full GDS | ACCEPTED | Decision record draft |
| [ADR-007](#adr-007--new-components-will-be-standalone-as-part-of-the-iai-kit) | New components will be standalone as part of the i.AI kit | ACCEPTED | Decision record draft |
| [ADR-008](#adr-008--target-govuk-frontend-v650) | Target GOV.UK Frontend v6.5.0 | ACCEPTED | Decision record draft |
| [ADR-004](#adr-004--theme-with-tokens-css-variables-not-hardcoded-values) | Theme with tokens (CSS variables), not hardcoded values ⚠ | ACCEPTED | Decision record draft |
| [ADR-005](#adr-005--every-component-carries-a-provenance-tag) | Every component carries a provenance tag ⚠ | ACCEPTED | Decision record draft |
| [ADR-013](#adr-013--the-kit-site-declares-what-is-canonical-and-what-is-derived) | The kit site declares what is canonical and what is derived ⚠ | ACCEPTED | Decision record draft |
| [DS-008](#ds-008--we-will-develop-our-own-component-library-based-on-govuk-frontend) | We will develop our own component library based on GOV.UK Frontend | Proposal | Design-system repo |
| [ADR-010](#adr-010--component-library-to-start-with-html) | Component library to start with HTML ⚠ | ACCEPTED | Decision record draft |
| [ADR-016](#adr-016--component-library-import-structure) | Component library: import structure | ACCEPTED | Decision record draft |
| [CL-0001](#cl-0001--record-architecture-decisions) | Record architecture decisions | Accepted | Component-library repo |
| [CL-0004](#cl-0004--gallery-folder-for-working-in-and-testing-components) | Gallery folder for working in and testing components ⚠ | Proposed | Component-library repo |
| [CL-0005](#cl-0005--test-driven-agent-assisted-authoring) | Test driven, agent assisted authoring ⚠ | Proposed | Component-library repo |
| [CL-0006](#cl-0006--match-govuk-tests) | Match GOV.UK tests | Proposed | Component-library repo |
| [CL-0007](#cl-0007--iai-variant-tests) | i.AI variant tests ⚠ | Proposed | Component-library repo |
| [CL-0008](#cl-0008--match-expected-html-tests-for-new-components) | Match expected HTML tests for new components | Proposed | Component-library repo |
| [CL-0009](#cl-0009--behavioural-playwright-tests-for-new-components) | Behavioural Playwright tests for new components | Proposed | Component-library repo |
| [CL-0010](#cl-0010--visual-regression-tests) | Visual regression tests | Proposed | Component-library repo |
| [CL-0011](#cl-0011--accessibility-tests) | Accessibility tests ⚠ | Proposed | Component-library repo |
| [ADR-017](#adr-017--agents-read-github-directly-no-mcp-for-now) | Agents read GitHub directly; no MCP for now | ACCEPTED | Decision record draft |
| [ADR-023](#adr-023--the-kit-is-called-the-iai-design-kit) | The kit is called the i.AI Design Kit | ACCEPTED | Decision record draft |
| [ADR-024](#adr-024--multiple-routes-into-the-kit-never-ai-only) | Multiple routes into the kit, never AI-only ⚠ | ACCEPTED | Decision record draft |
| [IDR-001](#idr-001--design-to-build-follows-a-six-step-workflow) | Design-to-build follows a six-step workflow | PROPOSED | Decision record draft |
| [IDR-016](#idr-016--content-principles-for-the-kit) | Content principles for the kit | ACCEPTED | Decision record draft |
| [IDR-009](#idr-009--horizontal-layout-option) | Horizontal layout option | ACCEPTED | Decision record draft |
| [IDR-012](#idr-012--external-public-page-and-internal-app-structure) | External public page and internal app structure ⚠ | ACCEPTED | Decision record draft |
| [IDR-013](#idr-013--navigation-below-the-header-is-tailored-to-each-product) | Navigation below the header is tailored to each product ⚠ | ACCEPTED | Decision record draft |
| [IDR-002](#idr-002--toggle-omits-disabled-states) | Toggle omits disabled states | ACCEPTED | Decision record draft |
| [IDR-003](#idr-003--toggle-built-on-an-accessible-pattern-with-a-precedent) | Toggle built on an accessible pattern with a precedent | ACCEPTED | Decision record draft |
| [IDR-005](#idr-005--card-prominence-and-interactivity-are-independent-axes) | Card prominence and interactivity are independent axes | PROPOSED | Decision record draft |
| [IDR-006](#idr-006--clickable-cards-fill-on-hover) | Clickable cards fill on hover | ACCEPTED | Decision record draft |
| [IDR-007](#idr-007--card-link-treatment) | Card link treatment | ACCEPTED | Decision record draft |
| [IDR-008](#idr-008--card-icons-are-introduced-in-markup) | Card icons are introduced in markup | ACCEPTED | Decision record draft |
| [IDR-010](#idr-010--adapted-components-subtle-variants) | Adapted components: subtle variants ⚠ | ACCEPTED | Decision record draft |
| [IDR-014](#idr-014--tertiary-button-built-from-existing-styles) | Tertiary button built from existing styles | PROPOSED | Decision record draft |
| [IDR-011](#idr-011--adapted-components-buttons) | Adapted components: buttons | SUPERSEDED by IDR-014 | Decision record draft |

⚠ means one clause is pending a decision that is held back.

---

## GOV.UK Frontend as the basis

### DS-004 — We will use GOV.UK Frontend as our basis
Status: Proposal · Date: 4 September 2026 · Source: design-system repo, `build-from-govuk-frontend-first`

**Context.** GOV.UK Frontend carries years of work on usability and accessibility, and gives products a familiar government feel that people trust. Starting from it means we do not repeat design work that has already been done, and it makes handing a product to another government department easier.

It also means we avoid significant maintenance work involved in starting a design system from scratch.

It was felt that third party component libraries often have accessibility gaps which would require an audit and regular checks.

**Decision.** We will use GOV.UK Frontend as our basis.

**Consequences.** We will need a system to keep track of changes that happen to GOV.UK Frontend.

**Related.** ADR-001, ADR-008, CL-0006.

**History.** First drafted on 15 September 2026 as "We will build from the GOV.UK Frontend first", then retitled and expanded the same day. Together with DS-005, it replaced the record "Adapt the GOV.UK Design System" of 24 August 2026 (see [Held back for resolution](#held-back-for-resolution)).

### DS-006 — We will document where we have departed from GOV.UK Frontend and why
Status: Proposal · Date: 4 September 2026 · Source: design-system repo, `document-departures-from-govuk`

**Context.** Our starting point is GOV.UK, and we only move away from it when we need to.

Writing down each departure, and the reason for it, keeps a clear record of why a product differs from GOV.UK and helps others facing the same problem.

**Decision.** We will document where we have departed from GOV.UK Frontend and why.

**Related.** ADR-006 sets the fields each departure is recorded against. DS-007.

**History.** Originally referred to "the GOV.UK Design System"; changed to "GOV.UK Frontend" on 15 September 2026.

### ADR-006 — Deviations recorded against fixed minimum fields
Status: ACCEPTED · Date: August 2026 · Source: decision record draft

**Context.** Deviations recorded inconsistently cannot be aggregated, and aggregation is the entire point.

**Decision.** Every departure from an established GOV.UK pattern is recorded against four fixed fields:
- the GOV.UK pattern departed from
- what the product needed that the pattern did not provide
- what was built instead
- what would need to be true to promote it to a general pattern

**Options considered.** Free-text notes · Fixed fields · Fields plus a severity rating.

**Rationale.** Accumulated deviations are the evidence base for defining emerging AI design patterns later. Without a consistent shape, that future work starts from opinion. The fourth field is what makes the record forward-looking rather than an apology log.

**Consequences.** Discipline cost at the point of deviation, when the team is mid-build and least inclined to write things down. If the record is not kept, the deferred AI patterns phase loses its foundation.

**Related.** DS-006, DS-007.

### DS-007 — We will record deviations as answers to pain points rather than starting places for products
Status: Proposal · Date: 4 September 2026 · Source: design-system repo, `deviations-as-answers-to-pain-points`

**Context.** GOV.UK Frontend has been designed with ease of use as a grounding principle. Therefore, we only want to deviate from this where there is a real benefit to the usability of our apps.

There often can be real benefits to the friction caused by trying to make a complex product work with GOV.UK Frontend in that simplifying the overall experience to work within GOV.UK can often bring the best benefits to the user.

However, as stated in DS-005, we have a slightly different user base and will need to deviate at times. We also don't want to repeat design work where it has already been done in i.AI.

**Decision.** We will record departures as answers to pain points rather than as starting places for products. For example, a product should not start with a two panel layout, but can use one if a linear flow is making the app less usable.

**Related.** DS-006, ADR-006, IDR-009.

**History.** On 18 September 2026 the example changed from "a product should not start with a side navigation, but can use one if a page is becoming too crowded" to the two panel layout example above.

### ADR-001 — All adapted components are easily reversible to GDS
Status: ACCEPTED · Date: August 2026, clarified October 2026 · Source: decision record draft

**Context.** Products must support three target states: standing alone as i.AI, handed over as a GOV.UK product, handed over for a department's own adaptation. Keeping all functionality built off GDS Frontend means moving between these states is technically easy and quick.

**Decision.** Build entirely off GDS Frontend. Keep branding differences limited to header, font and brand colour changes. Keep changes as small as possible. Removing any adapted CSS, i.e. deleting every extension class, returns valid stock GOV.UK markup with no further edits required.

**Options considered.** Fork GOV.UK Frontend · Wrap and layer, preserving markup and class names · Compose from primitives with a separate token layer.

**Rationale.** Forking is bad for handover and maintenance. Wrapping keeps standard markup and class names intact, so a receiving team can strip the layer without a migration project. The same token layer that lets us re-theme lets them re-theme back to standard — which is why this decision resolves theming and handover together.

**Consequences.** This is the governing principle. It constrains every component build: no markup changes, no class renames, no structural departures from stock. "No further edits" is the exacting part.

**Clarification October 2026.** This decision governs components. Page layout and navigation are patterns built from stock components and are outside its scope (see IDR-009 and IDR-013).

> **Pending (what counts as brand).** DS-003 also counts the product name and logo as brand. The list of "branding differences" above will follow whichever definition is agreed.

### ADR-002 — Bespoke components will remain in any conversion to full GDS
Status: ACCEPTED · Date: August 2026 · Source: decision record draft

**Context.** Otherwise when products move from i.AI to full GOV.UK they will break. Stating it without the limit would be a false promise to receiving departments. This is already being followed in Extract with the map component.

**Decision.** Where GOV.UK Frontend defines no equivalent component (e.g. a chart component), if a product is moving from i.AI to full GOV.UK, the component will have to remain as is.

**Options considered.** Claim reversibility universally · State the floor explicitly · Restrict the set to components with GOV.UK equivalents.

**Rationale.** Restricting the set defeats the purpose — new and novel work is the point.

**Consequences.** A receiving department stripping the layer gets valid stock markup for As-is and Adapted components, and New components as they are. They inherit those or replace them. This should be stated in handover, not discovered. Current instances: toggle and card.

### ADR-007 — New components will be standalone as part of the i.AI kit
Status: ACCEPTED · Date: August 2026 · Source: decision record draft

**Context.** The proof of concept with the card component's original build took DfE Frontend as its base. Removing a dependency on a base design system changes the component's architectural character.

**Decision.** Where a new component is needed and found to have been built by another department, the styles and JS will be copied into our system rather than adding that department's design system as a dependency.

**Options considered.** Extend the initial design system's component · Build standalone component · Wait for a GOV.UK Frontend component.

**Rationale.** More dependencies means more tracking and maintenance required. Implementing changes to multiple base systems would complicate implementation.

**Consequences.** This eliminates reversibility by subtraction as an architectural guarantee for the card. There is no upstream layer to strip back to. A receiving department gets a component that is ours, not an adaptation from another design system. This is the clearest live instance of the floor described in ADR-002, and it is a genuine cost, not a technicality.

### ADR-008 — Target GOV.UK Frontend v6.5.0
Status: ACCEPTED · Date: August 2026 · Source: decision record draft

**Context.** Extends specific class names and variables which are version-bound.

**Decision.** The kit targets GOV.UK Frontend v6, specifically v6.5.0, and will set up automated tests to highlight when to bump versions.

**Options considered.** Pin to a version · Support a range · Track latest.

**Rationale.** This keeps the benefit of exploiting the maintenance work that goes on with GOV.UK Frontend.

**Consequences.** Products on earlier versions may require some refactoring if upgrading to the i.AI design kit. Jonny to verify which version each of the eight repos is on. Until that is known, the adoption cost in the impact estimate is unevidenced. However, it is expected to be minimal.

**Related.** CL-0006 provides the automated version check.

---

## Theming and provenance

### ADR-004 — Theme with tokens (CSS variables), not hardcoded values
Status: ACCEPTED · Date: August 2026 · Source: decision record draft

**Context.** Themeability is only achievable if it is enforced from the first component. Retrofitting it means rebuilding everything.

**Decision.** All visual values live in design tokens and CSS variables. No component carries a hardcoded visual value. Do not update the original GOV.UK Frontend component variables.

**Options considered.** Tokens throughout · Tokens for colour only · Hardcode and refactor later.

**Rationale.** This is the architectural constraint that keeps the visual identity conversation open. If components carry no hardcoded values, identity decisions can be made later without rework, and nobody's decision has been pre-empted. Switching themes means only updating tokens.

We do not want to update the original GOV.UK Frontend components' variables, to avoid having to maintain them.

**Consequences.** Styles are global, components are local. Every component build must be checked against this or the guarantee erodes quietly, one hardcoded hex at a time.

Original GOV.UK Frontend uses the link-colour variable for a lot more than just link colours; we have to work within this when theming i.AI-branded products.

> **Pending (i.AI product brand).** The last consequence refers to "i.AI-branded products". It depends on whether an i.AI product brand exists.

### ADR-005 — Every component carries a provenance tag
Status: ACCEPTED · Date: August 2026 · Source: decision record draft

**Context.** A receiving department needs to know, per component, what they are inheriting and what stripping the layer would leave.

**Decision.** Every component in the set carries one of three provenance tags:
- As-is — GOV.UK Frontend defines it, values unchanged
- Adapted — GOV.UK Frontend defines it, values changed
- New — GOV.UK Frontend does not define it

**Options considered.** No tagging · Binary GOV.UK / Not GOV.UK · Three routes.

**Rationale.** The binary version does not account for components with a variant class or purely visual updates but would work perfectly with no edits in full GOV.UK. Three routes also give the extension mechanism something to be tested against.

**Consequences.** Tags must be maintained as GOV.UK Frontend changes upstream. A component tagged New today becomes Adapted when GOV.UK ships an equivalent, and nothing currently watches for that.

> **Pending (adapt or extend; class prefix).** Whether "Adapted" (values changed) remains a category depends on the adapt-or-extend decision. How tags relate to class prefixes (`govuk-` or `iai-`) depends on the class prefix decision.

### ADR-013 — The kit site declares what is canonical and what is derived
Status: ACCEPTED · Date: August 2026, updated October 2026 · Source: decision record draft

**Context.** ADR-014 names the site as the source of truth. That claim is worthless unless a reader arriving at a copy can tell it is a copy. The kit will exist at once in a design tool, in a package across eight repos, in pasted markup, in generated agent views, and in prototypes. Each looks authoritative in isolation. People resolve this by asking someone; agents cannot, and will treat a stale vendored copy as current.

**Decision.** The kit site states on the site itself what is canonical, what is derived, and where each derived copy comes from. Provenance is published per artefact, not assumed.

**Options considered.** Rely on convention · A single statement of canonical status on the front page · Per-artefact provenance published on the site · Machine-verifiable version stamps embedded in distributed artefacts.

**Rationale.** Convention fails the moment someone outside the team encounters the kit, which is the handover case. A front-page statement does not help a reader who arrived at a component page or a vendored file. Per-artefact provenance answers the question where it arises. Version stamps are the stronger form and the target state, deferred only because they are a property of the distribution mechanism, which is not yet decided. This extends ADR-005: provenance tagging says what you inherit relative to GOV.UK Frontend; this says what you are looking at relative to the kit.

**Consequences.** The site becomes the register of where the kit legitimately lives, and nothing currently keeps that register accurate. Publishing provenance makes drift visible — a repo that is behind is publicly behind. Copy-paste distribution becomes the weakest route, since pasted markup carries no provenance and cannot be traced.

**Update October 2026.** The distribution mechanism is now decided: an npm package (DS-008). Version stamps can move from target state to implementation. While research is under way there are two sites: the GOV.UK Prototype Kit site on Heroku is a research prototype, not canonical, and is the reference for updating the live kit site.

> **Pending (distribution history; where decisions live).** How ADR-020 is recorded alongside DS-008 and CL-0002 is still being settled. The npm package itself is settled in DS-008. The context refers to ADR-014, which is held back with the question of where decisions live.

---

## Component library

### DS-008 — We will develop our own component library based on GOV.UK Frontend
Status: Proposal · Date: 4 September 2026 · Source: design-system repo, `develop-own-component-library`

**Context.** The branding and design decisions previously state many reasons for using GOV.UK Frontend as a basis. This should include the component library.

However, as DS-005 mentions, we will need to extend GOV.UK Frontend. This includes adding extra components. Research into the components currently used across i.AI identified components already not covered.

One barrier to using GOV.UK components previously has been complexity in using components in frontend languages other than Nunjucks or plain HTML.

**Decision.** We will develop our own component library, based on GOV.UK Frontend and published as an npm package for the languages used in i.AI and recommended by i.AI frontend engineers.

**Consequences.** We need to establish the technical approach to our component library. See DS-009 and DS-010 (both held back for resolution).

**History.** First drafted on 15 September 2026 as "published as an npm package"; "for the languages used in i.AI and recommended by i.AI frontend engineers" was added the same day.

### ADR-010 — Component library to start with HTML
Status: ACCEPTED · Date: August 2026 · Source: decision record draft

**Context.** We need to decide which frameworks the component library supports, because that choice drives how the library is built and architected.

**Decision.** The components in the library will start as pure HTML. New components must be made so that someone can copy and paste the HTML markup in the same way that GOV.UK works now.

**Rationale.** This came out of a discussion with the rest of the Engineering team that using HTML was a preferable way of working for them. It also allows for simpler wrappers in frameworks later and is more of a continuation of how GOV.UK Frontend currently works.

**Consequences.** Frontend expertise is probably needed for adding new components to the design kit. However, we may be able to look at Claude skills to help with this.

> **Pending (distribution history).** Whether the copy-and-paste route still applies alongside the npm package. CL-0002 and CL-0008 suggest it does.

### ADR-016 — Component library: import structure
Status: ACCEPTED · Date: August 2026 · Source: decision record draft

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

### CL-0001 — Record architecture decisions
Status: Accepted · Date: 18 September 2026 · Source: component-library repo, `0001-record-architecture-decisions.md`

**Context.** We need to record the architectural decisions made on this project.

**Decision.** We will use Architecture Decision Records, as [described by Michael Nygard](http://thinkrelevance.com/blog/2011/11/15/documenting-architecture-decisions).

### CL-0004 — Gallery folder for working in and testing components
Status: Proposed · Date: 18 September 2026 · Source: component-library repo, `0004-gallery-for-working-in-and-tests.md`

**Context.** Given that the final output of each component will be across 6 packages (the 5 frameworks and a central frontend package) we need a central place where someone can build a component.

We need somewhere we can build and immediately see the changes.

**Decision.** The gallery folder is an Astro project built using the cookie cutter and set up with the i.AI Design Kit to mirror how the component library will be used by i.AI.

**Consequences.** We need a good method for how to translate what is built in the gallery to the various package folders.

We ideally would want this gallery to have more accessible component builder functionality in the future so that more people can help build components.

> **Pending (frameworks).** "6 packages (the 5 frameworks…)" depends on the framework list (DS-010 lists four, CL-0003 lists five).

### CL-0005 — Test driven, agent assisted authoring
Status: Proposed · Date: 18 September 2026 · Source: component-library repo, `0005-test-driven-agent-assisted-authoring.md`

**Context.** Initial approaches to the component library were based on the idea of having generator scripts where authors could write HTML-like components and the 4 framework versions of those components could be deterministically generated from there. However, this quite quickly resulted in a complex syntax being developed to handle complex or even simple behavioural cases. Given that the complexity of the new components to be added is likely to grow this was considered unsustainable and a likely blocker to people adding to the library.

Quick testing showed that LLMs and agents were good at converting components across different frameworks.

**Decision.** It is understood that contributors will use AI to assist them in building and extending components. We will develop a robust testing framework to provide deterministic reliability that the components are delivering what we want.

**Consequences.** We need to develop a thorough test suite, testing principles and clear contribution guidelines to ensure that components added are good quality and fit for purpose.

**Related.** This records why the generator described in ADR-020 was dropped.

> **Pending (frameworks).** "The 4 framework versions" depends on the framework list.

---

## Testing

### CL-0006 — Match GOV.UK tests
Status: Proposed · Date: 18 September 2026 · Source: component-library repo, `0006-match-govuk-tests.md`

**Context.** CL-0005 states that we need to build a thorough test suite to ensure that AI made components are fit for purpose.

GOV.UK components come with a fixtures.json file which shows expected output according to which classes are on the components.

As we are building on top of GOV.UK we also need to check against updates to the components that come from GOV.UK.

**Decision.** We have built a set of tests which take the HTML and expected output for each GOV.UK component and maps the props that our components expect to achieve that output.

We have helper functions to normalise and use the data held in the `tests/src/matches-govuk-helpers/` folder.

Individual components can render examples in each framework and test that the output matches what is expected from the fixtures.json.

**Consequences.** This is fairly complex functionality to calculate expected outcome etc. However, it was thought that most new contributions to the component library will not be existing GOV.UK components as we have mapped all of them. Therefore it was ok to do as a one off effort in order to have the initial coverage.

This also serves as a direct check for when versions are bumped in GOV.UK.

**Related.** ADR-008.

### CL-0007 — i.AI variant tests
Status: Proposed · Date: 18 September 2026 · Source: component-library repo, `0007-i-ai-variant-tests.md`

**Context.** CL-0006 holds the test coverage for the GOV.UK expected output but we have added our own variant classes on GOV.UK and brand new components.

We need an easy way to test for this as this is expected to be a common thing to be updated in the component library.

**Decision.** We have an easy to configure `match i.ai variant classes` test which can be added for each component simply configuring the variant prop and the expected class:

```
export const iaiCheckboxesVariants: IaiVariant[] = [
    { name: "subtle", props: { subtle: true }, expectClass: "govuk-checkboxes--subtle" },
];
```

**Related.** IDR-010.

> **Pending (class prefix).** The example uses a `govuk-` prefix for an i.AI variant, while CL-0008 uses `iai-` for new components. No decision yet sets the prefix convention.

### CL-0008 — Match expected HTML tests for new components
Status: Proposed · Date: 18 September 2026 · Source: component-library repo, `0008-match-expected-html-tests.md`

**Context.** CL-0006 holds the test coverage for the GOV.UK expected output but we have and expect more new components to be added which are not in GOV.UK.

We need these tests to be easy and intuitive to author as we want a wide range of contributors to the components library and we expect new components to be the majority of the necessary additions.

**Decision.** We have made a `Matches i.AI expected HTML` model with helpers so that authors can write a single expected.html file like the following:

```
<div class="iai-toggle__item">
    <input class="iai-toggle__input" type="checkbox" role="switch" id="t" />
    <label class="govuk-label iai-toggle__label" for="t">Enable</label>
</div>
```

And assert that the frameworks all match this output. Alongside the variant tests in CL-0007 this should cover basic behaviour.

### CL-0009 — Behavioural Playwright tests for new components
Status: Proposed · Date: 18 September 2026 · Source: component-library repo, `0009-behavioural-playwright-tests.md`

**Context.** CL-0008 covers the expected output tests of our new components, however we still need tests to assert the expected behaviour of these components.

It is assumed that GOV.UK components have been properly tested so matching output alone should be enough, we do not need to test those components twice.

**Decision.** We will write Playwright tests asserting the expected behaviour of the components.

Each component will have a page per framework which renders the component in the gallery. Playwright can run the web server for the gallery and test there.

### CL-0010 — Visual regression tests
Status: Proposed · Date: 18 September 2026 · Source: component-library repo, `0010-visual-regression-tests.md`

**Context.** We have covered behaviour, HTML output tests but there's still a chance that CSS won't match or we get visual regressions in our components.

**Decision.** We will use the same test pages made for CL-0009 in the gallery and run Playwright visual regression tests on all components in all frameworks.

### CL-0011 — Accessibility tests
Status: Proposed · Date: 18 September 2026 · Source: component-library repo, `0011-accessibility-tests.md`

**Context.** We have a legal requirement for our products to be WCAG 2.0 compliant.

Raising accessibility standards across our products in i.AI is a major reason for the component library in the first place.

**Decision.** We will use the same test pages made for CL-0009 in the gallery and run Playwright axe accessibility tests on all frameworks and in all 4 main browsers.

> **Pending (accessibility standard).** The context says WCAG 2.0. IDR-003 cites WCAG 2.2 AA, which is understood to be the current requirement for public sector websites; to be confirmed. The source file is also headed "10." although it is decision 11.

---

## Agents, routes and naming

### ADR-017 — Agents read GitHub directly; no MCP for now
Status: ACCEPTED · Date: August 2026 · Source: decision record draft

**Context.** Agents need a way to reach the design kit content.

**Decision.** Agents get pointed directly to the design kit content in GitHub. Research an MCP only if needed for Figma.

**Options considered.** Creating an MCP which exposed the content of the design kit.

**Rationale.** Realised that using an MCP would involve getting a Claude agent to read an MCP which pointed to the content in GitHub. Can bypass this step and write skills to read GitHub directly. Also enables widest use, e.g. can be used in Claude. This has been tested and works well.

**Consequences.** Skills need to be developed and link with other efforts for centralised skills across i.AI.

### ADR-023 — The kit is called the i.AI Design Kit
Status: ACCEPTED · Date: 4 September 2026 · Source: decision record draft

**Context.** "Design system" carries preconceptions, for example that it restricts which colours people can use. The kit may do more or less than a design system.

**Decision.** The kit is named the i.AI Design Kit.

**Options considered.** i.AI Design System · i.AI Design Kit.

**Rationale.** A different word gives room to make it something new. The name can be changed later.

**Consequences.** The name can sound like a kit only for designers, so content must make clear it is for engineers too. The feedback channel is #iai-design-kit.

### ADR-024 — Multiple routes into the kit, never AI-only
Status: ACCEPTED · Date: 23 and 24 September 2026 · Source: decision record draft

**Context.** Teams want a starting point generated for them rather than assembling components by hand, but some people will not want to work through AI.

**Decision.** The kit always offers a non-AI route alongside the AI-assisted one. The AI-assisted route is packaged as a skill that teams import into the tools they already use. The skill first asks which brand the product carries, then generates a starting page. Individual components and patterns remain available directly on the site. Guidance is written for AI agents in general, tested with Claude but not specific to it.

**Options considered.** AI-assisted route only · Site and components only · Both.

**Rationale.** Teams said they want AI to get them to a starting point, then to adjust it themselves. Offering only the AI route would exclude people who work differently.

**Consequences.** The skill needs to branch by brand, which the current skill does not yet do. Skills must be maintained alongside the site (ADR-017).

> **Pending (i.AI product brand; workflows wording).** Which brands the skill branches between depends on the brand decision. DS-012 refers to a "Claude skill", which differs from "not specific to Claude" here.

### IDR-001 — Design-to-build follows a six-step workflow
Status: PROPOSED · Date: August 2026 · Source: decision record draft

**Context.** User research showed structurally different workflows with little common vocabulary, making comparison impossible.

**Decision.** All design-to-build workflows are described against a shared six-step spine: Trigger → Look → Route → Make → Check → Record.

**Options considered.** Describe each workflow in its own terms · Impose a shared spine · Map to an existing framework.

**Rationale.** A shared spine makes workflows comparable and locates where each one breaks. Three distinct workflows emerged under it — design skill in the loop, frontend skill only, no interface skill in the loop (see IDR-015, held back for resolution).

**Consequences.** Step 2, Look, is the highest-leverage point across every workflow. It determines whether a component gets rebuilt unnecessarily, and it currently has no defined tooling in any workflow. Any intervention that does not address Look is unlikely to move the rebuild metric.

### IDR-016 — Content principles for the kit
Status: ACCEPTED · Date: 23 September 2026 · Source: decision record draft

**Context.** The kit site is being written now, and its content is the largest time cost in the work.

**Decision.** Navigation labels fit on a single line. Icons are not used until they are genuinely needed. Where GOV.UK already provides guidance (the Service Manual, the GOV.UK Design System), the kit links to it rather than restating it.

**Options considered.** Restate GOV.UK guidance in the kit · Link to the canonical source.

**Rationale.** Single-line labels are easier to scan. Icons are often strong for the first item in a list and weak for the rest. The more guidance the kit writes, the more of it can become wrong; linking to GOV.UK makes GOV.UK responsible for keeping it current.

**Consequences.** Agents following the kit need to follow links out to GOV.UK sources, which ADR-014 did not anticipate. Skills (ADR-017) must be tested against linked content as well as kit content.

---

## Layout and navigation

### IDR-009 — Horizontal layout option
Status: ACCEPTED · Date: August 2026 · Source: decision record draft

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

**Related.** DS-007, IDR-013.

### IDR-012 — External public page and internal app structure
Status: ACCEPTED · Date: August 2026, scope confirmed October 2026 · Source: decision record draft

**Context.** People without access to a product need somewhere to find out about it.

**Decision.** Each project should have a publicly accessible sign in page with description of the app and pages including privacy policy, user guidance, accessibility etc. This page should be static HTML with a more classic GDS look including GDS header and footer.

There should then be the app itself on the internal app. This will have more of the "adapted" design system.

**Rationale.** Enables publicly accessible landing page where people without access can find out about the product and get contact info if they have enquiries.

**Consequences.** Clear guidance needed on the design kit, particularly the technical set up of this.

**Update October 2026.** This applies to products of every brand, including i.AI-branded products. This is a conscious exception to ADR-018.

> **Pending (i.AI product brand).** The October update depends on whether an i.AI product brand exists (ADR-018 is held back).

### IDR-013 — Navigation below the header is tailored to each product
Status: ACCEPTED · Date: 7 September 2026 · Source: decision record draft

**Context.** The standard GOV.UK header, navigation and footer take a lot of vertical space in data-heavy, app-style products. Product teams want to keep the header for legitimacy, but are flexible about navigation.

**Decision.** The header carries the brand and follows ADR-018. Navigation below the header, such as a sidebar or a customised top bar, is tailored to what each product needs.

**Options considered.** Standard service navigation only · Navigation tailored per product.

**Rationale.** The header is what carries the brand. Navigation is a usability question for each product. This builds on IDR-009.

**Consequences.** Navigation and layout are patterns built from stock components, so they are outside the scope of ADR-001. Wider templates are acceptable where there is a good reason, such as complex tables or maps. Vertical spacing in complex tables still needs work, using Consult as a test case (see ADR-003).

> **Pending (i.AI product brand).** "Follows ADR-018" will point to whichever brand decision is agreed.

---

## Components

### IDR-002 — Toggle omits disabled states
Status: ACCEPTED · Date: August 2026 · Source: decision record draft

**Context.** Disabled is a default expectation for a control component, so omitting it needs justification.

**Decision.** The toggle ships with no disabled state.

**Options considered.** Include disabled · Omit disabled · Include with mandatory explanatory text.

**Rationale.** Disabled controls do not communicate why an option is unavailable and are poorly served by assistive technology. GOV.UK Design System guidance is to omit the control or render it as static text with an explanation.

**Consequences.** Teams needing to show an unavailable option must either omit the toggle entirely or render static text plus explanation. This is more work at the point of use and will be asked about. The guidance needs to travel with the component.

### IDR-003 — Toggle built on an accessible pattern with a precedent
Status: ACCEPTED · Date: August 2026 · Source: decision record draft

**Context.** GOV.UK Frontend has no toggle. Building one from scratch means re-solving accessibility problems others have solved.

**Decision.** The toggle is built on Kitty Giraudel's accessible toggle pattern (2021), with the Intelligence Community Design System taken as the closest precedent.

**Options considered.** Build from scratch · Giraudel's pattern · ICDS implementation · a third-party component library.

**Rationale.** ICDS is the most relevant external precedent given its internal-tools positioning, and it is WCAG 2.2 AA tested — closer to i.AI's context than public-facing service patterns. Giraudel's pattern is the underlying implementation and is well documented.

**Consequences.** Attribution is owed. Any accessibility claim inherits from the source and should be re-tested rather than assumed.

### IDR-005 — Card prominence and interactivity are independent axes
Status: PROPOSED · Date: August 2026 · Source: decision record draft

**Context.** Prior-art cards conflate the two — a card that looks prominent is usually also the one that is clickable. Teams need a high-prominence static card and a low-prominence clickable card, and a conflated model cannot express either.

**Decision.** The card is modelled on two axes that vary independently: prominence (how much visual weight the card carries) and interactivity (whether the whole card is clickable). Neither implies the other.

**Options considered.** A single variant scale from quiet to loud · Named presets per use case · Two independent switches.

**Rationale.** Two switches produce the full matrix from a small number of modifiers, and keep the component from growing a new named variant every time a product needs a combination that was not anticipated. Presets would have re-created the variant proliferation this work exists to remove.

**Consequences.** Every visual property has to be assigned to one axis or the other, and a property that tries to carry both breaks the model. The border is an example — see IDR-007. The combination matrix must be tested in full, not just the two obvious diagonal cases.

### IDR-006 — Clickable cards fill on hover
Status: ACCEPTED · Date: August 2026 · Source: decision record draft

**Context.** The whole card is the hit area, so the hover affordance has to cover the whole card. A hover state applied only to the heading link would misrepresent what is clickable.

**Decision.** Cards on the interactive axis have a white background at rest and fill with ink on hover, reversing the text out.

**Options considered.** No card-level hover · Background tint · Border weight change · Full ink fill with text reversal.

**Rationale.** A full fill is unambiguous about the extent of the target. A tint or border change is easy to miss and, on the border in particular, would collide with the prominence axis.

**Consequences.** Reversed text has to clear contrast at both states, and so does the focus indicator sitting on a filled surface — focus-over-filled-card is untested. Touch and active states are undefined: hover does not exist on touch, so the affordance currently has no equivalent there. Any icon in the card has to reverse with the text.

### IDR-007 — Card link treatment
Status: ACCEPTED · Date: August 2026 · Source: decision record draft

**Context.** Two separate problems. The underline had been removed on the assumption that the card border carried the affordance. And GOV.UK's default visited colour fires on cards that are navigation into an application, not links to content.

**Decision.** The heading link on a clickable card keeps its underline. Visited state is suppressed, using `govuk-link--no-visited-state` in the markup.

**Options considered.** Underline: remove on clickable cards, relying on the border · restore. Visited: inherit GOV.UK default · suppress via existing modifier · suppress via new card CSS.

**Rationale.** Removing the underline made the border do two jobs — signal prominence and signal interactivity — which breaks the two-axis model (IDR-005). Restoring the underline frees the border to carry prominence alone. Suppressing visited state via the existing GOV.UK modifier keeps the decision visible in the markup rather than buried in card CSS, and it is a stock class, so it survives subtraction.

**Consequences.** Visited state is genuinely lost, not restyled. A user cannot tell which cards they have already been to. That is acceptable where cards are navigation and wrong where they are links to content, and the component gives no signal about which case a team is in. The guidance has to travel with the component. Note: Layer 2 uses a dotted underline as its visited-link substitute; whether that applies here is undecided.

> **To check.** Whether "Layer 2" still means anything now that the old brand categories have gone.

### IDR-008 — Card icons are introduced in markup
Status: ACCEPTED · Date: August 2026 · Source: decision record draft

**Context.** GOV.UK Frontend has no icon system, so an icon in a New component has no established route in.

**Decision.** The card icon is an optional slot filled with inline SVG in the markup, not a CSS background or icon font.

**Options considered.** CSS background image · Icon font · Inline SVG in markup · A kit icon component.

**Rationale.** Inline SVG inherits currentColor, so it reverses with the text on ink fill without a second rule. It also keeps the icon out of the card's CSS, so the card does not become the thing that defines an icon system by accident.

**Consequences.** Each consuming team supplies its own SVG, so icons will be inconsistent across the eight repos until a kit icon set exists. Accessible naming — or correct hiding — sits with the consuming team and is not enforced by the component. See also IDR-016: icons are not used until they are genuinely needed.

### IDR-010 — Adapted components: subtle variants
Status: ACCEPTED · Date: August 2026, condition added October 2026 · Source: decision record draft

**Context.** Pain point of "loud" components often a secondary action, found across our products.

**Decision.** Subtle variants created for all input components. These should be used for actions on a page which are to be "found when needed" rather than "not to be missed".

**Rationale.** GDS was originally designed for forms which were often infrequently used and it was important to walk users through to not miss any input that should be filled out.

Our products often have a different use case. They are often apps to be used multiple times and have actions that will not need to be used on every visit. E.g. in Minute there is a "change data retention" option on the list of transcriptions. This does not need to be filled out every time a user is on the page, but having a subtle version allows users to easily change the setting when needed.

**Consequences.** Clear guidance is needed on the site to differentiate when the subtle version should be used as opposed to the normal versions.

**Update October 2026.** Subtle variants must be built from existing GOV.UK styles (ADR-025).

**Related.** CL-0007 tests the subtle variant classes.

> **Pending (adapt or extend).** The October condition cites ADR-025, which is held back with the adapt-or-extend question.

### IDR-014 — Tertiary button built from existing styles
Status: PROPOSED · Date: 7 September 2026 · Supersedes IDR-011 · Source: decision record draft

**Context.** GOV.UK buttons are a repeated pain point in app-style interfaces. IDR-011 proposed rounding the corners and changing the background of two variants, which introduces new styles and changes the baseline.

**Decision.** Where a quieter action is needed, add a smaller, subtler tertiary button built from existing GOV.UK styles, rather than restyling the primary and secondary buttons.

**Options considered.** Restyle the existing variants (IDR-011) · Record IDR-011 as a deviation · Add a tertiary variant from existing styles.

**Rationale.** Adding a variant follows ADR-025: it extends rather than changes, and keeps the government feel. A tertiary button can sit inside control bars and editors where a full button is too loud.

**Consequences.** A tertiary button sits close to tags and chips visually, so the "tag looks like a button" problem noted in IDR-011 still needs solving. Contrast must be checked; the prototype has not been accessibility tested.

### IDR-011 — Adapted components: buttons
Status: SUPERSEDED by IDR-014 · Date: August 2026 · Source: decision record draft, and the design-system repo record "Buttons" (24 August 2026, deleted 9 September 2026)

**Context.** Pain point of GDS buttons a repeated problem which should be designed for once.

**Decision.** Round the corners and update background to have 2 variants of button which work for all our use cases.

**Rationale.** The repo record "Buttons" held the detail:
- rounded corners, because they make buttons look more clickable (drawing on NHS research that rounded buttons were not confused with non-clickable components)
- the primary button background changed from green to GOV.UK blue `#1d70b8`, because in web apps the secondary button is often too quiet and the green too loud
- the secondary button background changed from `#f3f3f3` (contrast 1.1:1 against white) to GOV.UK light blue `#d2e2f1` (1.32:1), so it reads as interactive away from a primary button, for example in a toolbar

**Consequences.** Does not on its own address the tag looking like buttons issue.

---

## Change history (settled decisions)

| Topic | What changed | When | Now recorded in |
|---|---|---|---|
| Buttons | Rounded corners, blue primary, light blue secondary (repo record "Buttons" and IDR-011) → repo record deleted → tertiary button built from existing styles | 24 Aug → 7 Sept (IDR-014) → 9 Sept (repo record deleted) | IDR-014 |
| Deviation example | "Should not start with a side navigation" → "should not start with a two panel layout" | 15 Sept → 18 Sept | DS-007 |
| Component authoring | Generator scripts producing framework versions from HTML-like source → AI-assisted authoring backed by tests | Before 18 Sept → 18 Sept | CL-0005 |
| GOV.UK reference | "GOV.UK Design System" → "GOV.UK Frontend" in DS-004 and DS-006 | 15 Sept | DS-004, DS-006 |

---

## Held back for resolution

These decisions disagree between sources, so they are not on this page yet. Each will be added, with its history, once resolved.

| Question | Decisions held back |
|---|---|
| Is there an i.AI product brand, and which brand do experiments use? | DS-001, DS-002, ADR-018, ADR-019. ADR-009 was removed in the draft and its principle moved into ADR-018. |
| What counts as brand (is the product name included)? | DS-003 |
| Does the package bundle GOV.UK Frontend with the i.AI extensions, or hold only the extensions? | DS-009, ADR-012, CL-0002 |
| Which frameworks are supported (is Astro included)? | DS-010, CL-0003, ADR-015 (superseded) |
| How the move from generator to npm package is recorded | ADR-020, ADR-011 (superseded) |
| Where the decision record lives (site, wiki or repo) | DS-011, ADR-014, ADR-022 |
| Does the kit adapt GOV.UK, or only add to it? | DS-005, ADR-003, ADR-025, and the deleted repo record "Adapt the GOV.UK Design System" (24 August 2026) |
| How the maintenance and contribution model is recorded | DS-013, ADR-021 |
| What "workflows" and "routes" mean, and whether the AI route is Claude-specific | DS-012, IDR-015, IDR-004 (superseded) |
