# STAA: Seattle Tsinghua Alumni Association Website

A modern, responsive website template for the Seattle Tsinghua Alumni Association.

## Features

- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Modern Layout**: Clean and professional design with Tsinghua University branding
- **Interactive Elements**: Smooth scrolling navigation, contact form, and animations
- **Event Showcase**: Dedicated section for upcoming events and activities
- **Member Benefits**: Highlights of association membership benefits
- **Contact Integration**: Contact form and social media links

## File Structure

```
website/
├── index.html          # Main HTML page
├── styles.css          # CSS styling
├── script.js           # JavaScript functionality
├── images/             # Image assets
│   ├── tsinghua-logo.png
│   ├── seattle-skyline.jpg
│   ├── group-photo.jpg
│   ├── networking-event.jpg
│   ├── lunar-new-year.jpg
│   └── tech-seminar.jpg
└── README.md           # This file
```

## Getting Started

1. **View the Website**: Open `index.html` in your web browser
2. **Customize Content**: Edit the HTML content in `index.html` to match your specific needs
3. **Modify Styling**: Update `styles.css` to change colors, fonts, or layout
4. **Add Functionality**: Extend `script.js` for additional interactive features

## Customization

### Colors
The website uses Tsinghua University's signature color (#722F37). You can modify this in `styles.css`:

```css
/* Main brand color */
color: #722F37;
background: #722F37;
```

### Content
Update the following sections in `index.html`:
- Contact information (email, phone, address)
- Event details and dates
- Member statistics
- About section text

### Images
Replace images in the `images/` folder with your own:
- Logo: Replace `tsinghua-logo.png`
- Hero image: Replace `seattle-skyline.jpg`
- Event photos: Replace event-specific images

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge

## Contact Form

The contact form currently shows an alert message. To make it functional, you'll need to:
1. Set up a backend service to handle form submissions
2. Update the JavaScript in `script.js` to send data to your server
3. Consider using services like Netlify Forms, Formspree, or EmailJS for easy integration

## Deployment

You can deploy this website to:
- **GitHub Pages**: Push to a GitHub repository and enable Pages
- **Netlify**: Drag and drop the folder to Netlify
- **Vercel**: Connect your repository to Vercel
- **Traditional Web Hosting**: Upload files via FTP

## License

This template is free to use and modify for the Seattle Tsinghua Alumni Association.
