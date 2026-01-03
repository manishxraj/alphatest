# CLAUDE.MD - AI Assistant Context

## Project Overview

**Wanderlust Travels** is a modern, responsive travel website showcasing destinations and helping users plan their next adventure. This is a frontend-focused project built with vanilla HTML, CSS, and JavaScript - no frameworks or build tools required.

## Project Purpose

This is a demo/portfolio travel website featuring:
- Multiple responsive pages (Home, Destinations, About, Contact)
- Interactive UI elements and animations
- Destination filtering and search functionality
- Modern, professional design optimized for all devices

## Tech Stack

- **HTML5**: Semantic markup structure
- **CSS3**: Modern styling with Grid, Flexbox, custom properties
- **JavaScript (ES6+)**: Vanilla JS for interactivity
- **External Libraries**:
  - Font Awesome 6.4.0 (icons via CDN)
  - Unsplash (placeholder images)

## File Structure

```
alphatest/
├── index.html          # Homepage with hero, featured destinations, testimonials
├── destinations.html   # Full destinations catalog with filtering
├── about.html         # Company information and team
├── contact.html       # Contact form and FAQ
├── styles.css         # All styles (single CSS file)
├── script.js          # All JavaScript functionality
├── README.md          # User-facing documentation
└── CLAUDE.MD          # This file - AI assistant context
```

## Code Organization

### HTML Structure
- Consistent navigation component across all pages
- Semantic HTML5 elements (`<nav>`, `<section>`, `<footer>`)
- BEM-inspired class naming (e.g., `destination-card`, `hero-content`)
- Font Awesome icons via `<i>` tags with classes

### CSS Architecture
- Single `styles.css` file containing all styles
- Mobile-first responsive design
- CSS custom properties for colors (defined in `:root`)
- Organized sections with clear comments
- Animation classes (fade-in, etc.)

### JavaScript Patterns
- Single `script.js` file
- Event-driven architecture
- DOM manipulation using modern methods
- Form validation patterns
- Intersection Observer for scroll animations

## Design System

### Color Palette
```css
Primary Blue: #2563eb
Secondary Blue: #1e40af
Accent Orange: #f59e0b
Dark Text: #1f2937
Light Text: #6b7280
Background: #f9fafb
White: #ffffff
```

### Breakpoints
```css
Mobile: < 768px
Tablet: 768px - 1024px
Desktop: > 1024px
```

### Typography
- System font stack for performance
- Font sizes scale responsively
- Consistent heading hierarchy

## Key Features & Implementation

### 1. Responsive Navigation
- **Desktop**: Horizontal menu bar
- **Mobile**: Hamburger menu (toggle via `.hamburger` click)
- **Implementation**: `script.js` handles `.navbar` class toggling

### 2. Destination Filtering
- **Location**: `destinations.html`
- **Method**: Filter buttons with `data-region` attributes
- **Logic**: Shows/hides cards based on matching `data-region` values

### 3. Form Handling
- **Contact form**: Includes validation
- **Newsletter**: Email subscription (demo)
- **Pattern**: Prevent default, validate, show alert (no backend)

### 4. Animations
- **Scroll animations**: Intersection Observer watches `.fade-in` elements
- **Hover effects**: CSS transitions on cards and buttons
- **Page load**: Elements animate in on scroll

## Development Guidelines

### Making Changes

**Adding a New Destination:**
1. Open `destinations.html`
2. Copy an existing `.destination-card` block
3. Update image URL, title, region, price, rating
4. Add appropriate `data-region="region-name"` attribute
5. Ensure region matches a filter button value

**Modifying Styles:**
1. Locate relevant section in `styles.css`
2. Use existing color variables from `:root`
3. Maintain responsive breakpoints
4. Test on mobile, tablet, and desktop viewports

**Adding Interactivity:**
1. Add JavaScript to `script.js`
2. Use `DOMContentLoaded` wrapper for initialization
3. Follow event delegation patterns where appropriate
4. Use `querySelector`/`querySelectorAll` for DOM selection

### Code Style Preferences

- **Indentation**: 4 spaces (HTML/CSS/JS)
- **Quotes**: Double quotes for HTML attributes, single for JS strings
- **Naming**: kebab-case for CSS classes, camelCase for JavaScript variables
- **Comments**: Use descriptive comments for major sections
- **Consistency**: Match existing patterns in the codebase

## Important Context

### No Build Process
- This is a static website - no npm, webpack, or build tools
- All dependencies loaded via CDN
- Can be opened directly in browser or served via simple HTTP server
- No compilation or transpilation needed

### Image Strategy
- Currently using Unsplash URLs for placeholder images
- Images loaded via background-image CSS property
- Gradient overlays ensure text readability

### Demo Functionality
- Forms submit with `alert()` - no backend integration
- Search feature is demonstration only
- No actual booking or payment processing

## Common Tasks

### Testing Locally
```bash
# Option 1: Open directly
open index.html

# Option 2: Simple HTTP server (Python)
python -m http.server 8000

# Option 3: Simple HTTP server (Node.js)
npx serve .
```

### Browser Testing
- Test in Chrome, Firefox, Safari, Edge
- Use browser DevTools responsive mode for mobile testing
- Check console for any JavaScript errors

## Future Enhancement Ideas

- Backend integration (form submissions, database)
- User authentication and booking system
- Payment gateway integration
- CMS for managing destinations
- Blog section with articles
- Review/rating system with user accounts
- Multi-language support (i18n)
- Dark mode toggle
- Progressive Web App (PWA) features
- Performance optimization (lazy loading, image optimization)

## Working with AI Assistants

### Preferred Approach
- **Read before editing**: Always read existing files before making changes
- **Maintain consistency**: Follow existing patterns and conventions
- **Responsive design**: Ensure all changes work across device sizes
- **Test comprehensively**: Check changes on multiple pages if they affect shared components
- **Preserve functionality**: Don't break existing features when adding new ones

### Don't Assume
- Don't assume backend exists - this is frontend only
- Don't add build tools unless explicitly requested
- Don't add frameworks (React, Vue, etc.) without discussion
- Don't add unnecessary complexity

### Communication
- Explain significant changes clearly
- Point out potential issues or improvements
- Ask for clarification if requirements are unclear
- Suggest alternatives when appropriate

## Project Status

- **Current State**: Complete demo website
- **Production Ready**: For frontend demo purposes
- **Known Limitations**: No backend, demo functionality only
- **Browser Compatibility**: Modern browsers (last 2 versions)

## Contact & Support

For questions about this codebase or to request changes, refer to the contact information in `contact.html` or open an issue in the repository.

---

**Last Updated**: 2026-01-03
**Version**: 1.0
**Maintained By**: Project Owner
