# JavaScript Files

*Source: OutSystems 11 Documentation - Compiled from Reference and Application Logic sections*

## Overview

In OutSystems, JavaScript files are managed differently than traditional web development. The platform provides a structured approach to including and managing JavaScript code within your applications, whether for mobile apps, reactive web apps, or traditional web applications.

## JavaScript in OutSystems Modules

### Module-Level JavaScript

JavaScript in OutSystems is typically organized at the module level, where you can:

- Add JavaScript code through client actions
- Reference external JavaScript libraries
- Include custom JavaScript for specific functionality
- Manage JavaScript dependencies within your module structure

### jQuery Integration

OutSystems modules include built-in support for jQuery:

- **jQuery Version Property**: Each module has a jQuery Version property that determines which jQuery version is used across all screens and blocks
- **Supported Versions**: 
  - Not Applicable (for modules that don't need jQuery)
  - 1.8.3 (current recommended version)
  - 1.4.2 OS (older version, being deprecated)

## Adding JavaScript to Your Application

### 1. Client Actions with JavaScript

The primary method for adding JavaScript code in OutSystems:

- Create client actions in your module
- Add JavaScript nodes within these actions
- Write your JavaScript code directly in the JavaScript node editor
- These actions can be called from screens, blocks, or other client actions

### 2. External JavaScript Libraries

To include external JavaScript libraries:

- Use the Script element to reference external JavaScript files
- Add the library URL or upload the JavaScript file as a resource
- Reference the library in your application screens or blocks
- Ensure proper loading order for dependencies

### 3. JavaScript in Screens and Blocks

JavaScript can be included at the screen or block level:

- Add Script elements to specific screens
- Include JavaScript in block definitions for reusable components
- Use OnReady and OnRender events to execute JavaScript at appropriate times
- Reference JavaScript functions from client actions

## File Organization

### Resource Management

JavaScript files can be managed as resources in your OutSystems module:

- **Upload JavaScript Files**: Add .js files as resources in your module
- **Deployment**: Resources are deployed with your module
- **Versioning**: Resource files are versioned with your module
- **Organization**: Keep JavaScript files organized within your module's resource structure

### External References

For referencing external JavaScript libraries:

- **CDN References**: Link to JavaScript libraries hosted on CDNs
- **External URLs**: Reference JavaScript files hosted externally
- **Local Resources**: Upload and reference local JavaScript files as module resources

## Best Practices for JavaScript Files

### 1. File Organization

- Keep JavaScript files organized by functionality
- Use meaningful names for JavaScript resources
- Group related JavaScript files together
- Document JavaScript file purposes and dependencies

### 2. Loading and Performance

- Minimize the number of external JavaScript file references
- Consider file size and loading time
- Use minified versions of JavaScript libraries in production
- Load JavaScript files asynchronously when possible
- Place script references appropriately (in header or before closing body tag)

### 3. Dependency Management

- Clearly document JavaScript library dependencies
- Ensure proper loading order for dependent libraries
- Test JavaScript functionality across different browsers
- Keep external library references up to date

### 4. Maintenance

- Regular review of JavaScript files in use
- Remove unused JavaScript references
- Update JavaScript libraries to latest stable versions
- Test thoroughly after updating JavaScript dependencies

## JavaScript File Types

### Internal JavaScript

- JavaScript written directly in client actions
- JavaScript nodes within OutSystems logic flows
- Inline JavaScript in specific actions or events

### External JavaScript Files

- Third-party JavaScript libraries
- Custom JavaScript files uploaded as resources
- JavaScript files referenced from external URLs

### Framework JavaScript

- OutSystems platform JavaScript
- jQuery versions managed at module level
- Built-in JavaScript functionality provided by OutSystems

## Mobile vs Web Applications

### Mobile Apps

- JavaScript executes in the mobile WebView
- Consider mobile device capabilities and performance
- Test JavaScript on actual mobile devices
- Be mindful of file sizes for mobile networks

### Reactive Web Apps

- JavaScript executes in the browser
- Modern JavaScript features can be used
- Consider browser compatibility
- Use responsive JavaScript patterns

### Traditional Web Apps

- JavaScript follows traditional web patterns
- Consider older browser compatibility
- Legacy JavaScript support may be needed

## Integration with OutSystems

### Platform Integration

- JavaScript code can call OutSystems client actions
- OutSystems actions can trigger JavaScript functions
- Data can be passed between OutSystems logic and JavaScript
- Use $parameters and $actions to integrate with OutSystems

### Event Handling

- OnReady events for initialization JavaScript
- OnRender events for DOM manipulation
- Custom events can trigger JavaScript functions
- JavaScript can trigger OutSystems actions

## Security Considerations

### File Security

- Validate and sanitize any dynamic JavaScript
- Avoid storing sensitive data in JavaScript files
- Use HTTPS for all external JavaScript references
- Review third-party JavaScript libraries for security issues

### Content Security Policy

- Ensure JavaScript files comply with CSP requirements
- Avoid inline JavaScript when possible
- Use nonce or hash-based CSP when needed
- Test CSP compatibility with your JavaScript files

## Troubleshooting

### Common Issues

- **Loading Order**: Ensure dependencies load before dependent code
- **Version Conflicts**: Check for jQuery or library version conflicts
- **Path Issues**: Verify correct paths for JavaScript file references
- **Cross-Origin**: Address CORS issues for externally hosted files

### Debugging

- Use browser developer tools to debug JavaScript
- Check console for JavaScript errors
- Verify JavaScript file loads successfully
- Test JavaScript functionality in isolation

## Documentation

Always document:

- JavaScript file purpose and functionality
- Dependencies and required libraries
- Version requirements
- Integration points with OutSystems logic
- Any special configuration needed

By following these practices, you ensure that JavaScript files in your OutSystems applications are well-organized, maintainable, and performant.
