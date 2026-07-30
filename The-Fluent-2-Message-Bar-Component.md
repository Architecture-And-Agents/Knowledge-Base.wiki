## Overview

A message bar communicates important information about the state of the entire product or the surface where it appears, such as a page, drawer, dialog, or card.

> If the message is intended to prevent a destructive action, try a dialog instead. If the message is time-sensitive, but relates to an activity or status from a different location, try a toast notification instead.
>
> Source: Fluent 2 Design System

## References

[Message bar usage | Fluent 2 Design System](https://fluent2.microsoft.design/components/web/react/core/messagebar/usage)

## Images

```text
Image Placeholder - Success Message
```

```text
Image Placeholder - Information Message with a link
```

```text
Image Placeholder - Error Message with a single Action button
```

```text
Image Placeholder - Warning Message with two Action buttons
```

## Pre-requisites

There are no pre-requisites for this component.

## Implementation Steps

### 1. Place the Component

The `Fluent2_MessageBar` component should be placed outside any containers and on top of all other objects on every screen.

| Property | Value |
| -------- | ----- |
| X | `0` |
| Y | `0` |

> The component auto-adjusts its height according to the number of messages on show.

### 2. Send a Notification

To send a notification to the Message Bar component, the action and parameters are:

```powerfx
'Fluent 2 Message Bar_1'.Notify(
    NotificationType.Warning,
    "Title",
    "Message",
    Duration,
    {
        LinkText: "Link Text",
        LinkURL: "www.powerplatformlewis.com"
    },
    {
        ItemDisplayName: "Accept",
        ItemKey: Blank()
    },
    {
        ItemDisplayName: "Reject",
        ItemKey: Blank()
    }
)
```

## Parameters

### Notification Type

A required parameter for the notification type, which is one of:

- `NotificationType.Warning`
- `NotificationType.Success`
- `NotificationType.Information`
- `NotificationType.Error`

### Title

A required text parameter with a default of `"Header Text"`.

### Message

An optional text parameter with a default of `""`, meaning it would be blank. Can be used when additional information is required.

### Duration

An optional integer parameter for how long the notification should be displayed, in milliseconds. Default set to `5000` (5 seconds).

### Link

An optional record parameter which requires two key/value pairs:

| Key | Description |
| --- | ----------- |
| `LinkText` | The text that is displayed. |
| `LinkURL` | A text value in the form of a URL. |

### Action1 and Action2

Two optional parameters, for one or two action buttons. Each action button has a set of key/value pairs:

| Key | Description |
| --- | ----------- |
| `ItemDisplayName` | The text that is displayed on the button. |
| `ItemKey` | The action the button carries out. |

> `Blank()` can be used for `ItemKey` when adding the message command.
