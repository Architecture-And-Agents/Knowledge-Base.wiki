## Overview

The Definition of Done is an Agile practice that states, in advance, the conditions a piece of work must satisfy before it can be considered complete. It is a single shared checklist that applies to every item a team delivers, agreed by the whole team and visible to everyone who depends on their output.

Its purpose is to remove ambiguity from the word "done". Without it, one developer treats a feature as finished when the logic works on their own screen, while another expects error handling, naming standards, documentation, and a successful deployment to a test environment. The Definition of Done makes that expectation explicit and identical for everyone, so completed work is genuinely releasable rather than merely written.

## References

[Definition of Done | Scrum.org](https://www.scrum.org/resources/what-definition-done)  
[Power Apps Coding Guidelines | Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/guidance/)  
[Application Lifecycle Management (ALM) with Microsoft Power Platform | Microsoft Learn](https://learn.microsoft.com/en-us/power-platform/alm/)  
[Power Platform Well-Architected - Power Platform](https://learn.microsoft.com/en-us/power-platform/well-architected/)  
[Microsoft 365 Gallery](https://learn.microsoft.com/en-us/microsoft-365/community/glossary)  
[What is Functional testing? Types & Examples | OpenText](https://www.opentext.com/what-is/functional-testing)  

## How it works

- **It is agreed once, not per item.** The team defines the criteria collectively and applies the same list to every backlog item, rather than negotiating completeness item by item.
- **It applies to the increment, not the individual.** Work is only done when it meets the criteria as part of the delivered whole, including anything that had to be integrated, deployed, or handed over.
- **It is binary.** An item either meets every criterion or it is not done. Partial compliance is carried back into the backlog, not signed off with caveats.
- **It is separate from acceptance criteria.** Acceptance criteria describe what a specific item must do; the Definition of Done describes the quality bar that all items must clear regardless of what they do.
- **It is reviewed and tightened over time.** As tooling and team maturity improve, criteria that were previously aspirational — automated testing, environment promotion through a pipeline — are absorbed into the standard list.

> **Note:** A Definition of Done is only useful if it is enforceable within the sprint. Criteria that depend on parties outside the team, such as a monthly change advisory board, belong in the release process rather than the Definition of Done.

## Applying it to Power Platform development

Low-code development makes it unusually easy to produce something that appears finished. An app opens, a flow runs green, and the work looks complete — while naming is inconsistent, failures are silent, connections are hard-coded to a development environment, and nothing is packaged for release. A Definition of Done is the control that closes that gap.

The criteria below form the baseline for Power Platform work and reference the standards held elsewhere in this knowledge base.

### Solution and configuration

- All components are contained within a managed solution, and no work has been created directly in the default solution.
- A publisher and prefix have been applied consistently to every component.
- All environment-specific values — URLs, site addresses, recipient lists, thresholds — are held in Environment Variables rather than hard-coded.
- Connection References are used for all connectors, so the solution can be deployed without rewiring connections.
- All customizations have been published.

### Naming and readability

- Every component, screen, control, variable, action, and column follows the conventions on the **Power Platform Naming and Coding Standards** page.
- No default names remain, such as `Initialize variable`, `Screen1`, or `Compose 2`.
- Formulas are formatted for readability, with named formulas used in place of repeated expressions where appropriate.

### Cloud Flows

- The flow follows the Try, Catch, Finally construct described on the **Cloud Flow Construct** page.
- Failures are caught, reported, and terminated with the correct status rather than being allowed to fail silently.
- Any flow that sends email includes the disclaimer footer described on the **Automated Emails** page.
- Trigger conditions and concurrency settings have been considered, not left at their defaults by omission.

### Canvas Applications

- The settings on the **Canvas Application Settings** page have been applied.
- The app has been checked against the **Responsive App Design** guidance and behaves correctly at the supported form factors.
- The App Checker reports no unresolved errors, and any remaining warnings are understood and justified.
- Accessibility has been checked, including accessible labels, tab order, and colour contrast.
- Delegation warnings have been resolved or explicitly accepted with a documented reason.

### Data and security

- Dataverse tables, columns, and relationships follow the agreed schema standards, with no orphaned test columns left behind.
- Security roles have been defined and tested with a least-privilege account, not only with a system administrator.
- No test data, personal data, or credentials remain in the solution.

### Testing and handover

- The work has been tested by someone other than its author against the item's acceptance criteria.
- The solution has been exported and successfully imported into the test environment, proving it deploys cleanly.
- Supporting documentation has been updated, including any page in this knowledge base that the change affects.
- The backlog item has been demonstrated and accepted by the product owner.

## Using it in practice

The Definition of Done is most effective when it is applied at three points in the cycle:

- **During refinement**, as a sizing input. An item that requires a new Environment Variable, a security role, and a deployment is larger than its description suggests once the standard criteria are counted.
- **During the sprint**, as a developer's own checklist before moving an item to review, which prevents the list from becoming an end-of-sprint audit.
- **At review**, as the basis for accepting or rejecting the increment. Items that fail any criterion return to the backlog with the outstanding work made visible, rather than being accepted as "done except for".

Where a criterion cannot be met, the exception is recorded against the item with a reason and a follow-up action. Undocumented exceptions accumulate quietly and erode the standard, which defeats the purpose of holding one.
