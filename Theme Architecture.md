# Theme Architecture

*Source: OutSystems 11 Documentation - Themes and UI Framework*

## Overview

Theme architecture in OutSystems defines the structure and organization of visual elements that control the appearance of your applications. It's built on the OutSystems UI Framework and follows a hierarchical structure.

## OutSystems UI Architecture Components

### 1. The OutSystems UI Framework
The base of all user interfaces that provides:
- UI patterns for Web and Mobile applications
- Built-in responsive screen templates
- Customizable templates
- Live Style Guide defining patterns and styles

### 2. Built-in Screen Templates
- Created and maintained by OutSystems
- Ready to use for application development
- Separate sets for Web and Mobile
- Found at https://outsystemsui.outsystems.com

### 3. Custom Application Templates
- Templates you create for your applications
- Based on the OutSystems UI Framework
- Allow for brand-specific customization

### 4. Style Guide
A document with your brand theme colors and patterns:
- Ensures adherence to brand rules
- Maintains UI consistency
- Fosters usability
- Optimizes development process and user experience

### 5. Your Applications
- Contains all necessary modules
- Includes all CSS
- Created based on an application template

## Theme Structure

### Inheritance Model
Themes follow a hierarchical inheritance structure:
```
Base Theme (OutSystems UI)
    ↓
Custom Theme (Your modifications)
    ↓
Module Theme (Application-specific)
    ↓
UI Flow Theme (Section-specific)
    ↓
Screen/Block (Element-specific)
```

### Theme Components

#### Blocks
Themes consist of several blocks that define different screen sections:
- **Layout Block**: Main content container
- **Header Block**: Top section of the page
- **Menu Block**: Navigation elements
- **Footer Block**: Bottom section of the page
- **Info Balloon**: Tooltip-style information display
- **Pop-up Editor**: Modal editing interface
- **Email Block**: Email-specific layout

#### Placeholders
Blocks contain placeholders that define content areas:
- **MainContent**: Primary content area (required)
- **Title**: Page title section
- **Breadcrumbs**: Navigation breadcrumb trail
- **Actions**: Action buttons and controls
- **Header/Menu/Footer**: Structural placeholders

## CSS Architecture

### CSS Precedence in Themes
From lowest to highest priority:
1. System style sheet (Grid containers)
2. Block style sheets
3. Base theme style sheet
4. Screen/Email style sheets
5. Theme extra style sheet (Grid settings)
6. Styles Editor generated styles
7. Inline styles (Attributes/Extended Properties)

### CSS Organization
- **Base Theme CSS**: Core framework styles
- **Theme CSS**: Your customizations and overrides
- **Module CSS**: Application-specific styles
- **Screen/Block CSS**: Component-specific styles

## Theme Customization

### Levels of Customization

1. **CSS Variables**: Change theme colors and properties
2. **CSS Override**: Add new CSS rules to override base styles
3. **Theme Copy**: Create a copy of the base theme to modify
4. **Custom Blocks**: Create custom blocks with unique layouts

### Best Practices for Theme Architecture

1. **Use Base Themes**: Start with OutSystems UI as your foundation
2. **Create Theme Hierarchy**: Organize themes logically
3. **Centralize Common Styles**: Put shared styles in the base theme
4. **Use CSS Variables**: For consistent theming across the application
5. **Maintain Block Structure**: Follow the standard block and placeholder pattern
6. **Document Customizations**: Keep track of theme modifications
7. **Test Responsiveness**: Ensure themes work across devices

## Mobile vs Web Theme Architecture

### Web Themes
- Use Layout, Header, Menu, and Footer blocks
- Support multiple screen types (List, Edit, Show, etc.)
- Include breadcrumb and action placeholders

### Mobile Themes
- Simplified structure for mobile devices
- Focus on Content, HeaderLeft, HeaderRight, Title
- Include Bottom placeholder for navigation
- Support touch gestures and mobile interactions
- Event-driven architecture (compiled to JavaScript/React)

## Theme Versioning

OutSystems UI versions may deprecate certain patterns or introduce new features. To check your version:
1. Open Dependencies in Service Studio
2. Check In Use section
3. Find OutSystemsUI module version

## Integration with OutSystems Platform

Themes integrate with:
- **Service Studio**: Visual theme editing
- **Theme Editor**: GUI-based customization tool
- **Styles Editor**: Visual CSS editing
- **Screen Templates**: Pre-built layouts
- **UI Patterns**: Reusable components

This architecture ensures consistency, maintainability, and scalability across all OutSystems applications.
