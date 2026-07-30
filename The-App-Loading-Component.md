## Overview

The `App_Loading` component provides a uniform presentation across all applications, giving an aesthetic view while a heavy amount of loading code is taking place. Microsoft's best practice is to place all heavy code on a landing screen rather than within the `App.OnStart` property, so that the rest of the app is able to load concurrently.

## Images

```text
Image Placeholder — App_Loading component rendered on a Loading Screen
```

## Pre-requisites

- The Buckeye Component Library must be added to the solution the component is being imported into.
- The Named Formula code must already be in place, as it supplies the `ApplicationName` value. This value also needs to be updated for the application.

## Implementation Steps

1. Create a new first screen in the Canvas Application and name the screen `Loading Screen`.
2. Insert the `App_Loading` component into the Loading Screen.
   - The component should automatically fill the whole screen and be automatically responsive when the application is used from various devices.
3. Set the component properties:

| Property | Value |
| -------- | ----- |
| HTML Text | `$"<center><b>Loading the {ApplicationName}</b>"` |
| HTMLFontSize | `If(App.Width < 500, 14, 18)` |
| BackgroundPictureURL | `BackgroundPicture` |
