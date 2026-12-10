# My First Website (HTML Portfolio)

The first website I built and hosted: a small multi-page HTML/CSS site that links my early projects, plus About and Contact pages.

**Live demo:** https://rishi-html-portfolio.vercel.app

![Screenshot](docs/screenshot.png)

## Features

- Five pages connected with relative links: Home, About, Contact, Birthday Invite and Watch List
- Shared navigation bar and footer on every page
- Project cards with screenshots on the home page (responsive CSS Grid)
- One shared stylesheet with CSS custom properties, so the whole site looks consistent
- Responsive on mobile (viewport meta tag, fluid images, wrapping navigation)
- Favicon, page titles and meta descriptions on every page

## Tech stack

HTML5 · CSS3 (Grid, Flexbox, custom properties)

## Run locally

```bash
git clone https://github.com/rishijoshi123/html-portfolio.git
cd html-portfolio
npx serve .            # or open index.html in a browser
```

## Project structure

```
html-portfolio/
├── index.html                 # home page with project cards
├── public/
│   ├── about.html
│   ├── contact.html
│   ├── birthday-invite.html
│   └── movie-ranking.html     # my anime / drama list
├── assets/
│   ├── css/style.css
│   ├── images/
│   └── favicon.svg
└── vercel.json                # serve the repo root (not /public) on Vercel
```

## What I built / changed

- Wrote all the pages and the content: about me, contact, birthday invite and my anime/drama list
- Turned the plain HTML pages into one consistent, responsive site with a shared stylesheet and navigation
- Fixed broken HTML (an `<h1>` inside an `<ol>`, unclosed tags, Markdown `**bold**` that didn't render) and added `alt` text
- Added a favicon and SEO meta tags, and deployed the site on Vercel

## Acknowledgements

Based on the HTML Portfolio project from Dr. Angela Yu's [Complete Full-Stack Web Development Bootcamp](https://www.udemy.com/course/the-complete-web-development-bootcamp/) (The App Brewery).

## License

[MIT](LICENSE)
