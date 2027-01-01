# OptiCore Solutions | Agency Website

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Font Awesome](https://img.shields.io/badge/Font%20Awesome-528DD7?style=flat-square&logo=fontawesome&logoColor=white) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white) ![Live Demo](https://img.shields.io/badge/Live%20Demo-2F855A?style=flat-square&logo=githubpages&logoColor=white)

🌐 [العربية](README.ar.md)

The website for OptiCore, a small studio for web development, security hardening and workflow automation: seven static pages, a bilingual interface and a serverless contact form.

**[Open the live demo](https://mohamedalnatsh.github.io/OptiCore/)**

---

## Overview

OptiCore is a static site with no framework and no build step. It presents three service lines (asset security, web presence, workflow automation), a project showcase and the legal pages a client expects, in English and Arabic. `script.js` holds the translation dictionary, the language toggle and the contact form logic; the form posts to a Cloudflare Worker that relays the message by email, so no key or mailbox sits in the page.

## Features

- **Bilingual interface**, every visible string carries a `data-i18n` key, the toggle switches between English and Arabic, and the choice is remembered in `localStorage` under `opticore-language`.
- **CSS custom properties theme**, colours, radii and spacing come from `:root` variables in `style.css`, so the palette changes in one place.
- **Project showcase** (`OurProjects.html`), the bots, security tools and web interfaces built so far, each with a thumbnail.
- **Serverless contact form**, client-side validation, then a JSON POST to a Cloudflare Worker that sends the message through Resend.
- **Complete page set**, home, projects, contact, support/FAQ, terms, privacy and a custom 404.
- **SEO basics**, `robots.txt`, `sitemap.xml`, descriptive titles and meta descriptions per page.

## Tech Stack

| Area | Stack |
| :--- | :--- |
| Markup | HTML5 |
| Styling | CSS3 with custom properties |
| Logic | Vanilla JavaScript (ES6+) |
| Icons | Font Awesome 6.5.2 |
| Backend | Cloudflare Workers |
| Email | Resend API |
| Hosting | GitHub Pages |

## How it works

The contact form is the only dynamic part of the site, and it has no server of its own:

```text
visitor fills the form
        |
        v
script.js validates the fields and POSTs JSON
        |
        v
Cloudflare Worker: CORS, validation, rate limit
        |
        v
Resend API  ->  the studio inbox
```

Everything else is static files served by GitHub Pages.

## Getting Started

No build step and no dependencies. Clone the repository:

```bash
git clone https://github.com/mohamedalnatsh/OptiCore.git
cd OptiCore
```

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

### Contact form backend

The Worker source is not part of this repository. To make the form deliver mail:

1. Deploy a Cloudflare Worker that accepts the JSON payload and sends it through Resend.
2. Set `RESEND_API_KEY`, the sender and the recipient as Worker environment variables.
3. Point the form endpoint in `script.js` at the Worker URL.

## Notes

The Arabic and English strings both live in `script.js`; adding a language means adding a column to that dictionary, not editing every page.

## Contributing

Bug reports and small fixes are welcome. Open an issue first for anything larger than a typo, then send a pull request from a branch other than `main`, so the live site is never changed by accident.

## Project Structure

```text
OptiCore/
├── index.html            # services, approach, CTA
├── OurProjects.html      # project showcase
├── contact.html          # contact form
├── support.html          # FAQ and support
├── terms.html
├── privacy.html
├── 404.html
├── style.css             # theme variables and page styles
├── script.js             # i18n dictionary, toggle, form handler
├── images/               # service and project artwork (webp)
├── robots.txt
└── sitemap.xml
```

## Author

**Mohamed Abdalnabi (AL-Natsha)**, front-end and software developer.

- GitHub: [@mohamedalnatsh](https://github.com/mohamedalnatsh)
- Portfolio: [mohamedalnatsh.github.io/portfolio](https://mohamedalnatsh.github.io/portfolio/)
- Email: [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com)

## License

No license file is included in this repository. Ask the author before reusing the code.
