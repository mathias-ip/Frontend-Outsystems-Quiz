# CSS - Classes and Variables

## CSS Classes in OutSystems

### Applying CSS Classes
CSS classes are the primary way to style elements in OutSystems applications. They provide a reusable and maintainable approach to styling.

#### Static CSS Classes
- **Mobile and Reactive Web apps**: Use the Style Classes property with quoted class names separated by spaces
  - Example: `"bold red underline"`
- **Traditional Web apps**: Use class names without quotes, separated by spaces
  - Example: `bold red underline`

#### Dynamic CSS Classes
Apply CSS classes dynamically using expressions:
- **Mobile and Reactive Web apps**: Use expressions in the Style Classes field
- **Traditional Web apps**: Use the `class` attribute in Extended Properties

### CSS Class Best Practices
1. **Use meaningful class names**: Choose descriptive names that indicate the purpose or function
2. **Follow naming conventions**: Use consistent naming patterns across your application
3. **Avoid ID selectors**: The platform manages element IDs, which can change. Always use class selectors
4. **Centralize common classes**: Define reusable classes in the theme stylesheet

## CSS Variables

### What are CSS Variables?
CSS variables (also known as CSS custom properties) allow you to define reusable values that can be used throughout your stylesheet. They make it easy to maintain consistent styles and enable theme customization.

### Benefits of CSS Variables
1. **Maintainability**: Change a value in one place and it updates everywhere
2. **Consistency**: Ensure consistent styling across your application
3. **Theme customization**: Easy to create different themes by changing variable values
4. **Reduced code duplication**: Reference the same value multiple times without repetition

### Using CSS Variables in OutSystems

#### Defining CSS Variables
Define CSS variables in your theme stylesheet, typically in the `:root` selector for global accessibility:

```css
:root {
    --primary-color: #007bff;
    --secondary-color: #6c757d;
    --font-size-base: 16px;
    --spacing-unit: 8px;
    --border-radius: 4px;
}
```

#### Using CSS Variables
Reference CSS variables using the `var()` function:

```css
.button-primary {
    background-color: var(--primary-color);
    border-radius: var(--border-radius);
    padding: calc(var(--spacing-unit) * 2);
}

.heading {
    color: var(--primary-color);
    font-size: calc(var(--font-size-base) * 1.5);
}
```

### Common CSS Variables Patterns

#### Color Variables
```css
:root {
    --color-primary: #007bff;
    --color-secondary: #6c757d;
    --color-success: #28a745;
    --color-danger: #dc3545;
    --color-warning: #ffc107;
    --color-info: #17a2b8;
    --color-light: #f8f9fa;
    --color-dark: #343a40;
}
```

#### Spacing Variables
```css
:root {
    --space-xs: 4px;
    --space-sm: 8px;
    --space-md: 16px;
    --space-lg: 24px;
    --space-xl: 32px;
}
```

#### Typography Variables
```css
:root {
    --font-family-base: 'Arial', sans-serif;
    --font-size-xs: 12px;
    --font-size-sm: 14px;
    --font-size-md: 16px;
    --font-size-lg: 18px;
    --font-size-xl: 24px;
    --line-height-base: 1.5;
}
```

### Variable Scope
- **Global variables**: Defined in `:root`, accessible everywhere
- **Local variables**: Defined within a specific selector, only accessible to that element and its children

```css
:root {
    --global-color: #007bff;
}

.card {
    --card-padding: 16px;
    padding: var(--card-padding);
    color: var(--global-color);
}
```

### Best Practices for CSS Variables

1. **Use descriptive names**: Variable names should clearly indicate their purpose
2. **Group related variables**: Organize variables by category (colors, spacing, typography)
3. **Provide fallback values**: Use the second parameter in `var()` for fallback
   ```css
   color: var(--primary-color, #007bff);
   ```
4. **Document your variables**: Add comments explaining the purpose of each variable
5. **Avoid overuse**: Don't create variables for values used only once
6. **Consider theme variations**: Structure variables to support multiple themes

### Theme Customization with CSS Variables
CSS variables make it easy to create multiple themes:

```css
/* Light theme (default) */
:root {
    --bg-color: #ffffff;
    --text-color: #333333;
}

/* Dark theme */
.theme-dark {
    --bg-color: #1a1a1a;
    --text-color: #f0f0f0;
}

/* Usage */
body {
    background-color: var(--bg-color);
    color: var(--text-color);
}
```

## Integration with OutSystems UI Framework
The OutSystems UI Framework uses CSS variables extensively for theme customization. You can override these variables in your custom theme to match your brand guidelines while maintaining the framework's structure and patterns.
