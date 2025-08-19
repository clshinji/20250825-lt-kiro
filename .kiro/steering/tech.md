# Technology Stack

## Core Technologies

- **HTML5**: Semantic markup with Japanese language support (`lang="ja"`)
- **CSS3**: Modern CSS with CSS custom properties, system fonts, print media queries
- **Vanilla JavaScript**: No external dependencies, ES6+ features, IIFE pattern
- **Playwright**: End-to-end testing framework for browser automation

## Build System

This is a **zero-build** project - no compilation, bundling, or preprocessing required.

### Development Workflow
```bash
# Install test dependencies
npm install

# Run tests
npm test

# Run tests with UI
npm test:ui

# Serve locally (any static server)
python -m http.server 8000
# or
npx serve .
```

## Architecture Patterns

### JavaScript Structure
- **IIFE (Immediately Invoked Function Expression)**: Encapsulates all code to avoid global pollution
- **Module Pattern**: Logical separation of concerns (SlideNavigator, HelpOverlay, etc.)
- **State Management**: Simple object-based state with controlled mutations
- **Event-Driven**: Keyboard events drive all interactions

### CSS Methodology
- **CSS Custom Properties**: Consistent theming with `--fg`, `--muted`, `--line`
- **System Fonts**: Native font stack for optimal performance and localization
- **Mobile-First**: Responsive design with `viewport` meta tag
- **Print-First**: Comprehensive `@media print` styles for PDF generation

## Performance Requirements

- **JavaScript Bundle**: Must stay under 2KB (uncompressed)
- **Throttling**: 50ms minimum between navigation actions
- **Smooth Scrolling**: `behavior: 'smooth'` for all transitions
- **Memory**: No memory leaks, proper event listener cleanup

## Browser Support

- **Primary**: Latest Chrome, Safari, Firefox, Edge (desktop)
- **Accessibility**: Full keyboard navigation, screen reader support
- **Print**: PDF generation via browser print functionality

## Code Quality Standards

### JavaScript
- Use `const`/`let`, avoid `var`
- Arrow functions for callbacks
- Template literals for string interpolation
- Destructuring for object/array access
- Early returns to reduce nesting

### CSS
- BEM-like naming for components (`.help-content`, `.help-backdrop`)
- Logical properties where appropriate
- Consistent spacing units (multiples of 4px/8px)
- Accessibility-first (focus states, screen reader classes)

### HTML
- Semantic elements (`<main>`, `<section>`, `<header>`)
- ARIA attributes for dynamic content
- Proper heading hierarchy (h1 → h2)
- Japanese typography considerations