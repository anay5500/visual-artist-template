# Pahadi Kala - Traditional Uttarakhand Handicrafts

A demo website showcasing traditional handicrafts and visual arts from Uttarakhand, India. This project demonstrates how traditional art can be presented online respectfully while maintaining authenticity and cultural integrity.

## Overview

**Pahadi Kala** (पहाड़ी कला) translates to "Mountain Art" - a fitting name for crafts born in the Himalayan foothills of Uttarakhand. This demo website represents a traditional handicraft brand featuring Aipan paintings, woodwork, textiles, and metalcraft.

## Features

- **Elegant, Storytelling Design**: Clean layouts that let the artwork speak
- **Mobile-First Responsive**: Optimized for all screen sizes
- **Natural Aesthetic**: Earthy colors, subtle textures, traditional accents
- **Inquiry-Based Model**: No e-commerce complexity, focused on meaningful connections
- **Accessible**: Semantic HTML, keyboard navigation, screen reader friendly

## Pages & Sections

1. **Home** - Brand story with hero artwork and Aipan-inspired decorative elements
2. **Our Story** - Tradition, heritage, values, and artisan philosophy
3. **Collection** - Gallery of products with category filtering
4. **How It's Made** - Process timeline and craft documentation
5. **Meet the Artisans** - Profiles of sample craftspeople
6. **Contact** - Inquiry form and contact details

## Technical Stack

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, Grid, Flexbox, animations
- **Vanilla JavaScript** - No dependencies
- **Google Fonts** - Cormorant Garamond (display) + Inter (body)

## Design Tokens

### Colors
| Name | Value | Usage |
|------|-------|-------|
| Cream | `#F7F4EF` | Primary background |
| Ivory | `#FFFEF9` | Secondary background |
| Deep | `#2D2A27` | Primary text |
| Vermillion | `#C94A3D` | Traditional accent |
| Turmeric | `#D4A853` | Secondary accent |

### Typography
- **Display**: Cormorant Garamond (elegant, editorial)
- **Body**: Inter (clean, readable)

## Getting Started

1. Open `index.html` in a browser
2. No build process or dependencies required
3. For local development, use any static server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (npx)
npx serve
```

## Customization

### Adding Real Images

Replace the placeholder divs with actual images:

```html
<!-- Before -->
<div class="placeholder-image pattern-1">
    <span class="placeholder-text">Lakshmi Aipan</span>
</div>

<!-- After -->
<img src="images/lakshmi-aipan.jpg" alt="Lakshmi Aipan painting on handmade paper" loading="lazy">
```

### Brand Information

Update the following in `index.html`:
- Brand name (पहाड़ी कला / Pahadi Kala)
- Contact details (email, phone, address)
- Social media links
- Artisan profiles
- Product descriptions

### Color Scheme

Modify CSS custom properties in `styles.css`:

```css
:root {
    --color-accent: #C94A3D; /* Change accent color */
    --color-deep: #2D2A27;   /* Change primary text */
}
```

## Cultural Notes

### Aipan Art
Aipan is a traditional folk art of Kumaon, Uttarakhand. Created using rice paste and vermillion on a red ochre background, these geometric patterns adorn floors and walls during ceremonies and festivals.

### Respect for Tradition
This demo aims to showcase traditional art with dignity and respect. When creating an actual website for traditional crafts:
- Work directly with artisan communities
- Ensure fair representation and compensation
- Document cultural significance accurately
- Avoid appropriation or misrepresentation

## File Structure

```
VISUAL ARTIST/
├── index.html      # Main HTML file
├── styles.css      # All styles
├── script.js       # Interactive functionality
└── README.md       # This file
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Android)

## Performance

- No external dependencies (except Google Fonts)
- Minimal JavaScript
- CSS animations use `transform` and `opacity` for performance
- Lazy loading ready for future images

## License

This is a demo/sample project for educational and demonstration purposes.

## Credits

- **Design Concept**: Inspired by traditional Kumaoni art forms
- **Typography**: Google Fonts (Cormorant Garamond, Inter)
- **Icons**: Custom SVG illustrations

---

*This is a sample website demonstrating how traditional art can live online respectfully. All artisan names and product descriptions are sample content for demonstration purposes.*
