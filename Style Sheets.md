# Style Sheets

*Source: OutSystems 11 Documentation - CSS and Themes*

## Overview

Style sheets in OutSystems are CSS files that define the visual presentation of your application. They are a core component of the OutSystems UI Framework and work together with Themes to control the look and feel of your apps.

## Style Sheet Hierarchy

Style sheets in OutSystems follow a specific hierarchy and precedence order:

1. **System style sheet** - For Container widgets in the Grid
2. **Block style sheet** - Styles defined at the block level
3. **Theme style sheet** - Includes base theme styles if specified
4. **Screen or Email style sheet** - Specific to individual screens or emails
5. **Theme extra style sheet** - Grid settings defined in Theme properties
6. **Styles Editor generated styles** - Styles created using the visual Styles Editor
7. **Inline styles** - Defined in Attributes or Extended Properties (highest priority)

## Editing Style Sheets

### Opening the Style Sheet Editor

You can edit CSS code in the Style Sheet Editor by:
- Double-clicking the **Style Classes** property on the **Properties** tab
- Clicking the **CSS** button in the Main Editor toolbar

### Style Sheet Scope

- **Module-level**: Select the tab with the app name to define styles available to all elements
- **Screen/Block-level**: Select the tab with the screen or block name to limit the scope to that specific element

## Style Sheet Locations

### Theme Style Sheet
Contains the main styles for your application and inherits from the base theme (if specified).

### Screen Style Sheet
Specific styles for individual screens that override theme styles.

### Block Style Sheet
Styles specific to reusable blocks.

## Importing External Style Sheets

Use the `@import` CSS at-rule in the Style Sheet Editor to bring in style rules from other valid stylesheets:

- Place the `@import` rule at the very top of the stylesheet
- Ensure the URL is publicly accessible to end-users' browsers

Example:
```css
@import url('https://fonts.googleapis.com/css?family=Roboto');
```

## Best Practices

1. **Centralize in Theme**: Add common styles in the theme stylesheet rather than duplicating across blocks and screens
2. **Use CSS Classes**: Prefer class selectors over ID selectors
3. **Avoid Inline Styles**: Keep styles in stylesheets for better maintainability
4. **Leverage CSS Variables**: Use CSS custom properties for consistent theming
5. **Follow Naming Conventions**: Use meaningful, descriptive class names

## Integration with OutSystems UI Framework

The OutSystems UI Framework provides:
- Base style sheets for Container widgets
- Pre-defined CSS for UI patterns
- Responsive design utilities
- Theme-specific styles that can be extended or overridden

## CSS Preprocessors

Note: OutSystems development tools don't support the use of CSS preprocessors (such as Sass or LESS) in apps. All styling must be done using standard CSS.
