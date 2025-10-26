# Pharmich Cleaning & Remodeling

A modern, responsive website for Pharmich Cleaning & Remodeling services. This website showcases professional cleaning and home remodeling services with a clean, professional design.

## Features

### Design & User Experience
- **Fully Responsive**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Mobile-First**: Optimized for mobile viewing with hamburger menu navigation
- **Smooth Scrolling**: Enhanced navigation with smooth scroll effects
- **Interactive Elements**: Hover effects, animations, and transitions throughout

### Sections

1. **Hero Section**
   - Eye-catching gradient background with animated wave effect
   - Clear call-to-action buttons
   - Scroll indicator for better user guidance

2. **Services**
   - Six comprehensive service offerings:
     - Residential Cleaning
     - Commercial Cleaning
     - Kitchen Remodeling
     - Bathroom Renovation
     - Home Additions
     - General Repairs
   - Card-based layout with hover effects
   - Custom SVG icons for each service

3. **About**
   - Company introduction and values
   - Animated statistics counter showing:
     - 500+ Projects Completed
     - 450+ Happy Clients
     - 15 Years Experience
   - Professional image placeholder

4. **Gallery**
   - Grid-based portfolio showcase
   - Hover effects on gallery items
   - Prepared for lightbox integration

5. **Testimonials**
   - Auto-rotating testimonial slider
   - Manual navigation with dots
   - Pause on hover functionality
   - 5-star ratings display

6. **Contact**
   - Comprehensive contact information
   - Interactive contact form with validation
   - Visual feedback on form interactions
   - Address, phone, and email display

7. **Footer**
   - Quick links navigation
   - Social media integration
   - Company information
   - Copyright notice

### Technical Features

#### JavaScript Functionality
- Mobile menu toggle with animation
- Active navigation link highlighting based on scroll position
- Smooth scroll to sections
- Animated statistics counter triggered on scroll
- Testimonial slider with auto-play and manual controls
- Form validation and submission handling
- Scroll-reveal animations for service cards and gallery items
- Scroll-to-top button
- Debounced scroll events for better performance

#### CSS Features
- CSS Custom Properties (variables) for easy theming
- Flexbox and CSS Grid for modern layouts
- Smooth transitions and animations
- Mobile-responsive breakpoints
- Custom gradient backgrounds
- Box shadows for depth
- Keyframe animations

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with custom properties, flexbox, and grid
- **JavaScript (ES6+)**: Interactive functionality
- **Google Fonts**: Poppins font family
- **SVG Icons**: Scalable vector graphics for crisp icons

## File Structure

```
pharmichcleaningremodel/
│
├── index.html              # Main HTML file
├── css/
│   └── style.css          # All styles and responsive design
├── js/
│   └── main.js            # Interactive functionality
├── assets/                # Placeholder for images and media
└── README.md              # Project documentation
```

## Getting Started

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd pharmichcleaningremodel
   ```

2. Open the project:
   - Simply open `index.html` in your web browser
   - Or use a local development server:
     ```bash
     # Using Python 3
     python -m http.server 8000

     # Using Node.js http-server
     npx http-server
     ```

3. View in browser:
   - Navigate to `http://localhost:8000` (if using a server)
   - Or open `index.html` directly

### Customization

#### Colors
Edit the CSS custom properties in `css/style.css`:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #1e40af;
    --accent-color: #3b82f6;
    /* ... other colors */
}
```

#### Content
- Update text content directly in `index.html`
- Replace placeholder images in the `assets/` folder
- Modify service offerings in the services section
- Update testimonials with real client feedback
- Change contact information

#### Form Handling
The contact form currently logs to console. To integrate with a backend:
1. Modify the form submission handler in `js/main.js`
2. Add your API endpoint or email service
3. Update success/error messaging

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Optimizations

- Debounced scroll events
- CSS animations using transform and opacity
- Minimal JavaScript libraries (vanilla JS)
- Optimized images (when added)
- Lazy loading ready

## Future Enhancements

- [ ] Add actual project images to gallery
- [ ] Implement lightbox for gallery images
- [ ] Integrate with backend API for form submissions
- [ ] Add email notification system
- [ ] Implement blog section
- [ ] Add online booking system
- [ ] Integrate Google Maps for location
- [ ] Add customer portal/dashboard
- [ ] Implement dark mode toggle
- [ ] Add multilingual support

## Accessibility

- Semantic HTML structure
- ARIA labels for interactive elements
- Keyboard navigation support
- Sufficient color contrast
- Responsive text sizing

## License

Copyright © 2024 Pharmich Cleaning & Remodeling. All rights reserved.

## Contact

For questions or support, please contact:
- Email: info@pharmich.com
- Phone: (555) 123-4567
- Address: 123 Main Street, Your City, ST 12345

---

Built with care by the Pharmich team.
