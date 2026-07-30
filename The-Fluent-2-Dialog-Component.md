## Overview

A dialog is a supplemental surface that can provide helpful interactions or require someone to take an action before they can continue their task, like confirming a deletion.

> Dialogs are often interruptions, so use them for important actions. If you need to give someone an update on an action they just took but that they don't need to act on, try a toast.
>
> Source: Fluent 2 Design System

## References

[Dialog usage | Fluent 2 Design System](https://fluent2.microsoft.design/components/web/react/core/dialog/usage)

## Images

```text
Image Placeholder - The Dialog Box in Modal mode (objects behind are selectable)
```

```text
Image Placeholder - The Dialog Box not in Modal mode (objects behind are not selectable)
```

## Pre-requisites

There are no pre-requisites for this component.

> As this is a form of notification, it must sit on top of every other object on each screen it is used on.

## Implementation Steps

### 1. Place the Component

Place the component on the screen where it is required and set the following properties:

| Property | Value |
| -------- | ----- |
| X | `Parent.Width/2 - Self.Width/2` |
| Y | `Parent.Height/2 - Self.Height/2` |
| Visible | `Self.DialogVisible` |

### 2. Trigger Visibility

Use the command `Fluent2_Dialog_1.SetVisibility()` wherever the visibility of the dialog box needs to be triggered.

> The component may be named differently depending on how many have been used.

## Parameters

### Modal

This Boolean confirms whether the screen can be interacted with while the component is visible. In the context of these standards it would typically be set to true. The settings in the component are such that if the component is Modal, the dialog close button in the top right corner is hidden.

### Header

A text parameter for the header of the dialog.

### Body

A text parameter for the body of the dialog.

### Primary and Secondary Buttons

The Primary and Secondary buttons each have two properties, and the inputs are the same for both groups.

`PrimaryButton` / `SecondaryButton`:

```powerfx
{
    ItemDisplayName: "Primary Button",
    ItemType: "Primary"
}
```

`PrimaryButtonOnSelect` / `SecondaryButtonOnSelect` can be any known action within Power Apps, for example:

```powerfx
Notify("Primary Button Selected")
```

Alternatively, use `!Self.Modal` to remove the dialog box.

### Close Button

This is set to `!Self.Modal`, because the Fluent 2 advice is to reduce the number of options on a component. If the component is Modal, there would be other options negating the need for the close button.

### Dialog Width

Whilst this can be changed, it does not need to be adjusted from its default value of `500`.