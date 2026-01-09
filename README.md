# Portfolio Website (HTML + CSS)

A clean, responsive personal portfolio/resume website built using **HTML** and **CSS** (no frameworks).  
Includes sections for **Skills, Projects, Education, Certifications, Achievements, and Contact**, plus an auto-updating footer year using a small JavaScript snippet.

## Preview

Open `index.html` in any browser.

## Features

- Responsive layout (works on mobile, tablet, desktop)
- Modern hero header with navigation links
- Card-based sections for clean readability
- Skills shown as tags
- Projects shown in responsive grid cards
- Footer year updates automatically

## Tech Stack

- HTML5
- CSS3
- Google Fonts (Poppins)

## Project Structure

portfolio/
├── index.html
├── styles.css
└── README.md


## How to Run Locally

1. Download / clone the project.
2. Open `index.html` in your browser.

No build tools or dependencies required.

## Deploy (Optional)

You can deploy using **GitHub Pages**:

1. Push the project to a GitHub repository.
2. Go to **Settings → Pages**
3. Under **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/ (root)**
4. Save — your site will be live on a GitHub Pages URL.

## Customization

Edit these in `index.html`:
- Name, title, summary
- Phone/email
- LinkedIn/GitHub links
- Projects and education details

Edit colors/fonts in `styles.css` under `:root`:
```css
:root {
  --primary: #0077c2;
  --bg: #f5f7fb;
  /* ... */
}
