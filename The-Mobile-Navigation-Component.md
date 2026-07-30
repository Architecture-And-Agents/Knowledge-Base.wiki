## Overview

The `MobileNavigation_Collapsible` component is a main navigation that should be applied to all new canvas apps. It should always be used together with the `SideNavigation_Collapsible` component.

## Images

### Collapsed

```text
Image Placeholder — MobileNavigation_Collapsible component in its collapsed state
```

### Expanded

```text
Image Placeholder — MobileNavigation_Collapsible component in its expanded state
```

## Pre-requisites

Initialization of this component and the `SideNavigation_Collapsible` component requires a table of navigation data to already be in place. The code for this forms part of the code explained on the Canvas App Named Formulas page. Complete the following to be confident the component is implemented correctly:

1. Add the Named Formula code.
2. For every screen the component is added to, add the following code to the **OnVisible** property. The `ItemID` for each screen must match the one in the `customNavigation` table in the Named Formula code:

   ```powerfx
   Set(varCurrentMenuID, 1);
   ```

> If the components are added in order, the pre-requisites do not need to be completed, as they should already be in place from the `SideNavigation_Collapsible` component stage.

## Implementation Steps

### 1. Confirm the Horizontal Container and Side Navigation

In a canvas application, a horizontal container and the `SideNavigation_Collapsible` component should already be on a new screen. If not, refer to the SideNavigation_Collapsible page.

### 2. Insert a Vertical Sub-Container

Insert a vertical container as a sub-container to the horizontal one.

### 3. Set the Vertical Container Properties

| Property | Value |
| -------- | ----- |
| Vertical Overflow | `Scroll` |
| Justify | `LayoutJustifyContent.Start` |
| Align | `LayoutAlignItems.Stretch` |
| Gap | `5` |
| Border radius — RadiusBottomLeft | `If(App.ActiveScreen.Width < 901, 0, 4)` |
| Border radius — others | `Self.RadiusBottomLeft` |
| Minimum width | `0` |
| Minimum height | `0` |
| Drop shadow | `DropShadow.None` |
| Padding | `0` (for all) |

### 4. Insert the Mobile Navigation Component

Once the container has been set, insert the `MobileNavigation_Collapsible` component and set the properties:

| Property | Value |
| -------- | ----- |
| Visible | `App.Width < 901` |
| Minimum width | `0` |
| Flexible height | `Off` / `false` |
| Height | `If(MobileNavigation_Collapsible_1.MenuExpanded, App.Height, (App.Height * 5%))` |
| AppTitle | `ApplicationName` |
| CurrentMenuID | `varCurrentMenuID` |
| MenuContent | `Filter(customNavigation, varUserType in Roles)` |
| ShowThemeSelector | `Off` / `false` |
| Environment Type | `varEnvironmentType` |

> The `SideNavigation_Collapsible_1` component object may be named differently in a particular screen. Adjust references to it accordingly.
