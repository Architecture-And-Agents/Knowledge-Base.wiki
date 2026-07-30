## Overview

An accordion groups sections of related content that can be opened and closed.

> Accordions decrease cognitive load by letting people choose which sections of content they see, like questions in an FAQ. Never put information that's required for the current task inside an accordion. Consider a treatment that gives it more prominence.
>
> Source: Fluent 2 Design System

## References

[Accordion usage | Fluent 2 Design System](https://fluent2.microsoft.design/components/web/react/core/accordion/usage)

## Images

```text
Image Placeholder - Accordion component with all items collapsed
```

```text
Image Placeholder - Accordion component with an item expanded
```

## Pre-requisites

There are no pre-requisites for this component.

> As this is a form of notification, it must sit on top of every other object on each screen it is used on.

## Implementation Steps

Place the component on the screen where it is required.

## Parameters

### ExpandIcon

This record parameter holds the icons used for the expand and collapse states:

```powerfx
{
    Expand: "ChevronRight",
    Collapse: "ChevronDown"
}
```

### Items

This table parameter holds all the data required for the Accordion component:

```powerfx
Table(
    {
        Heading: "Heading1",
        Content: "Content1",
        Icon: "Add",
        ItemExpanded: false,
        ItemDisabled: false
    }
)
```

| Field | Type | Description |
| ----- | ---- | ----------- |
| `Heading` | Text | The header of the Accordion Item. |
| `Content` | Text | The content within the Accordion Item. |
| `Icon` | Text (required) | The description of a Power Apps icon. |
| `ItemExpanded` | Boolean (required) | Whether the item is stand-alone or can be expanded. |
| `ItemDisabled` | Boolean (required) | Whether the particular item is disabled. |

> `ItemDisabled` can be dynamically updated depending on the use case. For example, it may be true for one user and false for another.

### MultipleOpen

This Boolean parameter determines whether more than one item can be open at the same time. When set to `False`, expanding a new item collapses all other items.
