# Welcome to the Knowledge-Base wiki

This wiki is the single source of truth for Power Platform architecture, standards, and reusable component guidance.

**How to use this page:** each section below groups related pages. Nested bullets link straight to the relevant heading inside a page, so you can jump directly to (for example) a specific component parameter or implementation step.

---

## Contents

- [Standards & Governance](#standards--governance)
- [Canvas Application Development](#canvas-application-development)
- [The Component Library](#the-component-library)
- [Fluent 2 Components](#fluent-2-components)
- [Layout & Navigation Components](#layout--navigation-components)
- [Power Automate & Cloud Flows](#power-automate--cloud-flows)
- [Copilot & Agents](#copilot--agents)
- [All Pages (A–Z)](#all-pages-az)

---

## Standards & Governance

Start here. These pages define the rules that everything else assumes.

- **[Power Platform Naming Conventions & Coding Standards](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards)** — the master naming and code-style reference.
  - [Solution Component Naming Standards](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards#solution-component-naming-standards)
    - [Solution Name](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards#solution-name)
    - [Application Name](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards#application-name)
    - [Power Automate Cloud Flow Name](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards#power-automate-cloud-flow-name)
    - [Environment Variables](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards#environment-variables)
    - [Connection References](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards#connection-references)
    - [Other Solution Objects](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards#other-solution-objects)
  - [Screen Names](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards#screen-names)
  - [Object Naming](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards#object-naming)
  - [Variable Naming](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards#variable-naming)
    - [Supported Prefixes](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards#supported-prefixes)
  - [Code Commenting / In-App Commenting](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards#code-commenting--in-app-commenting)
  - [In-App Commenting](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards#in-app-commenting)
  - [Summary](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards#summary)

- **[Power Platform ALM](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-ALM)** — how solutions move from development to production.
  - [The Deployment Lifecycle](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-ALM#the-deployment-lifecycle)

- **[The Definition of Done (Agile)](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Definition-of-Done-(Agile))** — the checklist a story must satisfy before it ships.
  - [How it works](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Definition-of-Done-(Agile)#how-it-works)
  - [Applying it to Power Platform development](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Definition-of-Done-(Agile)#applying-it-to-power-platform-development)
    - [Solution and configuration](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Definition-of-Done-(Agile)#solution-and-configuration)
    - [Naming and readability](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Definition-of-Done-(Agile)#naming-and-readability)
    - [Cloud Flows](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Definition-of-Done-(Agile)#cloud-flows)
    - [Canvas Applications](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Definition-of-Done-(Agile)#canvas-applications)
    - [Data and security](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Definition-of-Done-(Agile)#data-and-security)
    - [Testing and handover](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Definition-of-Done-(Agile)#testing-and-handover)
  - [Using it in practice](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Definition-of-Done-(Agile)#using-it-in-practice)

---

## Canvas Application Development

- **[New Canvas Application Process](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/New-Canvas-Application-Process)** — the step-by-step process to follow whenever a new Canvas Application is created.

- **[Canvas Application Settings](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Canvas-Application-Settings)** — the settings every new app must have applied.
  - [General](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Canvas-Application-Settings#general)
  - [Display](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Canvas-Application-Settings#display)
  - [Updates (Features)](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Canvas-Application-Settings#updates-features)

- **[Canvas Applications (Named) Formulas](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Canvas-Applications-(Named)-Formulas)** — the standard `App.Formulas` block to paste into every app.
  - [Images and Icons](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Canvas-Applications-(Named)-Formulas#images-and-icons)
  - [Role-Based Navigation](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Canvas-Applications-(Named)-Formulas#role-based-navigation)
  - [App.Formulas Code](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Canvas-Applications-(Named)-Formulas#appformulas-code)

- **[Responsive Design in Canvas Apps](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Responsive-Design-in-Canvas-Apps)** — mobile-first design standards.
  - [Bottom Line Up Front (BLUF)](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Responsive-Design-in-Canvas-Apps#bottom-line-up-front-bluf)
  - [Purpose](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Responsive-Design-in-Canvas-Apps#purpose)
  - [What is Mobile-First Design?](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Responsive-Design-in-Canvas-Apps#what-is-mobile-first-design)
  - [Why Mobile-First for Power Apps?](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Responsive-Design-in-Canvas-Apps#why-mobile-first-for-power-apps)
  - [Canvas App Development Standards](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Responsive-Design-in-Canvas-Apps#canvas-app-development-standards)
    - [1. Design for the Smallest Screen First](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Responsive-Design-in-Canvas-Apps#1-design-for-the-smallest-screen-first)
    - [2. Build Responsive Layouts](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Responsive-Design-in-Canvas-Apps#2-build-responsive-layouts)
    - [3. Use Containers](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Responsive-Design-in-Canvas-Apps#3-use-containers)
    - [4. Optimize for Touch Interaction](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Responsive-Design-in-Canvas-Apps#4-optimize-for-touch-interaction)
    - [5. Test Across Device Types](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Responsive-Design-in-Canvas-Apps#5-test-across-device-types)
  - [Recommended Design Principles](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Responsive-Design-in-Canvas-Apps#recommended-design-principles)

---

## The Component Library

- **[The Component Library](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library)** — what component libraries are, why we use one, and how to build components for it.
  - [What is a Component?](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#what-is-a-component)
  - [What is a Component Library?](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#what-is-a-component-library)
    - [Architecture](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#architecture)
  - [Why Use a Component Library?](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#why-use-a-component-library)
    - [1. Reusability](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#1-reusability)
    - [2. Consistent User Experience](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#2-consistent-user-experience)
    - [3. Faster Development](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#3-faster-development)
    - [4. Centralized Maintenance](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#4-centralized-maintenance)
    - [5. Improved Quality](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#5-improved-quality)
    - [6. Governance and Standardization](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#6-governance-and-standardization)
  - [Common Enterprise Use Cases](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#common-enterprise-use-cases)
    - [Corporate Design System](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#corporate-design-system)
    - [Responsive Layout Framework](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#responsive-layout-framework)
    - [Theme Management](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#theme-management)
    - [Navigation Framework](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#navigation-framework)
    - [Shared Business Components](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#shared-business-components)
  - [Benefits Summary](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#benefits-summary)
  - [Recommended Practices](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#recommended-practices)
    - [Build Generic Components](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#build-generic-components)
    - [Define Clear Inputs and Outputs](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#define-clear-inputs-and-outputs)
    - [Version Components Carefully](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#version-components-carefully)
    - [Follow Naming Standards](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#follow-naming-standards)
    - [Design for Responsiveness](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#design-for-responsiveness)
    - [Document Every Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#document-every-component)
  - [When Should You Use a Component Library?](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#when-should-you-use-a-component-library)
  - [Conclusion](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library#conclusion)

---

## Fluent 2 Components

Implementation instructions and parameter reference for each Fluent 2 component in the Buckeye Component Library.

- **[The Fluent 2 Accordion Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Accordion-Component)**
  - [Pre-requisites](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Accordion-Component#pre-requisites)
  - [Implementation Steps](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Accordion-Component#implementation-steps)
  - [Parameters](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Accordion-Component#parameters) — [ExpandIcon](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Accordion-Component#expandicon) · [Items](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Accordion-Component#items) · [MultipleOpen](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Accordion-Component#multipleopen)

- **[The Fluent 2 Card Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Card-Component)**
  - [Pre-requisites](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Card-Component#pre-requisites)
  - [Implementation Steps](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Card-Component#implementation-steps) — [Card Properties](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Card-Component#card-properties) · [Action Buttons](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Card-Component#action-buttons) · [OnSelect](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Card-Component#onselect)
  - [Action Buttons Table Properties](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Card-Component#action-buttons-table-properties)

- **[The Fluent 2 Dialog Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Dialog-Component)**
  - [Pre-requisites](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Dialog-Component#pre-requisites)
  - [Implementation Steps](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Dialog-Component#implementation-steps) — [1. Place the Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Dialog-Component#1-place-the-component) · [2. Trigger Visibility](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Dialog-Component#2-trigger-visibility)
  - [Parameters](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Dialog-Component#parameters) — [Modal](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Dialog-Component#modal) · [Header](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Dialog-Component#header) · [Body](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Dialog-Component#body) · [Primary and Secondary Buttons](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Dialog-Component#primary-and-secondary-buttons) · [Close Button](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Dialog-Component#close-button) · [Dialog Width](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Dialog-Component#dialog-width)

- **[The Fluent 2 Drawer Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Drawer-Component)**
  - [Pre-requisites](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Drawer-Component#pre-requisites)
  - [Implementation Steps](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Drawer-Component#implementation-steps) — [1. Place the Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Drawer-Component#1-place-the-component) · [2. Toggle Visibility](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Drawer-Component#2-toggle-visibility) · [3. Set Additional Parameters](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Drawer-Component#3-set-additional-parameters)
  - [Parameters](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Drawer-Component#parameters) — [Buttons](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Drawer-Component#buttons) · [Drawer Width](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Drawer-Component#drawer-width) · [Header](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Drawer-Component#header) · [Position](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Drawer-Component#position)

- **[The Fluent 2 Message Bar Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Message-Bar-Component)**
  - [Pre-requisites](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Message-Bar-Component#pre-requisites)
  - [Implementation Steps](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Message-Bar-Component#implementation-steps) — [1. Place the Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Message-Bar-Component#1-place-the-component) · [2. Send a Notification](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Message-Bar-Component#2-send-a-notification)
  - [Parameters](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Message-Bar-Component#parameters) — [Notification Type](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Message-Bar-Component#notification-type) · [Title](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Message-Bar-Component#title) · [Message](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Message-Bar-Component#message) · [Duration](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Message-Bar-Component#duration) · [Link](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Message-Bar-Component#link) · [Action1 and Action2](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Message-Bar-Component#action1-and-action2)

- **[The Fluent 2 Toast Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component)**
  - [Pre-requisites](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component#pre-requisites)
  - [Implementation Steps](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component#implementation-steps) — [1. Place the Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component#1-place-the-component) · [2. Send a Toast](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component#2-send-a-toast)
  - [Parameters](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component#parameters) — [Header](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component#header) · [Icon](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component#icon) · [IconColor](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component#iconcolor) · [IconFilled](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component#iconfilled) · [Body](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component#body) · [Duration](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component#duration) · [ShowDismiss](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component#showdismiss) · [ShowTime](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component#showtime) · [ShowProgress](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component#showprogress)

---

## Layout & Navigation Components

- **[The App Loading Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-App-Loading-Component)** — the splash/loading screen component.
  - [Pre-requisites](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-App-Loading-Component#pre-requisites)
  - [Implementation Steps](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-App-Loading-Component#implementation-steps)

- **[The Side Navigation Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Side-Navigation-Component)** — desktop collapsible side navigation. Build this first.
  - [Pre-requisites](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Side-Navigation-Component#pre-requisites)
  - [Implementation Steps](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Side-Navigation-Component#implementation-steps)
    - [1. Add a Horizontal Container](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Side-Navigation-Component#1-add-a-horizontal-container)
    - [2. Set the Container Properties](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Side-Navigation-Component#2-set-the-container-properties)
    - [3. Insert the Side Navigation Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Side-Navigation-Component#3-insert-the-side-navigation-component)
    - [4. Add the Mobile Navigation Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Side-Navigation-Component#4-add-the-mobile-navigation-component)

- **[The Mobile Navigation Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Mobile-Navigation-Component)** — the mobile counterpart. Requires the Side Navigation container.
  - [Pre-requisites](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Mobile-Navigation-Component#pre-requisites)
  - [Implementation Steps](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Mobile-Navigation-Component#implementation-steps)
    - [1. Confirm the Horizontal Container and Side Navigation](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Mobile-Navigation-Component#1-confirm-the-horizontal-container-and-side-navigation)
    - [2. Insert a Vertical Sub-Container](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Mobile-Navigation-Component#2-insert-a-vertical-sub-container)
    - [3. Set the Vertical Container Properties](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Mobile-Navigation-Component#3-set-the-vertical-container-properties)
    - [4. Insert the Mobile Navigation Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Mobile-Navigation-Component#4-insert-the-mobile-navigation-component)

---

## Power Automate & Cloud Flows

- **[Cloud Flow Construct](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Cloud-Flow-Construct)** — the mandatory scope structure for every cloud flow.
  - [Completion steps](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Cloud-Flow-Construct#completion-steps)
    - [The Try Scope](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Cloud-Flow-Construct#the-try-scope)
    - [The Catch Scope](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Cloud-Flow-Construct#the-catch-scope)
    - [The Finally Scope](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Cloud-Flow-Construct#the-finally-scope)
    - [Terminate](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Cloud-Flow-Construct#terminate)

- **[The Try, Catch, Finally Methodology](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Try,-Catch,-Finally-Methodology)** — the concept behind the flow construct, with code examples.
  - [1. Try](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Try,-Catch,-Finally-Methodology#1-try---attempt-this)
  - [2. Catch](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Try,-Catch,-Finally-Methodology#2-catch---if-it-fails-handle-it-here)
  - [3. Finally](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Try,-Catch,-Finally-Methodology#3-finally---do-this-no-matter-what)
  - [PowerShell Examples](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Try,-Catch,-Finally-Methodology#powershell-examples-of-try--catch--finally)

- **[Automated Email Disclaimer Good Practice](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Automated-Email-Disclaimer-Good-Practice)** — the standard disclaimer for system-generated email.
  - [Process](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Automated-Email-Disclaimer-Good-Practice#process)
  - [Result](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Automated-Email-Disclaimer-Good-Practice#result)

---

## Copilot & Agents

- **[Copilot Initialization Tips](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Copilot-Initialization-Tips)** — setup steps for a new Copilot agent.
  - [Add Instructions](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Copilot-Initialization-Tips#add-instructions) — includes the Knowledge Source Enforcement instruction block
  - [Make an Inactivity Topic](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Copilot-Initialization-Tips#make-an-inactivity-topic)
  - [Wait Time Topic](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Copilot-Initialization-Tips#wait-time-topic)

---

## All Pages (A–Z)

- [Automated Email Disclaimer Good Practice](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Automated-Email-Disclaimer-Good-Practice)
- [Canvas Application Settings](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Canvas-Application-Settings)
- [Canvas Applications (Named) Formulas](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Canvas-Applications-(Named)-Formulas)
- [Cloud Flow Construct](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Cloud-Flow-Construct)
- [Copilot Initialization Tips](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Copilot-Initialization-Tips)
- [New Canvas Application Process](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/New-Canvas-Application-Process)
- [Power Platform ALM](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-ALM)
- [Power Platform Naming Conventions & Coding Standards](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Power-Platform-Naming-Conventions-&-Coding-Standards)
- [Responsive Design in Canvas Apps](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Responsive-Design-in-Canvas-Apps)
- [The App Loading Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-App-Loading-Component)
- [The Component Library](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Component-Library)
- [The Definition of Done (Agile)](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Definition-of-Done-(Agile))
- [The Fluent 2 Accordion Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Accordion-Component)
- [The Fluent 2 Card Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Card-Component)
- [The Fluent 2 Dialog Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Dialog-Component)
- [The Fluent 2 Drawer Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Drawer-Component)
- [The Fluent 2 Message Bar Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Message-Bar-Component)
- [The Fluent 2 Toast Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Fluent-2-Toast-Component)
- [The Mobile Navigation Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Mobile-Navigation-Component)
- [The Side Navigation Component](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Side-Navigation-Component)
- [The Try, Catch, Finally Methodology](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Try,-Catch,-Finally-Methodology)
