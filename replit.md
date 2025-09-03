# Overview

This is a flashcard study application focused on science education, covering multiple subjects including physics, chemistry, biology, astronomy, and ecology. The application provides an interactive learning experience where users can study subject-specific flashcards with questions and answers, and track their progress by marking cards as known or unknown.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture

The application uses a vanilla HTML/CSS/JavaScript architecture with a simple multi-page structure:

- **Static HTML Pages**: Each subject has dedicated flashcard pages (e.g., `physics-flashcard.html`, `chemistry-flashcard.html`)
- **Dual View System**: Each subject implements two views - a main flashcard view and a sidebar variant
- **Card-Based Interface**: Individual flashcards are structured as HTML elements with question/answer pairs
- **Interactive Elements**: Uses inline JavaScript event handlers for card navigation and answer toggling

## Design Pattern Decisions

**Multi-Page vs Single Page Application**: The project chose a multi-page approach over an SPA framework, likely for simplicity and direct file-based navigation. This reduces complexity but may result in code duplication across subject pages.

**Inline JavaScript**: Event handlers are embedded directly in HTML rather than using external JavaScript files. The `script.js` file exists but appears unused, suggesting either incomplete implementation or a design decision to keep interactions simple.

**CSS-Based Styling**: Uses a single `style.css` file for consistent theming across all subject flashcards, implementing a dark theme with mobile-responsive design using viewport-based units.

**Static Content Structure**: Flashcard content is hardcoded in HTML rather than dynamically loaded from external data sources, making content updates require direct file modifications.

## Navigation Architecture

- **Home Page**: Central hub (`index.html`) for accessing different subject areas
- **Cross-Page Links**: Navigation between main and sidebar views using direct HTML links
- **Subject Isolation**: Each scientific subject operates as an independent module with its own HTML files

## Visual Design System

**Mobile-First Responsive Design**: Uses viewport units (vw, vh) for scaling across device sizes
**Dark Theme**: Consistent dark color scheme (#2C2C2E background) across all pages
**Card-Based Layout**: Flashcards use a standardized visual structure with question/answer/action button patterns
**Image Support**: Some cards include diagram images (biology_q1.png, chemistry_q1.png, etc.)

# External Dependencies

## Frontend Dependencies
- **No JavaScript Frameworks**: Pure vanilla JavaScript implementation
- **No CSS Frameworks**: Custom CSS without external styling libraries
- **Font Stack**: Uses system fonts (-apple-system, BlinkMacSystemFont, Segoe UI, Roboto)

## Media Assets
- **Subject-Specific Images**: Each subject area references diagram images (physics_q1.png, chemistry_q2.png, biology_q1.png)
- **Static Image Hosting**: Images appear to be locally hosted rather than using external CDNs

## Development Tools
- **Code Analysis**: Includes Semgrep configuration for security scanning (`.config/.semgrep/semgrep_rules.json`)
- **No Build Process**: Direct HTML/CSS/JS files without compilation or bundling steps

## Notable Absences
- **No Database**: All content is static HTML with no data persistence
- **No Backend Services**: Purely client-side application
- **No User Authentication**: No login or user management system
- **No Progress Persistence**: User progress appears to reset between sessions
- **No External APIs**: Self-contained application without third-party service integration