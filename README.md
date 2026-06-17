# AV Fitness Hub Premium Website

A high-performance, responsive single-page marketing website built for **AV Fitness Hub** located in Chakan, Maharashtra. The design utilizes a dark premium industrial theme with electric yellow-green accents.

## Features

- **Responsive Design**: Tailored layout supporting Mobile, Tablet, and Desktop screens.
- **Scroll Reveal Animations**: Smooth entry animations for section elements using the Intersection Observer API.
- **Dynamic Counters**: Animated stats count-up indicators.
- **Integrated Google Maps**: Embedded interactive map displaying the exact gym location.
- **Actionable Call-to-Actions (CTAs)**: One-click calling, WhatsApp messaging, and Instagram profile links.
- **Sticky Blur Navigation**: Sleek, modern header navigation that scales and adds background blur on scroll.
- **Mobile Action Bar**: Fixed bottom bar on mobile screens for easy "Call Now" and "WhatsApp" triggers.
- **WhatsApp Float Button**: Floating widget on desktop to directly chat with the gym management.

## Tech Stack

- **HTML5**: Structured semantic web page markup.
- **CSS3 (Tailwind CSS)**: Loaded via JIT compiler CDN with a customized color palette and custom configuration.
- **Vanilla JavaScript**: Lightweight, performant animation and navigation scripting.
- **Icons**: Google Material Symbols (Outlined).
- **Fonts**: Bebas Neue (Headlines) & Inter (Body text) via Google Fonts.

## Project Directory Structure

```text
AV FITNESS HUB/
├── index.html          # Core single-page website code (markup, styling configuration, script logic)
├── README.md           # Documentation and instructions
└── images/             # Localized image assets downloaded from the Stitch design
    ├── about_gym.jpg
    ├── gallery_1_weights.jpg
    ├── gallery_2_training.jpg
    ├── gallery_3_cardio.jpg
    ├── gallery_4_floor.jpg
    ├── gallery_5_zumba.jpg
    └── screenshot.png   # Full-page screenshot of the screen design
```

## How to Run & Preview Locally

1. Simply double-click `index.html` to open the website directly in any modern web browser.
2. Alternatively, serve the project using a simple local server:
   - Using VS Code: Open the folder and launch the **Live Server** extension.
   - Using Python: Run `python -m http.server 8000` in the directory and go to `http://localhost:8000`.
   - Using Node.js: Run `npx serve` and navigate to the local address provided.

## Deployment

Since this website is completely static, it can be deployed for free on any modern hosting provider:
- **Netlify**: Drag and drop the `AV FITNESS HUB` directory directly into Netlify's web console.
- **Vercel**: Deploy using the Vercel CLI (`vercel`) or connect your GitHub repository.
- **GitHub Pages**: Push this directory to a GitHub repository and enable GitHub Pages under settings.
