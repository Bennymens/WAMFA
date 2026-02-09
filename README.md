# Wamfa Website

A modern, responsive sports website built with HTML, CSS, and JavaScript featuring match schedules, player profiles, blog posts, and contact information.

## Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Home Page**: Hero section with countdown timer, match results, latest news, and blog posts
- **Matches**: View upcoming and past match schedules with team details
- **Players**: Browse player profiles with videos and statistics
- **Blog**: Read latest articles and news with pagination
- **Contact**: Get in touch via contact form with address and contact details
- **Mobile Menu**: Hamburger menu for easy navigation on mobile devices

## Technology Stack

- HTML5
- CSS3 (Bootstrap 4)
- JavaScript (jQuery)
- Owl Carousel for sliders
- AOS (Animate On Scroll) for animations
- Font Awesome icons

## Running the Website Locally

### Option 1: Using Python (Recommended)

If you have Python installed, you can run a simple HTTP server:

**For Python 3.x:**
```bash
python -m http.server 8000
```

**For Python 2.x:**
```bash
python -m SimpleHTTPServer 8000
```

Then open your browser and navigate to: `http://localhost:8000`

### Option 2: Using Node.js

If you have Node.js installed, you can use `http-server`:

```bash
# Install http-server globally (one time only)
npm install -g http-server

# Run the server
http-server
```

Then open your browser and navigate to the URL shown in the terminal (usually `http://localhost:8080`)

### Option 3: Using Live Server (VS Code)

If you're using Visual Studio Code:

1. Install the "Live Server" extension
2. Right-click on `index.html`
3. Select "Open with Live Server"

### Option 4: Direct File Opening

You can also simply open `index.html` directly in your browser, but some features may not work properly without a server.

## File Structure

```
Wamfa/
├── index.html          # Home page
├── matches.html        # Matches page
├── players.html        # Players page
├── blog.html           # Blog listing page
├── single.html         # Single blog post page
├── contact.html        # Contact page
├── css/                # Stylesheets
│   ├── style.css       # Main stylesheet
│   ├── bootstrap/      # Bootstrap files
│   └── ...
├── js/                 # JavaScript files
│   ├── main.js         # Main JavaScript
│   ├── jquery-3.3.1.min.js
│   └── ...
├── images/             # Image assets
├── fonts/              # Font files
└── scss/               # SCSS source files
```

## Customization

### Changing Content

- Edit the HTML files directly to update text, images, and links
- Images are located in the `images/` folder
- Replace `images/logo.png` with your own logo

### Styling

- Main styles are in `css/style.css`
- SCSS source files are in the `scss/` folder if you want to compile custom styles
- Bootstrap variables can be customized in `css/bootstrap/`

### Colors

The website uses a dark theme with primary colors that can be customized in the CSS files.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Credits

- Template design by Colorlib
- Bootstrap framework
- jQuery and plugins
- Font Awesome icons

## License

This template is licensed under CC BY 3.0. More information: https://colorlib.com/wp/licence/

---

**Wamfa** - Your Sports Website
