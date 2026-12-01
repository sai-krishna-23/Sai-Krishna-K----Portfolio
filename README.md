# Sai Krishna K | DevOps Engineer Portfolio

A fast, single-page personal portfolio for **Sai Krishna K**, a DevOps Engineer based in Chennai, India. It showcases cloud and DevOps projects, work experience, technical skills, and trading content (XAUUSD charts and YouTube).

## Features

- Responsive layout for desktop, tablet and mobile
- Light and dark mode that follows the visitor's system setting
- Sticky profile card with quick links to Email, LinkedIn, GitHub, YouTube and Instagram
- Sections: Home, Projects, Experience, Skills, About, Trading and Contact
- Trading section with links to TradingView charts and a YouTube channel
- "Copy email" button, since `mailto:` links are blocked in some sandboxed hosts
- No framework, no build step, no dependencies

## Tech stack

| Area | Details |
| --- | --- |
| Markup and styling | Plain HTML5 and CSS3 (CSS variables, grid, flexbox) |
| Scripting | A few lines of vanilla JavaScript (copy email) |
| Font | Poppins via Google Fonts |
| Images | Embedded as base64, so the page is one self-contained file |

## Project structure

```
.
├── index.html   # The whole site: markup, styles, script and images
└── README.md
```

## Run locally

```bash
git clone https://github.com/sai-krishna-23/<repo-name>.git
cd <repo-name>
python3 -m http.server 8000
# open http://localhost:8000
```

You can also just double-click `index.html`.

## Deploy

The site is one static file, so any static host works.
**GitHub Pages:** Settings, then Pages, set the source to the `main` branch and `/ (root)`, then save.
Netlify, Vercel and Cloudflare Pages also work with no build command.

## Customize

- **Text and links:** edit the sections in `index.html` (`projects`, `experience`, `tools`, `about`, `trading`, `contact`).
- **Colors:** change the CSS variables at the top of the `<style>` block (`--org`, `--lime`, `--bg`).
- **Photos:** replace the base64 `src` of the `<img>` tags with your own images.

## Credits

Visual style inspired by the Sawad portfolio template by Templyo. This project is an independent rebuild in plain HTML and CSS with original content.

## Contact

- Email: saikrishnakesavan23@gmail.com
- LinkedIn: [sai-krishna-k7bb669231](https://www.linkedin.com/in/sai-krishna-k7bb669231)
- GitHub: [sai-krishna-23](https://github.com/sai-krishna-23)
- YouTube: [@avg-guy-23](https://www.youtube.com/@avg-guy-23)
- Instagram: [@krish_deekshii](https://www.instagram.com/krish_deekshii/)

## License

All personal content (text, photos, links) belongs to Sai Krishna K. Please do not reuse it without permission. The HTML and CSS structure may be used as a reference for your own portfolio.
