# TODO App - UI Guidelines

## Overview
This document outlines the UI guidelines for the TODO application. These guidelines ensure a consistent, user-friendly, and accessible interface across all screens and components.

## Design Principles

### 1. Simplicity and Clarity
- Keep the interface clean and uncluttered
- Use clear, concise language for labels and messages
- Avoid unnecessary visual elements that distract from core functionality
- Prioritize usability over decorative design

### 2. Consistency
- Use consistent styling and layout across all screens
- Maintain uniform spacing, sizing, and alignment
- Use consistent naming conventions for buttons and labels
- Apply the same visual hierarchy throughout the application

### 3. Accessibility
- Ensure all text has sufficient contrast ratios (WCAG AA standard minimum)
- Provide keyboard navigation support for all interactive elements
- Use semantic HTML and ARIA labels where appropriate
- Support screen readers with proper alt text and descriptions
- Maintain a minimum font size of 14px for readability

## Color Palette

### Primary Colors
- **Primary Blue**: `#0066CC` - Used for primary actions and buttons
- **Secondary Blue**: `#0052A3` - Used for hover states on primary elements

### Accent Colors
- **Success Green**: `#28A745` - For successful actions and completed tasks
- **Warning Yellow**: `#FFC107` - For warnings and pending items
- **Danger Red**: `#DC3545` - For errors, deletions, and high priority tasks

### Neutral Colors
- **White**: `#FFFFFF` - Backgrounds and card surfaces
- **Light Gray**: `#F8F9FA` - Secondary backgrounds
- **Dark Gray**: `#495057` - Secondary text
- **Black**: `#212529` - Primary text

## Typography

### Font Family
- **Primary**: System fonts (e.g., -apple-system, Segoe UI, Roboto) for optimal performance and consistency

### Font Sizes
- **Heading 1 (H1)**: 32px, font-weight 700
- **Heading 2 (H2)**: 24px, font-weight 700
- **Heading 3 (H3)**: 20px, font-weight 600
- **Body Text**: 16px, font-weight 400
- **Small Text**: 14px, font-weight 400
- **Extra Small Text**: 12px, font-weight 400

### Line Height
- **Headings**: 1.2
- **Body Text**: 1.5
- **Small Text**: 1.4

## Components

### Buttons
- **Primary Button**: Blue background (`#0066CC`), white text, 8px padding, 4px border-radius
- **Secondary Button**: Light gray background (`#F8F9FA`), dark text, 8px padding, 4px border-radius
- **Danger Button**: Red background (`#DC3545`), white text, 8px padding, 4px border-radius
- **Disabled State**: Gray background (`#E9ECEF`), gray text, cursor not-allowed
- **Hover State**: Darken background color by 10%
- **Active State**: Darken background color by 20%
- **Focus State**: Add visible focus outline (2px solid primary blue)

### Input Fields
- **Border**: 1px solid `#DDE0E3`
- **Border Radius**: 4px
- **Padding**: 8px 12px
- **Font Size**: 16px
- **Focus State**: Blue border (`#0066CC`), shadow effect
- **Error State**: Red border (`#DC3545`)
- **Placeholder Text**: `#999999`, font-style italic

### Cards
- **Background**: White (`#FFFFFF`)
- **Border**: 1px solid `#E9ECEF`
- **Border Radius**: 8px
- **Padding**: 16px
- **Shadow**: 0 1px 3px rgba(0, 0, 0, 0.1)

### Task List Items
- **Background**: White with subtle hover effect (light gray on hover)
- **Padding**: 12px 16px
- **Border Bottom**: 1px solid `#E9ECEF`
- **Completed Task**: Text color `#999999`, text-decoration line-through
- **Priority Indicator**: Left border with color-coded thickness:
  - **High**: 4px solid `#DC3545`
  - **Medium**: 4px solid `#FFC107`
  - **Low**: 4px solid `#28A745`

## Layout and Spacing

### Spacing Scale
- **XS**: 4px
- **S**: 8px
- **M**: 16px
- **L**: 24px
- **XL**: 32px
- **XXL**: 48px

### Page Layout
- **Max Width**: 1200px for desktop
- **Mobile Breakpoint**: 768px
- **Tablet Breakpoint**: 1024px
- **Default Padding**: 16px on all sides

## Responsive Design

### Mobile (< 768px)
- Single column layout
- Full-width buttons and inputs
- Larger touch targets (minimum 48px height)
- Simplified navigation

### Tablet (768px - 1023px)
- Two-column layout where appropriate
- Adjusted padding and margins

### Desktop (≥ 1024px)
- Multi-column layout
- Standard padding and margins
- Sidebar navigation (if applicable)

## Icons and Visual Elements

### Icons
- Use a consistent icon library (e.g., Font Awesome, Material Icons)
- Icon size: 16px for inline, 24px for buttons, 32px for headers
- Icon color: Match text color or use accent colors for specific states

### Loading States
- Display a loading spinner or progress bar
- Disable interactive elements during loading
- Show a loading message to the user

## Forms and Input

### Labels
- Always provide clear, descriptive labels for form fields
- Required fields should be marked with an asterisk (*)
- Label text color: Dark gray (`#495057`)

### Validation Messages
- Display error messages below the input field
- Use red text (`#DC3545`) for error messages
- Provide clear, actionable error messages (e.g., "Title is required" vs. "Error")

### Placeholder Text
- Use placeholders for hints, not instructions
- Keep placeholder text concise and helpful

## Navigation

### Header/Navigation Bar
- **Background**: Primary blue (`#0066CC`)
- **Text**: White
- **Height**: 60px
- **Sticky**: Consider sticky positioning for better UX on mobile

### Links
- **Color**: Primary blue (`#0066CC`)
- **Hover State**: Underline or darker shade
- **Visited State**: Darker blue (`#0052A3`)
- **Focus State**: Visible outline

## Feedback and Messaging

### Success Messages
- **Background**: Light green
- **Text**: Success green (`#28A745`)
- **Icon**: Checkmark icon
- **Duration**: Dismiss after 3 seconds

### Error Messages
- **Background**: Light red
- **Text**: Danger red (`#DC3545`)
- **Icon**: Exclamation or cross icon
- **Duration**: Keep visible until dismissed by user

### Warning Messages
- **Background**: Light yellow
- **Text**: Warning yellow (`#FFC107`)
- **Icon**: Warning triangle icon
- **Duration**: Dismiss after 5 seconds

## Animations and Transitions

### Timing
- **Fast**: 150ms for hover states and quick feedback
- **Normal**: 300ms for transitions and dialogs
- **Slow**: 500ms for page transitions

### Easing
- Use ease-in-out for most transitions
- Use ease-out for exit animations
- Use ease-in for entrance animations

## Accessibility Standards

- Follow WCAG 2.1 Level AA guidelines
- Ensure all interactive elements are keyboard accessible
- Provide focus indicators on all interactive elements
- Support system-level dark mode preferences where applicable
- Test with screen readers (NVDA, JAWS, VoiceOver)
