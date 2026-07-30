## Overview

A toast communicates the status of an action someone is trying to take or that something happened elsewhere in the app.

> Toasts are temporary surfaces. Use them for information that's useful and relevant, but not critical.
>
> Source: Fluent 2 Design System

## References

[Toast usage | Fluent 2 Design System](https://fluent2.microsoft.design/components/web/react/core/toast/usage)

## Images

A notification shown for a predetermined time.

```text
Image Placeholder - Toast Notification
```

## Pre-requisites

There are no pre-requisites for this component.

## Implementation Steps

### 1. Place the Component

Place the component on every screen with the following properties:

| Property | Value |
| -------- | ----- |
| X | `App.Width - Self.Width - 5` |
| Y | `App.Height - Self.Height` |
| Width | `350` |

### 2. Send a Toast

To send a notification to the Toast component, the action and parameters are:

```powerfx
'Fluent2 Toast_1'.SendToast(
    {
        Header: "Text",
        Icon: "Text",
        IconColor: "Text",
        IconFilled: Boolean,
        Body: "Text",
        Duration: Integer,
        ShowDismiss: Boolean,
        ShowTime: Boolean,
        ShowProgress: Boolean
    }
)
```

## Parameters

### Header

A required text parameter with a default of `"Header Text"`.

### Icon

A required text parameter holding the description of a Power Apps icon. Although it accepts any icon, the Fluent 2 advice is to use only certain ones. As this component will only be used for specific notifications, the following icons should be used, each paired with the `IconColor` shown:

| Icon | IconColor |
| ---- | --------- |
| `CheckmarkCircle` | `Color.Green` |
| `DismissCircle` | `Color.Red` |
| `Info` | `Color.Gray` |
| `Warning` | `Color.Orange` |

### IconColor

A required text parameter, aligned with the icons in the table above. The default is `Color.Gray`.

### IconFilled

A required Boolean parameter. It is made available, but should be kept at its default of `true`.

### Body

An optional text parameter for information beyond the Header. Default set to `""` (blank).

### Duration

An optional integer parameter for how long the notification should be displayed, in milliseconds. Default set to `5000` (5 seconds).

### ShowDismiss

An optional Boolean parameter to determine whether the dismiss (x) button should be made available as an option beyond the timer. Default is set to `true`.

### ShowTime

An optional Boolean parameter to display the time the notification was enacted. Default set to `true`.

### ShowProgress

An optional Boolean parameter to display the Fluent 2 progress bar, which highlights how long the notification will remain on display. Default is set to `true`.
