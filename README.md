# Lownika V — MBA Portfolio Website

A responsive, single-page MBA portfolio built with plain HTML, CSS and JavaScript. It uses a modern midnight / lavender / teal visual identity, a dark-light theme switcher, CSS 3D-inspired hero artwork, glass-style panels, scroll reveals, and responsive navigation.

## Files

- `index.html` — all editable portfolio content and section structure.
- `styles.css` — design system, layouts, 3D styling, responsive breakpoints and transitions.
- `script.js` — theme switch, mobile navigation, scroll progress, active navigation and reveal effects.

## Preview locally

1. Extract the ZIP file.
2. Open `index.html` in a modern browser.
3. For a local development server, open a terminal in this folder and run:

   ```bash
   python -m http.server 8000
   ```

4. Visit `http://localhost:8000`.

No build tools or package installation are needed.

## Personalise before publishing

### 1. Update LinkedIn, Gmail and Instagram

The supplied LinkedIn, Gmail and Instagram links are already connected in the `CONNECT` section of `index.html`. Edit the corresponding anchor `href` and visible label if these details change.

### 2. Replace the video CV

The supplied CV video is stored at `assets/video-cv.mp4` and is played using the browser video controls. To replace it, copy the new MP4 into the `assets` folder and either keep the filename `video-cv.mp4` or update the `<source src>` in `index.html`. The video element is responsive and uses the existing portfolio styling.

If you prefer to host a video on YouTube or Vimeo instead, you can replace the `<video>` element with an iframe embed. Example YouTube embed pattern:

```html
<div class="video-placeholder">
  <iframe
    src="https://www.youtube-nocookie.com/embed/VIDEO_ID"
    title="Lownika V video CV"
    loading="lazy"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    referrerpolicy="strict-origin-when-cross-origin"
    allowfullscreen>
  </iframe>
</div>
```

For best display, add this CSS to `styles.css`:

```css
.video-placeholder iframe {
  display: block;
  width: 100%;
  aspect-ratio: 16 / 9;
  border: 0;
  border-radius: 9px;
}
```

### 3. Add real photos to the gallery

Replace each `.gallery-art` placeholder block in `index.html` with an image, for example:

```html
<div class="gallery-art">
  <img src="assets/images/campus-life.jpg" alt="Lownika at a campus event">
</div>
```

Then add this CSS:

```css
.gallery-art img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  position: absolute;
  inset: 0;
}
```

Put your own images in `assets/images/`. Use photos you have permission to publish.

### 4. Update academic progress and portfolio content

Edit the semester cards, assignment rows, blog cards and course reflections directly in `index.html`. Semester 2–4 learning reflections are deliberately identified as pending in this version, matching the source portfolio. Update those only when the corresponding work is complete.

### 5. Change the design

At the top of `styles.css`, edit the CSS variables under `:root` and `html[data-theme="light"]` to change the brand colours. The current palette is midnight navy, soft lavender and teal.

## Publish online

This is a static website. It can be hosted using GitHub Pages, Netlify, Vercel, or another static web host. Upload the full folder while preserving the file structure. The main entry file is `index.html`.

## Notes

- Google Fonts are loaded from Google Fonts when a visitor has internet access. Fallback fonts are included.
- The theme choice is saved in the visitor's browser using local storage.
- The social links are placeholders by design. Add the correct profile URLs before publishing.
- The website is an original redesign based on the information shown on the supplied Google Sites page. It does not copy the original site's images; gallery art is CSS-based placeholder artwork.


## Recent portfolio additions

- `assets/images/` contains the profile portrait and five MBA classroom/event photographs used in the Gallery and About sections.
- `assets/documents/business-communication-assignment-4.docx` is linked as Assignment 4 in the Business Communication coursework section.
- The existing `assets/video-cv.mp4` is retained and embedded with native browser playback controls. Keep the website folder structure intact when publishing.
