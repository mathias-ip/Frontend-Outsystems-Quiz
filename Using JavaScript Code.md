# Using JavaScript Code

*Source: OutSystems 11 Documentation - Application Logic*
*Last updated: Apr 11, 2025*

## Overview

In OutSystems, the logic of your applications is implemented through **Actions**. While developing your applications, you can create your own custom actions and use the actions OutSystems provides you.

## Types of Actions

### OutSystems Built-in Actions
Actions that are defined by the platform and cannot be modified or inspected. You can use them in your action flows, such as:
- Entity Actions
- System Actions
- Role Actions

### Custom Actions
The actions that you create to define your business rules, fetch data from the database, run integrations with external systems, among other operations.

### Actions that Handle System Events
Actions that run at specific moments of the application life cycle, such as:
- When a web session starts
- When a mobile app resumes

You are able to design the flow of these actions according to your business rules.

## Actions in Reactive Web and Mobile Apps

The architecture of Reactive Web and Mobile apps is different from the architecture of Traditional Web and Service apps and this affects the type of actions available and in which context the logic runs.

### Client vs Server Logic
- **Traditional Web and Service apps**: All logic runs on the server
- **Reactive Web and Mobile apps**: Some logic runs on the server, some runs on the client (user's device)

### Important Considerations

When developing the logic of your Reactive Web and Mobile apps you must take into account that every time your client side logic needs to execute server side logic, the user's device will make a request to the server and wait for the server response. This communication requires that the user's device is online (connected to the internet).

## JavaScript Integration

OutSystems allows you to extend your applications with JavaScript code when needed for:
- Custom client-side logic
- Integration with third-party JavaScript libraries
- Advanced UI interactions
- Client-side data processing

### When to Use JavaScript
- Implementing features not available in OutSystems visual language
- Integrating with external JavaScript libraries or frameworks
- Creating custom client-side validations
- Implementing complex UI behaviors
- Accessing browser APIs

### Best Practices
- Keep JavaScript code modular and reusable
- Document your JavaScript functions
- Test JavaScript code thoroughly across browsers
- Minimize dependencies on external libraries
- Consider performance implications
- Use JavaScript only when necessary - prefer OutSystems native features when possible

## Related Topics
For more information, refer to:
- Actions in Reactive Web and Mobile Apps
- Actions in Web Applications
- Edit expressions
- Code Mentor - Logic suggestions
- Best practices for logic performance optimization
