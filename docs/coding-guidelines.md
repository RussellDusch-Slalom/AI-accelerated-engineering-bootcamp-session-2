# TODO App - Coding Guidelines

## Overview
This document outlines the coding guidelines and principles for the TODO application. These guidelines ensure code consistency, quality, and maintainability across the entire project, making it easier for all contributors to work together effectively.

## General Principles

### Code Quality and Clarity
- Write clean, readable code that is easy to understand and maintain
- Prioritize clarity over cleverness—code is read more often than it is written
- Use meaningful variable, function, and component names that clearly express intent
- Keep functions and components focused on a single responsibility
- Avoid deeply nested code; aim for a consistent indentation level
- Write self-documenting code that requires minimal comments for understanding

### DRY Principle (Don't Repeat Yourself)
- Avoid duplicating code; extract common logic into reusable functions or components
- Create utility functions for frequently used operations
- Use React component composition to avoid duplicating UI elements
- Keep helper functions in a centralized location for easy reuse

### KISS Principle (Keep It Simple, Stupid)
- Choose simplicity over complexity whenever possible
- Avoid over-engineering solutions for simple problems
- Use the most straightforward approach that meets the requirements
- Break down complex tasks into smaller, manageable pieces

## Code Formatting

### JavaScript/JSX Formatting
- **Indentation**: Use 2 spaces for indentation (no tabs)
- **Line Length**: Keep lines under 100 characters when practical
- **Semicolons**: Use semicolons at the end of statements
- **Quotes**: Use double quotes (`"`) for strings
- **Trailing Commas**: Include trailing commas in multiline arrays and objects

### Example:
```javascript
const config = {
  apiUrl: "https://api.example.com",
  timeout: 5000,
  retries: 3,
};

function fetchData(url, options = {}) {
  const {
    method = "GET",
    headers = {},
  } = options;
  
  return fetch(url, { method, headers });
}
```

### CSS Formatting
- **Indentation**: Use 2 spaces for indentation
- **Selectors**: Keep selectors simple and specific
- **Properties**: Use lowercase for property names and values
- **Spacing**: Add a space after property names and values
- **Organization**: Group related properties together

### Example:
```css
.task-item {
  padding: 12px 16px;
  margin-bottom: 8px;
  border-radius: 4px;
  background-color: #ffffff;
}

.task-item:hover {
  background-color: #f8f9fa;
}

.task-item.completed {
  text-decoration: line-through;
  color: #999999;
}
```

## Import Organization

### JavaScript Import Order
Organize imports in the following order, with blank lines between groups:

1. External dependencies (node_modules)
2. Internal components and utilities
3. Styles and assets

### Example:
```javascript
// External dependencies
import React, { useState, useEffect } from "react";
import PropTypes from "prop-types";

// Internal components
import TaskList from "./components/TaskList";
import TaskForm from "./components/TaskForm";

// Utilities
import { validateTask } from "./utils/validators";
import { sortTasks } from "./utils/helpers";

// Styles
import "./App.css";
```

### Import Best Practices
- Use named imports instead of default imports when possible
- Import only what you need from a module
- Avoid circular dependencies
- Keep imports at the top of the file

## Naming Conventions

### Variables and Functions
- Use camelCase for variable and function names
- Use descriptive names that indicate purpose or content
- Avoid single-letter variable names except for loop counters

### Example:
```javascript
// Good
const taskList = [];
const isCompleted = true;
function calculateTaskDueDate() { }

// Avoid
const tl = [];
const comp = true;
function calc() { }
```

### React Components
- Use PascalCase for component names
- Name components after their primary purpose
- Avoid generic names like "Container" or "Wrapper"

### Example:
```javascript
// Good
function TaskList() { }
function TaskForm() { }
function PriorityBadge() { }

// Avoid
function Container() { }
function Comp() { }
function T() { }
```

### Constants
- Use UPPER_SNAKE_CASE for constants
- Group related constants together
- Define constants at the module level or in a separate constants file

### Example:
```javascript
const API_BASE_URL = "https://api.example.com";
const DEFAULT_PAGE_SIZE = 10;
const TASK_PRIORITY_LEVELS = ["Low", "Medium", "High"];
```

## Code Organization

### File Structure
- Keep related files together in the same directory
- Use descriptive folder and file names
- Limit file size to maintain readability (aim for under 300 lines)
- Keep test files alongside the code they test

