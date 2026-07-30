# Power Platform Naming and Coding Standards

## Overview

Consistent naming standards are a critical component of Power Platform governance. As applications and automations grow in complexity, clear naming conventions improve maintainability, readability, supportability, accessibility, and collaboration across development teams.

Microsoft provides comprehensive guidance for naming controls, variables, screens, and code structures within Power Apps. Buckeye follows Microsoft's recommended best practices wherever possible, with a small number of exceptions that have been intentionally adopted to improve accessibility, consistency, and long-term supportability within our environment. 

The standards outlined in this document should be applied to all new Canvas Apps, Power Automate Cloud Flows, Components, and supporting solution artifacts.

---

# References

- [Power Apps Coding Guidelines | Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/guidance/)
- [Code Readability Best Practices | Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/guidance/coding-guidelines/code-readability)
- [Power Platform Naming Conventions | Dynamics 365 Community](https://community.dynamics.com/blogs/post/?postid=a477a5d3-ec0e-f011-9988-6045bddb81f0)

---

# Table of Contents

1. Screen Names
2. Object Naming
3. Variable Naming
4. Code Commenting / In-App Commenting
5. Solution Component Naming Standards

---

# Screen Names

Microsoft recommends that screen names:

- Clearly describe the purpose of the screen.
- Use plain language.
- Include spaces for improved accessibility.
- Avoid unnecessary abbreviations.
- Be easily understood when read aloud by screen readers.

Examples provided in Microsoft's guidance include:

```text
Home_Screen
```

or

```text
Home Screen
```

I prefer the second approach:

```text
Home Screen
```

This convention has been selected because screen readers announce the name more naturally for users requiring accessibility assistance. Additionally, I prefer **Pascal Case for Screen Names only**, allowing screen names to remain both user-friendly and visually consistent.

### Examples

```text
Home Screen
Employee Directory Screen
Manager Approval Screen
Administration Screen
```

Avoid:

```text
Screen1
HomeScreen
EmpProfDetails
```

---

# Object Naming

Microsoft recommends using standardized prefixes to identify control types, followed by a meaningful description of the control's purpose. This improves readability and simplifies formula creation and troubleshooting.

My preference is to follows Microsoft's control prefix recommendations while extending the naming convention to include the screen abbreviation. This helps reduce naming collisions in larger applications and assists developers when searching application objects.

## Format

```text
<ControlPrefix>_<ScreenInitials>_<ControlDescription>
```

## Example

A text label used as a heading on the Home Screen:

```text
txt_HS_heading
```

### Multiple Word Descriptions

When the description contains multiple words, use Camel Case:

```text
txt_HS_subHeading
```

```text
btn_HS_submitRequest
```

```text
lbl_HS_employeeName
```

```text
gal_HS_activeRequests
```

### Common Control Prefixes

| Control Type | Prefix |
|--------------|----------|
| Screen | scr |
| Label | lbl |
| Text Input | txt |
| Button | btn |
| Gallery | gal |
| Form | frm |
| Dropdown | drp |
| Combo Box | cbo |
| Container | con |
| Checkbox | chk |
| Toggle | tog |
| Date Picker | dtp |
| Icon | ico |
| Image | img |
| Timer | tmr |
| Component | cmp |

### Example Screen Abbreviations

| Screen Name | Abbreviation |
|-------------|-------------|
| Home Screen | HS |
| Employee Screen | ES |
| Manager Approval Screen | MAS |
| Administration Screen | AS |

---

# Variable Naming

Microsoft recommends using consistent naming standards to identify variables and collections. Variable names should clearly communicate their purpose and scope within the application.

I like to adopt scope-based prefixes while intentionally **not** including data-type indicators.

## Supported Prefixes

### Global Variables

```text
varCurrentUser
```

```text
varSelectedRequest
```

### Collections

```text
colEmployees
```

```text
colApprovers
```

```text
colActiveRequests
```

### Context Variables

```text
locIsLoading
```

```text
locShowPopup
```

```text
locEditMode
```

### Why We Do Not Use Data-Type Prefixes

Some development standards recommend prefixes such as:

```text
boolIsActive
```

```text
strEmployeeName
```

```text
numRequestCount
```

I personally don't care for this approach because Power Apps Studio makes variable types readily visible during development. Repeating data types within variable names adds additional complexity while providing limited practical value to developers maintaining the application.

The priority should be ensuring that the variable name clearly communicates its purpose rather than its underlying data type.

Preferred:

```text
varCurrentUser
```

```text
varRequestStatus
```

```text
colEmployees
```

Not Required:

```text
strCurrentUser
```

```text
boolRequestApproved
```

```text
tblEmployees
```

---

# Code Commenting / In-App Commenting

Code readability is a key Microsoft recommendation for maintainable applications. Comments and documentation help developers understand logic, troubleshoot issues, and safely enhance applications over time.

Developers should add comments whenever code contains anything beyond a simple expression.

Consider the following principles:

- Assume another developer will maintain your application in the future.
- Explain business logic rather than repeating the code.
- Document unusual workarounds or dependencies.
- Add comments before complex formulas.
- Explain assumptions and business rules.

## Example

```powerfx
// Validate manager approval before submitting request
If(
    varApprovalStatus = "Approved",
    SubmitForm(frm_Request)
)
```

### Good Comment

```powerfx
// Finance policy requires manager approval before a request
// can be submitted to the accounting workflow.
```

### Poor Comment

```powerfx
// Submit form
SubmitForm(frm_Request)
```

The comment should explain **why**, not simply repeat **what** the code is doing.

---

# In-App Commenting

Power Apps also allows comments and notes to be added directly to screens and components outside of Power Fx formulas.

These comments can be useful for:

- Development notes
- Technical assumptions
- Future enhancement ideas
- Solution handover documentation
- Collaboration between multiple developers

> **Note:** In-app comments are optional but strongly encouraged for complex applications and shared development projects.

---

# Solution Component Naming Standards

In addition to Canvas App objects, all solution components should follow a consistent naming convention.

## Solution Name

### Format

```text
<<Department Code>> | <<Solution Name>>
```

### Example

```text
HRS | Staff Onboarding System
```

---

## Application Name

### Format

```text
<<Department Code>>-<<Solution Abbreviation>>-<<Application Short Name>>
```

### Example

```text
HRS-Staff Onboarding System
```

If the application represents the primary artifact within the solution, there is no need to repeat the solution abbreviation when the application name already matches the solution name.

---

## Power Automate Cloud Flow Name

### Format

```text
<<Department Code>> | <<Solution Abbreviation>> | <<Flow Name>>
```

### Example

```text
HRS | SOS | Update Master Record
```

---

## Environment Variables

### Format

```text
<<Department Code>> | <<Solution Abbreviation>> | <<Variable Type>> | <<Variable Name>>
```

### Examples

```text
HRS | SOS | SharePoint Site
```

```text
HRS | SOS | SP List | Approvers
```

---

## Connection References

### Format

```text
<<Department Code>> | <<Solution Abbreviation>> | <<Connection>>
```

### Example

```text
HRS | SOS | SharePoint
```

---

## Other Solution Objects

When a component type is not specifically defined, apply the following standard:

### Format

```text
<<Department Code>> | <<Solution Abbreviation>> | <<Object Name>>
```

### Examples

```text
HRS | SOS | Employee API
```

```text
HRS | SOS | Manager Approver
```

```text
HRS | SOS | Administration
```

---

# Summary

I align my naming standards with Microsoft's Power Apps coding and readability recommendations, while incorporating several intentional deviations designed to improve accessibility, reduce naming conflicts, and simplify maintenance. These standards promote:

- Improved readability
- Better accessibility compliance
- Faster troubleshooting
- Easier application support
- Consistent development practices431- Improved knowledge sharing across the team432- Long-term maintainability of Power Platform solutions433 434All Power Platform solutions developed within Buckeye should follow these standards unless an approved exception has been documented.