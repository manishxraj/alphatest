# Wanderlust Travels - Travel Website

A modern, responsive travel website designed to showcase destinations and help users plan their next adventure.

## Features

- **Responsive Design**: Fully responsive layout that works on all devices (desktop, tablet, mobile)
- **Modern UI**: Clean, professional design with smooth animations and transitions
- **Multiple Pages**:
  - Homepage with hero section, featured destinations, and testimonials
  - Destinations page with filtering by region
  - About page with company information and team
  - Contact page with form and FAQ section
- **Interactive Elements**:
  - Mobile-friendly hamburger navigation
  - Search functionality for destinations
  - Newsletter subscription
  - Animated cards and sections
  - Filter destinations by region

## Pages

### 1. Home (index.html)
- Hero section with call-to-action
- Search bar for destinations
- Featured destinations grid
- Why choose us section
- Customer testimonials
- Newsletter subscription
- Footer with links and contact info

### 2. Destinations (destinations.html)
- Comprehensive list of travel destinations
- Filter by region (Europe, Asia, Americas, Africa, Oceania)
- Destination cards with pricing and ratings
- Interactive filtering system

### 3. About (about.html)
- Company history and mission
- Statistics and achievements
- Core values
- Team members
- Why choose us section

### 4. Contact (contact.html)
- Contact information cards
- Contact form with validation
- FAQ section
- Office hours
- Social media links

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with CSS Grid and Flexbox
- **JavaScript**: Interactive functionality and animations
- **Font Awesome**: Icon library
- **Google Fonts**: Typography (via system fonts)

## File Structure

```
├── index.html          # Homepage
├── destinations.html   # Destinations listing page
├── about.html         # About us page
├── contact.html       # Contact page
├── styles.css         # Main stylesheet
├── script.js          # JavaScript functionality
└── README.md          # Documentation
```

## Key Features

### Responsive Navigation
- Desktop: Horizontal navigation bar
- Mobile: Hamburger menu with smooth transitions

### Search Functionality
- Search destinations by location, date, and number of guests
- Demo functionality with user feedback

### Destination Cards
- Beautiful image backgrounds
- Pricing information
- Ratings display
- Interactive hover effects

### Contact Form
- Full validation
- Subject selection
- Message submission (demo)

### Animations
- Fade-in animations on scroll
- Hover effects on cards and buttons
- Smooth transitions throughout

## Color Scheme

- Primary Blue: `#2563eb`
- Secondary Blue: `#1e40af`
- Accent Orange: `#f59e0b`
- Dark Text: `#1f2937`
- Light Text: `#6b7280`

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome)

## Setup Instructions

1. Clone or download the repository
2. Open `index.html` in a web browser
3. No build process or dependencies required - it's pure HTML, CSS, and JavaScript!

## Customization

### Changing Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #1e40af;
    --accent-color: #f59e0b;
}
```

### Adding Destinations
Add new destination cards in `destinations.html` following the existing structure and include the `data-region` attribute for filtering.

### Modifying Content
All content is in HTML files and can be easily edited with any text editor.

## Future Enhancements

- Backend integration for form submissions
- Database for destinations
- User authentication and booking system
- Payment gateway integration
- Blog section
- Review and rating system
- Multi-language support
- Dark mode toggle

## Credits

- Images: Unsplash (placeholder images)
- Icons: Font Awesome
- Fonts: System fonts

## License

This is a demo project. Feel free to use and modify as needed.

## Contact

For questions or support, visit the Contact page or reach out at info@wanderlust.com
