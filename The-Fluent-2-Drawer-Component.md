## Overview

A drawer is a secondary content surface that slides in from one edge of a layout. Use drawers for supplemental info and simple actions related to the main content.

> For short information that's related to a specific part of the main layout, a drawer may be overwhelming. Try a tooltip or a popover instead. If you need people to confirm an action they're trying to take, use a dialog.
>
> Source: Fluent 2 Design System

## References

[Drawer usage | Fluent 2 Design System](https://fluent2.microsoft.design/components/web/react/core/drawer/usage)

## Images

```text
Image Placeholder - The Drawer in Left Position
```

```text
Image Placeholder - The Drawer in Right Position
```

## Pre-requisites

There are no pre-requisites for this component.

## Implementation Steps

> While the drawer itself is quite bare, other objects can be placed on top of it and shown or hidden along with the drawer to give a better experience.

### 1. Place the Component

Place the component on every screen with the following properties:

| Property | Value |
| -------- | ----- |
| X | `App.Width - Self.Width - 5` |
| Y | `App.Height - Self.Height` |
| Visible | `Self.VisibleOutput` |
| Fill (optional) | `RGBA(0,0,0,0.15)` (this gives a shadow for the rest of the screen) |

### 2. Toggle Visibility

To toggle the visibility of the drawer, add the command:

```powerfx
Fluent2_Drawer_1.ToggleVisibility()
```

> `true` or `false` can be added within the parentheses if a multi-action command is not required.

### 3. Set Additional Parameters

There are additional parameters for the Drawer component, described under [Parameters](#parameters). These can either be hardcoded or passed via variables if the drawer serves several purposes.

## Parameters

### Buttons

A required table parameter with a default of:

```powerfx
Table(
    {
        ItemKey: "save",
        ItemDisplayName: "Save",
        ItemIconName: "Save",
        ItemAppearance: "Primary",
        ItemIconStyle: "Regular",
        ItemTooltip: ""
    },
    {
        ItemKey: "cancel",
        ItemDisplayName: "Cancel",
        ItemIconName: "Dismiss",
        ItemAppearance: "Secondary",
        ItemIconStyle: "Regular"
    }
)
```

The sub-parameters are:

| Field | Description |
| ----- | ----------- |
| `ItemKey` | A key to reference the record for other functions, for example using a `Switch` function. |
| `ItemDisplayName` | The wording stated on the button. |
| `ItemIconName` | Aligns with the Display Names of Power Apps icons. |
| `ItemAppearance` | `Primary`, `Secondary`, `Outline`, `Subtle` or `Transparent`. |
| `ItemIconStyle` | `Outline` or `Filled`. |
| `ItemTooltip` | A piece of text to use as a tooltip for each action button. |

### Drawer Width

An optional number parameter with a default setting of `400`. This dictates the width of the drawer component. When adjusting it, be mindful of other objects added with the drawer component and the overall screen size.

### Header

A required text parameter for the header text of the drawer component.

### Position

A required text parameter that places the drawer component on either side of the screen. The options are `Left` and `Right`. Best practice is to keep it on the right.