### Component Structure
- Place state and props at the top of the component
- Group related logic and handlers together
- Place render logic at the bottom
- Extract complex logic into custom hooks

### Example:
```javascript
function TaskList({ tasks, onEdit, onDelete }) {
  // State
  const [filter, setFilter] = useState("all");
  
  // Handlers
  const handleFilterChange = (newFilter) => {
    setFilter(newFilter);
  };
  
  const filteredTasks = tasks.filter(task => {
    if (filter === "completed") return task.isCompleted;
    if (filter === "pending") return !task.isCompleted;
    return true;
  });
  
  // Render
  return (
    <div className="task-list">
      {filteredTasks.map(task => (
        <TaskItem
          key={task.id}
          task={task}
          onEdit={onEdit}
          onDelete={onDelete}
        />
      ))}
    </div>
  );
}
```

## Code Quality Standards

### Comments and Documentation
- Write comments that explain "why," not "what"
- Keep comments up-to-date with code changes
- Use JSDoc comments for functions and components
- Avoid obvious comments that just repeat the code

### Example:
```javascript
// Good
// Calculate due date offset to handle tasks that span weekends
function calculateDueDate(startDate, durationDays) {
  const offset = Math.floor(durationDays / 5) * 2;
  return new Date(startDate.getTime() + (durationDays + offset) * 86400000);
}

// Avoid
// Set result to undefined
let result = undefined;
```

### Error Handling
- Always handle errors gracefully
- Provide meaningful error messages to users
- Log errors appropriately for debugging
- Use try-catch blocks for asynchronous operations

### Example:
```javascript
async function fetchTasks() {
  try {
    const response = await fetch("/api/tasks");
    if (!response.ok) {
      throw new Error(`Failed to fetch tasks: ${response.statusText}`);
    }
    return await response.json();
  } catch (error) {
    console.error("Error fetching tasks:", error);
    throw new Error("Unable to load tasks. Please try again later.");
  }
}
```

## Linting and Formatting

### ESLint
- Use ESLint to enforce code quality and consistency
- Follow the project's ESLint configuration
- Fix linting errors before committing code
- Run ESLint with: `npm run lint`

### Prettier (Optional but Recommended)
- Use Prettier for automatic code formatting
- Configure Prettier to match ESLint rules
- Format code before committing: `npm run format`
- Integrate Prettier with your editor for automatic formatting on save

### Pre-commit Hooks
- Consider setting up pre-commit hooks to run linters automatically
- Prevent committing code that doesn't pass linting checks

## Best Practices

### React Best Practices
- Use functional components and hooks over class components
- Keep components small and focused
- Use keys when rendering lists
- Avoid inline function definitions in render; extract them outside
- Use PropTypes or TypeScript for type checking

### Performance Considerations
- Use React.memo for components that don't need frequent re-renders
- Use useCallback for memoized callback functions
- Avoid unnecessary state updates and re-renders
- Optimize bundle size by lazy-loading components when appropriate

### Accessibility
- Use semantic HTML elements
- Include proper ARIA labels and attributes
- Ensure keyboard navigation support
- Test with screen readers during development

### Security
- Sanitize user input to prevent XSS attacks
- Never expose sensitive information in comments or logs
- Use environment variables for API keys and secrets
- Keep dependencies up-to-date to address security vulnerabilities

## Git Commit Guidelines

### Commit Messages
- Use clear, descriptive commit messages
- Use the imperative mood ("Add feature" not "Added feature")
- Keep the first line under 50 characters
- Provide additional context in the commit body if needed

### Example:
```
Add task filtering by priority

- Implement filter dropdown in TaskList component
- Add getPriority utility function for filtering logic
- Update tests for new filtering functionality
```

### Branching
- Use descriptive branch names that indicate the feature or fix
- Use lowercase and hyphens for branch names
- Prefix branch names with the ticket or issue number if applicable

### Example Branch Names:
```
feature/task-filtering
bugfix/task-deletion-error
docs/update-readme
```

## Continuous Improvement

- Regularly review and update these guidelines
- Learn from code reviews and team discussions
- Stay informed about language and framework updates
- Share knowledge and best practices with the team
- Use these guidelines to provide constructive feedback during code reviews
