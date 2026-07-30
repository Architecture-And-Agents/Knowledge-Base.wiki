## Overview

The `SideNavigation_Collapsible` component is a main navigation that should be applied to all new canvas apps. It should always be used together with the `MobileNavigation_Collapsible` component.

## Images

### Collapsed

```text
Image Placeholder — SideNavigation_Collapsible component in its collapsed state
```

### Expanded

```text
Image Placeholder — SideNavigation_Collapsible component in its expanded state
```

## Pre-requisites

Initialization of this component and the `MobileNavigation_Collapsible` component requires the navigation table to already be in place. Complete the following so that the component is implemented correctly:

1. Add the Named Formula code.
2. For every screen the component is added to, add the following code to the **OnVisible** property. The `ItemID` for each screen must match the one in the `customNavigation` table in the Named Formula code:

   ```powerfx
   Set(varCurrentMenuID, 1);
   ```

## Implementation Steps

### 1. Add a Horizontal Container

In a new Canvas Application, add a horizontal container to the first new screen.

### 2. Set the Container Properties

| Property | Value |
| -------- | ----- |
| Justify | `LayoutJustifyContent.Start` |
| Align | `LayoutAlignItems.Stretch` |
| Gap | `5` |
| X, Y | `0` (Zero) |
| Height | `App.Height` |
| Width | `App.Width` |
| Padding Top | `If(App.Width < 901, 0, 5)` |
| Paddings Bottom, Right, & Left | `Self.PaddingTop` |
| DropShadow | `DropShadow.None` |
| Border Radius | `0` |

### 3. Insert the Side Navigation Component

Once the container has been set, insert the `SideNavigation_Collapsible` component and set the properties:

| Property | Value |
| -------- | ----- |
| Visible | `App.Width > 900` |
| Height | `Parent.Height - Sum(Parent.PaddingBottom, Parent.PaddingTop)` |
| AlignInContainer | `AlignInContainer.SetByContainer` |
| CurrentMenuID | `varCurrentMenuID` |
| MenuContent | `Filter(customNavigation, varUserType in Roles)` |
| ShowThemeSelector | `Off` / `false` |
| ApplicationName | `ApplicationName` |
| Environment Type | `varEnvironmentType` |

> **Note:** The `SideNavigation_Collapsible_1` component object may be named differently in a particular screen. Adjust references to it accordingly.

### 4. Add the Mobile Navigation Component

Once this step is complete, add the `MobileNavigation_Collapsible` component.
