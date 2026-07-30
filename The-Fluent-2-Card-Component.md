## Overview

A card is a container that holds information and actions related to a single concept or object, like a document or a contact.

> Cards can give information prominence and create predictable patterns. While they're very flexible, it's important to use them consistently for particular use cases across experiences.
>
> Source: Fluent 2 Design System

## References

[Card usage | Fluent 2 Design System](https://fluent2.microsoft.design/components/web/react/core/card/usage)

## Images

```text
Image Placeholder - A card with an image
```

```text
Image Placeholder - A card with no image
```

```text
Image Placeholder - A card with no image or action buttons
```

## Pre-requisites

There are no pre-requisites for this component.

## Implementation Steps

Cards can be used either as a standalone object or within a gallery. The more common use is within a gallery, but either is supported.

> The component auto-adjusts its height according to the amount of data provided. For example, with no image the box is smaller; with a large amount of description text the component increases in height.

### Card Properties

The properties below apply when the card is used in a gallery.

| Property | Value |
| -------- | ----- |
| Avatar | `ThisItem.Icon` |
| Title | `ThisItem.Title` |
| Subtitle | `ThisItem.Subtitle` |
| Preview Image | `ThisItem.Image` |
| Preview Description | `ThisItem.Description` |
| Action Buttons | See [Action Buttons](#action-buttons) |
| OnSelect | See [OnSelect](#onselect) |

> The gallery data source dictates the data labels, so a dataset can be built around this component. The properties above are examples rather than fixed values.

### Action Buttons

A table parameter holding one record per action button. The fields are described under [Action Buttons Table Properties](#action-buttons-table-properties).

```powerfx
Table(
    {
        ItemKey: "new",
        ItemDisplayName: "New",
        ItemIconName: "Add",
        ItemAppearance: "Primary",
        ItemIconStyle: "Regular",
        ItemTooltip: "Add new item"
    }
)
```

### OnSelect

Each `ItemKey` defined in the Action Buttons table is matched here so that every button carries out its own action.

```powerfx
Switch(
    Selected.ItemKey,
    "new",
    Notify("New clicked"),      // this can be any action
    "edit",
    Notify("Edit clicked")      // this can be any action
)
```

## Action Buttons Table Properties

| Field | Description |
| ----- | ----------- |
| `ItemKey` | Self-generated. Used when adding properties to the OnSelect property of the component so that each button acts accordingly. |
| `ItemDisplayName` | The text that appears on each action button. |
| `ItemIconName` | Icon names align with the Display Names of Power Apps icons. |
| `ItemAppearance` | The action button appearance: `Primary`, `Secondary`, `Outline`, `Subtle` or `Transparent`. |
| `ItemIconStyle` | The action button icon style: `Outline` or `Filled`. |
| `ItemTooltip` | A piece of text to use as a tooltip for each action button. |
