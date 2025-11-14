# The First 11: A Jordan Legacy

A stunning single-page showcase website celebrating the first 11 Air Jordan sneakers (1985-1995), featuring an immersive scrolling experience with beautiful animations and responsive design.

## Live Demo

🔗 [View Live Site](#) _(Coming soon after Netlify deployment)_

## Features

- **Interactive Navigation**: Sticky navigation bar with active state indicators as you scroll through each Jordan model
- **Scroll Animations**: Smooth fade-in animations using Intersection Observer API
- **Responsive Design**: Fully optimized for mobile, tablet, and desktop viewing
- **Historical Content**: Detailed information about each Air Jordan model from I through XI
- **Modern UI**: Built with Tailwind CSS for a sleek, contemporary design
- **High-Quality Images**: Sneaker images sourced from StockX with fallback placeholders
- **Scroll-to-Top Button**: Convenient button to quickly return to the top of the page

## Tech Stack

- **HTML5**: Semantic markup
- **CSS3**: Custom animations and transitions
- **Tailwind CSS**: Utility-first CSS framework (via CDN)
- **JavaScript (Vanilla)**: Intersection Observer API for scroll animations and navigation state
- **Google Fonts**: Inter font family

## Project Structure

```
jordans-site/
├── index.html          # Main HTML file with embedded CSS and JavaScript
├── .gitignore          # Git ignore file
└── README.md           # Project documentation
```

## Getting Started

### Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/GrowthScienceAI/jordans-site.git
   cd jordans-site
   ```

2. Open [index.html](index.html) in your browser:
   ```bash
   open index.html
   ```

   Or use a local server (recommended):
   ```bash
   # Using Python 3
   python3 -m http.server 8000

   # Using Node.js with npx
   npx serve
   ```

3. Visit `http://localhost:8000` in your browser

### Deployment

This is a static website with no build process required. Simply deploy the [index.html](index.html) file to any static hosting service:

- **Netlify**: Drag and drop the folder or connect your Git repository
- **Vercel**: Import your GitHub repository
- **GitHub Pages**: Enable in repository settings
- **Cloudflare Pages**: Connect your repository

## The Sneakers Featured

1. **Air Jordan I "Chicago"** (1985) - The one that started it all
2. **Air Jordan II "Chicago"** (1986) - Luxury Italian craftsmanship
3. **Air Jordan III "White Cement"** (1988) - Introduced the Jumpman logo
4. **Air Jordan IV "Bred"** (1989) - "The Shot" shoe
5. **Air Jordan V "Grape"** (1990) - Fresh Prince icon
6. **Air Jordan VI "Black Infrared"** (1991) - First championship shoe
7. **Air Jordan VII "Olympic"** (1992) - Dream Team gold
8. **Air Jordan VIII "Aqua"** (1993) - All-Star exclusive
9. **Air Jordan IX "Olive"** (1993) - The global shoe
10. **Air Jordan X "Chicago"** (1995) - "I'm back" return
11. **Air Jordan XI "Concord"** (1995) - The ultimate grail

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Contributing

This is a showcase project. Feel free to fork and customize with your own content!

## License

This project is open source and available for educational purposes.

## Acknowledgments

- Sneaker images from StockX
- Design inspiration from modern sneaker culture
- Built with appreciation for Michael Jordan's legendary career

---

**Built with ❤️ for sneakerheads everywhere**
