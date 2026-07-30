## Overview

Every new Canvas Application should be configured before any development begins. Applying these settings up front avoids rework later, as several of them affect how controls are laid out and how data is retrieved once screens and connections have been built.

Work through the settings below when creating a new Canvas Application. All of them are found in the **Settings** pane of Power Apps Studio.

## References

[Use Explicit Column Selection | Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/efficient-calculations#use-explicit-column-selection)

## General 

- Set the **Application Name**.
- Add a concise **Description** of the purpose of the application.
- Set `BuckeyeLogo_NoWords.png` as the **App icon**.
- Change the **Background fill** to `#ffffff`.

```text
Image Placeholder — Settings pane showing name, description, icon and background fill
```


- Set **Auto save** to On.
- If Dataverse is used as the data source, set **Can be used offline** to On.
- Set the **Data row limit** to its maximum of 2000.
  - This has no performance impact whether or not the higher limit is needed, so apply it up front to avoid revisiting this step.

```text
Image Placeholder — Auto save, Can be used offline and Data row limit settings
```

## Display

- Ensure **App layout** is set to Responsive.

```text
Image Placeholder — App layout set to Responsive
```

- Set **Show mobile device notifications area** to On.

```text
Image Placeholder — Show mobile device notifications area set to On
```

## Updates (Features)

- Ensure **Modern controls and themes** are enabled.
  - All Modern controls that have reached General Availability are used by default.

```text
Image Placeholder — Modern controls and themes enabled
```

- Set **Explicit column selection for SharePoint online** to On.
  - This limits the columns retrieved from SharePoint to those the application actually uses. See [References](#references).

```text
Image Placeholder — Explicit column selection for SharePoint online set to On
```
