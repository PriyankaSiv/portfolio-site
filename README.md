# Personal Portfolio Website

This is a static portfolio website built based on the HTML/CSS/JS provided by the user. It showcases skills, experience, projects, and contact details.

## Structure

```
Website Building/
├── css/
│   └── styles.css      # main stylesheet extracted from original
├── js/
│   └── scripts.js      # JavaScript handling nav, reveal, form
├── images/             # put your profile photo and other assets here
│   └── pri2.jpg        # replace with your picture
├── index.html          # main HTML page
└── README.md
```

## Customization

1. **Update text**: edit `index.html` to change names, paragraphs, project descriptions, etc.
2. **Profile photo**: replace `images/pri2.jpg` with your own image and adjust the filename accordingly.
3. **Links**: update contact links (email, phone, LinkedIn, Kaggle) as needed.
4. **Add assets**: drop any additional images into `images/` and reference them in the markup.

## Deployment

You can serve this project using any simple static host. Examples:

- **GitHub Pages**: push the repository to GitHub and enable Pages (use `main` branch root).
- **Netlify/Vercel**: connect the repo and deploy automatically.
- **Local testing**: run a quick server with Python:
  ```bash
  cd "c:\Users\yashi\Desktop\Website Building"
  python -m http.server 8000
  ```
  then open `http://localhost:8000`.

## Notes

- The `css/styles.css` file contains all styling, while `js/scripts.js` includes interactive behaviours.
- The contact form is client‑side only; you’ll need to integrate a backend or service if you want submissions to actually send email.

Feel free to expand with additional pages, a blog, or convert to a framework (React/Vue/etc.) if desired.