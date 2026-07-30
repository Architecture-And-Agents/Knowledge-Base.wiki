## Bottom Line Up Front (BLUF)

All new Canvas Apps are to be designed and developed using a Mobile-First approach and built using responsive design principles. Developers should focus on delivering an optimal mobile experience first, then progressively enhance the application for larger screens. Following this methodology results in applications that are more accessible, easier to maintain, and aligned with Microsoft's recommended Power Apps development practices.

![Diagram of responsive screen size breakpoints for Canvas Apps](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/ResponsiveScreenSize.png)

## References

[Responsive design guidelines in Power Apps | Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/guidance/coding-guidelines/responsive-design-guidelines)
[Create responsive layouts in Canvas Apps | Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/create-responsive-layout)

## Purpose

This guidance establishes the expectation that all new Power Apps Canvas Apps should be designed using a Mobile-First methodology unless a documented business requirement dictates otherwise. Adopting a Mobile-First approach promotes usability, consistency, accessibility, and maintainability while ensuring applications remain effective across phones, tablets, and desktop experiences.

## What is Mobile-First Design?

Mobile-First design is a user experience and application design methodology that begins by designing for the smallest screen and most constrained user experience first, typically a mobile phone. Once the mobile experience is optimized, the application is progressively enhanced to support larger form factors such as tablets and desktop browsers.

This approach encourages developers to focus on essential business processes, prioritize critical information, and create interfaces that remain intuitive regardless of device size. In Power Apps, Mobile-First design aligns closely with Microsoft's responsive design guidance for Canvas Apps and helps ensure applications can adapt effectively across multiple screen sizes and orientations.

## Why Mobile-First for Power Apps?

Designing mobile-first provides several benefits:

- Ensures critical business processes can be completed from any location and device.
- Improves usability by focusing on essential actions and reducing screen clutter.
- Encourages simpler, more maintainable user interfaces.
- Supports frontline workers and field-based users who primarily access applications from mobile devices.
- Reduces the risk of creating desktop-centric solutions that perform poorly on smaller screens.
- Aligns with Microsoft's recommended approach for creating responsive Canvas Apps.

## Canvas App Development Standards

### 1. Design for the Smallest Screen First

Developers should:

- Prioritize essential business functions.
- Minimize the number of controls displayed on a single screen.
- Use progressive disclosure techniques to present additional information only when required.
- Validate that all core business tasks can be completed comfortably on a mobile device.

### 2. Build Responsive Layouts

Canvas Apps should be designed using responsive design principles rather than fixed pixel-based positioning.

Developers should:

- Disable **Scale to Fit** where responsive behavior is required.
- Use relative sizing and positioning formulas.
- Design layouts that adapt to different screen dimensions.
- Test both portrait and landscape orientations where business requirements support device rotation.

### 3. Use Containers

Modern Canvas Apps should leverage:

- Vertical Containers
- Horizontal Containers
- Auto-layout Containers
- Grid Containers (where appropriate)

Containers provide dynamic layout management and significantly reduce maintenance effort compared to traditional X/Y positioning. Microsoft's guidance recommends container-based layouts as the foundation for responsive applications.

### 4. Optimize for Touch Interaction

Applications should:

- Use appropriately sized buttons and controls.
- Avoid densely packed user interfaces.
- Ensure users can complete tasks using touch input without requiring precision clicking.
- Minimize excessive scrolling where possible.

### 5. Test Across Device Types

Developers should validate applications against:

- Mobile phones
- Tablets
- Desktop browsers

Testing should confirm that functionality, readability, navigation, and overall usability remain consistent across all supported devices.

## Recommended Design Principles

When developing Canvas Apps:

✅ Prioritize business actions over visual complexity  
✅ Design for one-handed mobile usage where practical  
✅ Use responsive containers instead of absolute positioning  
✅ Keep navigation simple and intuitive  
✅ Optimize performance by limiting unnecessary controls and data retrieval  
✅ Support accessibility and readability standards  

Avoid:

❌ Fixed-width or fixed-height layouts  
❌ Desktop-only design assumptions  
❌ Excessive information density  
❌ Hard-coded screen dimensions  
❌ Reliance on mouse-specific interactions  