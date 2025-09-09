# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Development Commands

### Local Development
- **Serve locally**: Open `index.html` directly in a web browser, or use a local HTTP server:
  ```bash
  # Using Python (if available)
  python -m http.server 8000
  # Using Node.js (if available)
  npx serve .
  ```

### Testing and Validation
- **HTML Validation**: Use W3C Markup Validator (https://validator.w3.org/) to check HTML validity
- **CSS Validation**: Use W3C CSS Validator (https://jigsaw.w3.org/css-validator/) to validate stylesheets
- **Cross-browser Testing**: Test in Chrome, Firefox, Safari, and Edge
- **Mobile Testing**: Test responsive design at common breakpoints (768px, 480px)
- **Print Testing**: Use browser's print preview to test print styles

### Code Quality
- **Format CSS**: Use Prettier or similar formatter for consistent styling
- **Optimize Images**: Compress any images added to maintain fast load times
- **Accessibility Testing**: Use browser dev tools or tools like WAVE to check accessibility

## Architecture Overview

### Project Structure
This is a static HTML resume website with a simple, flat file structure:
- `index.html`: Single-page application containing all resume content
- `styles.css`: Complete stylesheet with responsive design and animations
- `script.js`: Interactive features and smooth animations
- `README.md`: Comprehensive documentation and customization guide

### Design Pattern
The project follows a **component-based sectional design**:
- **Header**: Fixed contact information and name display
- **Navigation**: Sticky navbar with smooth scrolling between sections
- **Sections**: Modular content sections (About, Experience, Education, Skills, Projects, Contact)
- **Responsive Layout**: Mobile-first design with breakpoints at 768px and 480px

### Key Architectural Decisions

#### CSS Architecture
- **Utility-first approach**: Base styles, then component-specific styles
- **CSS Custom Properties**: Uses gradient colors (`#667eea` to `#764ba2`) as primary theme
- **Flexbox/Grid Layout**: Modern layout techniques for responsive design
- **BEM-like naming**: Semantic class names for maintainability

#### JavaScript Architecture
- **Progressive Enhancement**: Core functionality works without JavaScript
- **Intersection Observer**: Modern API for scroll-triggered animations
- **Event Delegation**: Efficient event handling for navigation and interactions
- **Modular Functions**: Separate functions for different interactive features

#### Content Structure
- **Semantic HTML5**: Uses proper semantic elements (`<header>`, `<nav>`, `<main>`, `<section>`)
- **Accessibility-First**: ARIA attributes and keyboard navigation support
- **SEO-Optimized**: Proper heading hierarchy and meta tags

### Interactive Features Implementation

#### Smooth Scrolling Navigation
- Uses `data-scroll` attributes to link navigation to sections
- Calculates navbar height offset for accurate positioning
- Highlights active navigation link based on scroll position

#### Animation System
- **CSS Transitions**: Hover effects and state changes
- **Intersection Observer**: Reveals sections as they enter viewport
- **Transform Animations**: Smooth translateY and scale effects

#### Mobile Responsiveness
- **Dynamic Mobile Menu**: JavaScript-created hamburger menu for small screens
- **Flexible Layouts**: Grid and flexbox adapt to different screen sizes
- **Touch-Friendly**: Appropriately sized interactive elements

### Customization Points

#### Theme Colors
Primary gradient can be changed by updating:
- Header background gradient
- Navigation active states  
- Skill tags background
- Section title underlines

#### Content Sections
Each section follows consistent structure:
- `.section-title` with decorative underline
- `.section-content` with max-width constraint
- Component-specific styling within each section

#### Animation Timing
Key animation values:
- Section reveal: `0.6s ease` transition
- Hover effects: `0.3s ease` transition  
- Typing animation: `100ms` character speed

### Performance Considerations
- **Minimal Dependencies**: Only uses Font Awesome for icons
- **Optimized CSS**: Efficient selectors and minimal repaints
- **Lazy Animations**: Intersection Observer prevents unnecessary animations
- **Print Optimized**: Separate print styles remove interactive elements

### Browser Compatibility
- **Modern Features**: Uses Intersection Observer, CSS Grid, Flexbox
- **Fallbacks**: CSS scroll-behavior with JavaScript fallback
- **Cross-Platform**: Works on all major browsers and mobile devices

## Deployment Options

### Static Hosting Services
- **GitHub Pages**: Push to repository, enable Pages in settings
- **Netlify**: Drag and drop deployment or Git integration  
- **Vercel**: Connect repository for automatic deployments
- **Traditional Hosting**: Upload files to web hosting public directory

### Development Workflow
1. **Edit Content**: Modify HTML sections with personal information
2. **Customize Styles**: Update CSS variables and component styles
3. **Test Locally**: Open in browser and test all interactive features
4. **Validate**: Check HTML/CSS validity and accessibility
5. **Deploy**: Upload to chosen hosting service

## Key Files for Customization

### Personal Information (`index.html`)
- Header section: Name, title, contact information
- About section: Professional summary
- Experience section: Work history with accomplishments
- Education section: Academic background
- Skills section: Technical and soft skills categorized
- Projects section: Notable work with links
- Contact section: Professional contact methods

### Styling (`styles.css`)
- Color scheme: Lines 27, 157, 293 (gradients)
- Layout breakpoints: Lines 401, 443 (responsive design)
- Animation timing: Lines 472, 302 (transitions)
- Component spacing: Throughout (padding, margins)

### Interactive Features (`script.js`)
- Smooth scrolling: Lines 4-23
- Section animations: Lines 25-44  
- Navigation highlighting: Lines 46-71
- Mobile menu: Lines 100-174
- Typing animation: Lines 176-220
