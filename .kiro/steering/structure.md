# Project Structure

## File Organization

```
html-slide-system/
├── .kiro/                          # Kiro configuration and specs
│   ├── specs/html-slide-system/    # Feature specifications
│   │   ├── requirements.md         # Detailed requirements with acceptance criteria
│   │   ├── design.md              # System architecture and component design
│   │   └── tasks.md               # TDD implementation plan with checkboxes
│   └── steering/                   # AI assistant guidance (this folder)
├── .vscode/                        # VS Code workspace settings
├── idea.md                         # Original presentation content and templates
├── index.html                      # Main slide presentation file
└── package.json                    # Test dependencies and scripts
```

## Key Files

### `index.html`
- **Purpose**: Complete slide presentation with embedded CSS and JavaScript
- **Structure**: 9 sections (s0-s8) representing individual slides
- **Features**: Keyboard navigation, help overlay, print support, accessibility
- **Language**: Japanese content with English technical terms

### `idea.md`
- **Purpose**: Source material containing slide content and Context Pack templates
- **Sections**: 
  - A: Slide script (Markdown format)
  - B: Context Pack template (reusable specification template)
  - C: HTML slide skeleton (basis for index.html)
- **Usage**: Reference for content updates and template distribution

### `.kiro/specs/`
- **Purpose**: Formal specifications following Kiro's spec-driven approach
- **Pattern**: Requirements → Design → Tasks (TDD workflow)
- **Maintenance**: Update when adding features or changing requirements

## Content Organization

### Slide Structure (index.html)
```html
<section id="s0">  <!-- Title slide -->
<section id="s1">  <!-- Context Engineering intro -->
<section id="s2">  <!-- Kiro overview -->
<section id="s3">  <!-- Spec-First principles -->
<section id="s4">  <!-- Methodology mix -->
<section id="s5">  <!-- Case study -->
<section id="s6">  <!-- Anti-patterns -->
<section id="s7">  <!-- Templates -->
<section id="s8">  <!-- Summary & CTA -->
```

### CSS Organization (within index.html)
```css
/* Base styles (typography, layout) */
/* Component styles (header, sections) */
/* Help overlay styles */
/* Accessibility styles */
/* Print/PDF styles */
```

### JavaScript Organization (within index.html)
```javascript
// IIFE wrapper
// State management
// DOM element references
// Navigation functions
// Event handlers
// Initialization
```

## Naming Conventions

### HTML IDs and Classes
- **Sections**: `s0`, `s1`, `s2`, etc. (sequential slide numbers)
- **Components**: `kbd-help`, `slide-announcer`, `help-content`
- **Utility**: `sr-only` (screen reader only), `muted`, `foot`

### CSS Custom Properties
- `--fg`: Foreground text color (#111)
- `--muted`: Muted text color (#666)  
- `--line`: Border/divider color (#eee)

### JavaScript Variables
- **camelCase**: `currentIndex`, `isScrolling`, `lastScrollTime`
- **CONSTANTS**: `THROTTLE_DELAY`, `SCROLL_BEHAVIOR`
- **Elements**: Prefix with `$` or suffix with `El` for DOM references

## Development Patterns

### File Modifications
- **Single File**: All changes go into `index.html` (CSS and JS are embedded)
- **No Build Step**: Direct editing, no compilation required
- **Version Control**: Track `index.html` changes carefully due to size

### Testing Strategy
- **Playwright Tests**: Located in project root or `tests/` directory
- **Manual Testing**: Use browser dev tools and print preview
- **Cross-Browser**: Test in Chrome, Safari, Firefox, Edge

### Content Updates
1. Edit slide content in `idea.md` first (source of truth)
2. Apply changes to `index.html`
3. Update specs in `.kiro/specs/` if requirements change
4. Run tests to verify functionality

## Deployment

### Static Hosting
- **Requirements**: Any static file server (no server-side processing)
- **Options**: GitHub Pages, Netlify, Vercel, or local HTTP server
- **Assets**: Single `index.html` file (self-contained)

### PDF Generation
- **Method**: Browser print function → Save as PDF
- **Settings**: A4 landscape, margins minimal, background graphics enabled
- **Output**: One slide per page with proper page breaks