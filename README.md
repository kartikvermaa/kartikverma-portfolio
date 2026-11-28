# Kartik Verma — Personal Portfolio

A responsive, single-page professional portfolio for `kartikverma.me`. Built with HTML, CSS and vanilla JavaScript. No build step is required; it can be deployed directly to Netlify.

## Before publishing

1. Replace the LinkedIn link in `index.html` with your actual profile URL.
2. Replace `hello@kartikverma.me` with the email address you want visitors to use. Create that inbox or alias before publishing.
3. If you want a real portrait, add your image to `assets/` and replace the `.portrait-frame` monogram markup in `index.html` with an `<img>` element. Keep the image professional and optimized (WebP preferred).
4. Review the experience and technology descriptions to ensure every statement accurately reflects your work.
5. Add a résumé PDF only when you have a final version. The website intentionally does not contain a fake résumé download or invented project portfolio.

## Deploy to Netlify

1. Extract this ZIP.
2. Push the folder contents to a GitHub repository (or drag the folder into Netlify's manual deploy area).
3. For Git-based deployment, choose the repository in Netlify. Build command: leave blank. Publish directory: `.` (the project root).
4. In Netlify, open **Site configuration / Domain management** and add `kartikverma.me` and `www.kartikverma.me` if desired.
5. Apply the DNS records Netlify provides at your domain registrar. Do not guess the records; use the values shown in your Netlify dashboard.
6. After DNS propagates, confirm HTTPS is enabled.

## Customize

- Main content: `index.html`
- Design and responsive layout: `styles.css`
- Mobile navigation and year: `script.js`
- Browser icon: `assets/favicon.svg`

The contact form is not included because no contact email or form backend was provided. The contact section currently links to GitHub and includes editable LinkedIn/email placeholders.
