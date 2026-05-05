# Quotes Atlas Application

A modern, responsive quotes browser that fetches and displays quotes from the FreeAPI Quotes API.

## Features

✨ **Modern Design**
- Glassmorphism-inspired layout with layered gradients
- Responsive grid layout for comfortable reading on mobile and desktop
- Smooth hover animations and subtle motion
- Editorial typography with Google Fonts

🔍 **Filtering & Navigation**
- Filter quotes by tags
- Search within the current page by author, content, or tag
- Pagination support to browse through all 300+ quotes
- Dynamic tag extraction from the API

⚡ **Performance**
- Lightweight single-file implementation
- Efficient API calls
- Smooth animations and transitions

## Quick Start

1. **Open the Application**
   - Simply open `index.html` in your web browser
   - No installation or build process required!

2. **Browse Quotes**
   - View 12 quotes per page
   - Use "Previous" and "Next" buttons to navigate
   - Search or click any tag button to filter quotes on the current page

3. **Filter by Tags**
   - Click "All Quotes" to see all quotes on current page
   - Click any tag to show only quotes with that tag
   - Available tags are dynamically loaded from the API

## Technologies Used

- **Vanilla JavaScript** - Client-side rendering and interactions
- **Tailwind CSS CDN** - Utility classes used for layout helpers
- **Custom CSS** - Typography, gradients, and motion
- **FreeAPI** - Public API for quote data

## API Endpoint

```
https://api.freeapi.app/api/v1/public/quotes?page={page}&limit={limit}
```

The application fetches 12 quotes per page, with pagination support up to 30 pages (300+ quotes total).

## Project Structure

```
quotes-app/
├── index.html          # Main application file (HTML + JS + CSS)
└── README.md          # This file
```

## Browser Compatibility

Works on all modern browsers:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

## Features Explained

### Quote Cards
Each quote is displayed in a beautifully styled card with:
- Quote text in serif font
- Author attribution
- Tag badges showing quote categories
- Hover effects for interactivity

### Tag Filtering
- All unique tags from the current page are extracted automatically
- Click any tag to filter quotes containing that tag
- "All Quotes" button to reset the tag filter

### Pagination
- Navigate through all 30 pages of quotes
- Current page indicator
- Previous/Next buttons with disabled states

## Customization

You can easily customize the application:

1. **Colors**: Adjust the CSS variables in the `<style>` block
2. **Layout**: Modify the card grid and sidebar sections
3. **Font**: Change Google Fonts imports in the `<head>`
4. **API Limit**: Change `limit=12` to fetch a different number of quotes per page

## License

This project uses the free FreeAPI service for quote data.

## Author

Created as a modern quotes gallery showcase application.

---

**Enjoy browsing inspiring quotes!** 📖✨
