# chandlerwolf.github.io

Chandler Wolf's website: an American actor and writer, based between London and Scotland. Live at https://chandlerwolf.co.uk/.

## How it's built

Plain HTML, CSS and JavaScript, from the Dimension template by HTML5 UP. There's no build step: GitHub Pages publishes `main` as it is, a few minutes after each push. `CNAME` gives the site its address, chandlerwolf.co.uk; deleting it takes the site off that address.

| Page | File |
| --- | --- |
| Home | `index.html` |
| CV | `cv/index.html`, with a PDF copy in `cv.pdf` |
| Page not found | `404.html` |

The contact form sends messages through form.taxi. Keep `google93c5e2cbbca9d79c.html`: it lets Google Search Console confirm who owns the site. `sitemap.xml` and `robots.txt` are for search engines.

## Previewing it

From this folder, start a local web server:

    python3 -m http.server 8000

then open http://localhost:8000/. In VS Code, the Live Server extension does the same: right-click `index.html` and choose Open with Live Server.
