# Accessibility Baseline Audit

## Target and scope

| Item | Detail |
|---|---|
| Website | National Portal of India |
| URL | https://www.india.gov.in/ |
| Date | 18 December 2026 |
| Scope | Public home page available during the inspection |
| Methods | Chrome accessibility-tree review; visible page-content review; keyboard-only evidence checklist |

### Context

The target page displayed an official maintenance notice during this review. The findings below therefore describe the public page state that was available at that time. They are not a claim about every page or every service linked by the portal.

## Findings

| ID | Finding | Evidence observed | Priority | Recommended remediation | Owner |
|---|---|---|---|---|---|
| A11Y-01 | No clear page-level heading was exposed at the start of the content. | The first exposed headings were “Government Schemes” and “Find Personalised Schemes”; a single page-topic `h1` was not exposed in the inspection. | High | Add one descriptive `h1`, such as “National Portal of India”, then use headings in a logical hierarchy. | Front-end team |
| A11Y-02 | Main content was not exposed as a `main` landmark. | The central content container was exposed as a generic group with id `content`, not a main landmark. | High | Wrap the primary page content in `<main id="main-content">`. | Front-end team |
| A11Y-03 | The set of top service links was not exposed as a navigation landmark. | The links “Online Services”, “Government Schemes”, “Citizen Engagements”, and “ODOP Products” were exposed as a list named `topBarServiceList`, rather than a labelled navigation area. | Medium | Use `<nav aria-label="Government services">` around this group of links. | Front-end team |
| A11Y-04 | A skip link was not available in the initial exposed page controls. | No “Skip to main content” control was found before the header controls and repeated service links. | High | Add a visually hidden skip link that becomes visible on focus and moves keyboard users to `#main-content`. | Front-end team |
| A11Y-05 | The NIC logo can be announced twice. | The footer exposed both an image named “Logo of National Informatics Centre (NIC)” and nearby text “National Informatics Centre (NIC) logo”. | Medium | Keep one meaningful accessible label. Mark the logo decorative with `alt=""` when the nearby text already identifies it, or remove the repeated text. | Content and front-end teams |

## Remediation order

1. Add a page-level heading and a main landmark.
2. Add a visible-on-focus skip link.
3. Label the service navigation with a `nav` landmark.
4. Remove repeated logo announcements.
5. Re-run Lighthouse and a keyboard-only pass after the changes.

## Lighthouse and keyboard evidence

The repository deliberately does not state a Lighthouse score that was not captured. Before submission, perform this short final verification and store the two screenshots in `docs/screenshots/`:

1. Open the target URL in Chrome.
2. Press `F12`, open **Lighthouse**, choose **Accessibility**, and run the report.
3. Save a screenshot as `lighthouse-accessibility.png`.
4. Reload the page, press `Tab`, and take a screenshot when keyboard focus is visible. Save it as `keyboard-focus.png`.
5. Confirm that every visible link and button can be reached, and that focus is never hidden.

## Limits

- The public page showed a maintenance notice during the visit.
- This is a baseline audit, not a full WCAG conformance statement.
- Each issue should be re-tested after remediation.
