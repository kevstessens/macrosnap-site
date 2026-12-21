# Macrosnap site

Public GitHub Pages site for the Macrosnap iPhone food log. GitHub Pages deploys from `main` at the repository root.

The pages share one theme (`styles.css`) that follows the app: dark ink background, Urbanist and Doto type, the teal / violet / coral mark, and current store screenshots.

## Live URLs

- Home: https://kevstessens.github.io/macrosnap-site/
- Privacy Policy: https://kevstessens.github.io/macrosnap-site/privacy.html
- Support: https://kevstessens.github.io/macrosnap-site/support.html

Support contact: [kevstessens@gmail.com](mailto:kevstessens@gmail.com)

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Homepage: what Macrosnap is, with links to privacy and support |
| `privacy.html` | Privacy Policy |
| `support.html` | Support |
| `styles.css` | Shared theme, header, and footer styles |
| `assets/` | App icon, favicon, fonts, and store screenshots |

`.nojekyll` keeps GitHub Pages from running Jekyll on this static site.

## Local preview

```bash
python3 -m http.server 8080
```

Then open http://127.0.0.1:8080/
