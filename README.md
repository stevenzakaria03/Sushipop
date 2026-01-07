# Sushipop 🍣

A modern, high-conversion landing page for Sushipop - premium soy sauce chopstick holders with custom branding.

## 🎨 Design Inspiration

This landing page is inspired by the [Manatee Energy Dribbble design](https://dribbble.com/shots/26339570-Website-Design-Landing-page-for-Manatee-Energy), featuring:
- Clean typography with playful handwritten fonts
- Bold sections with large whitespace
- Overlapping/floating elements
- High-quality product focus
- Rounded corners (large border-radius)

## 🇸🇪 Language

The entire website is written in **Swedish (Svenska)**.

## 🎯 Features

- **Sticky Header** - Navigation with logo, menu links, and high-visibility CTA
- **Hero Section** - Bold "Poppa den!" slogan with product mockup and USP badges
- **Product Features** - Grid showcasing the paper tube, soy sticks, and custom branding
- **Trust Section** - Stockholm warehouse with 24h delivery highlight
- **Social Proof** - Wall of Love with 12+ 5-star reviews
- **Contact Form** - Clean, minimal "Beställ eller Fråga" form
- **Footer** - Copyright, social links, and Stockholm address

## 🛠️ Tech Stack

- **HTML5** - Semantic markup
- **Tailwind CSS** - Utility-first CSS framework (via CDN)
- **Custom CSS** - Additional animations and font styling
- **Vanilla JavaScript** - Mobile menu toggle and smooth scrolling

## 🎨 Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Primary | `#c9574b` | Terracotta/Red - Main brand color |
| Background | `#f7f4ed` | Cream - Page background |
| Accent | `#f97964` | Salmon/Coral - Highlights & CTAs |
| Text | `#000000` | Primary text color |
| Contrast | `#ffffff` | White - Cards & contrast elements |

## 🔤 Typography

- **Primary Font**: Bryndan Write (handwritten style)
- **Fallback Fonts**: Patrick Hand, Comic Sans MS, Chalkboard SE, Marker Felt
- **System Fonts**: Used for body text

## 📱 Responsive Design

The landing page is fully responsive with:
- Mobile-first approach
- Hamburger menu for mobile navigation
- Flexible grid layouts
- Responsive typography
- Touch-friendly interactive elements

## 🚀 Getting Started

1. Clone the repository
2. Open `index.html` in your browser
3. No build process required - works directly with Tailwind CDN

```bash
# If you want to serve locally
python -m http.server 8000
# Then open http://localhost:8000
```

## 📁 Project Structure

```
/
├── index.html      # Main HTML file with all sections
├── styles.css      # Custom CSS with animations and fonts
└── README.md       # Project documentation
```

## ✨ Animations

The page includes several CSS animations:
- **Float** - Gentle floating effect on hero text
- **Bounce Slow** - Subtle bounce on badges
- **Fade In Up** - Entrance animation for elements
- **Scale In** - Zoom entrance effect
- **Hover Effects** - Interactive card and button effects

## 🔧 Customization

### Changing Colors
Update the Tailwind config in `index.html`:
```javascript
tailwind.config = {
    theme: {
        extend: {
            colors: {
                'primary': '#your-color',
                'cream': '#your-color',
                'accent': '#your-color',
            }
        }
    }
}
```

### Updating Content
All text content is in Swedish and can be easily modified in `index.html`.

### Adding Real Product Images
Replace the CSS mockup in the Hero section with actual product images:
```html
<img src="your-product-image.jpg" alt="Sushipop produkt" class="w-full h-auto rounded-4xl">
```

## 📧 Contact Section

The contact form includes fields for:
- Namn (Name) *
- Företag (Company)
- E-post (Email) *
- Meddelande (Message)

*Note: Form submission requires backend implementation.*

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome for Android)

## 📄 License

© 2026 Sushipop. All rights reserved.

---

Made with ❤️ in Stockholm 🇸🇪
