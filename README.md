# Smyrna Piano Service

Sample website for a fictional piano tuning business in Washington DC, Maryland and Northern Virginia.

Live site: https://xandertr.github.io/smyrna-piano/

## Make it a real business

Open `index.html` and find `const BUSINESS` near the end of the file. Change it once and the whole site follows:

| Setting | What it does |
| --- | --- |
| `phone`, `email`, `hours` | Shown on every page |
| `open`, `close` | Drives "Open until 6pm" on the home page |
| `prices` | Used in the price lists, the estimator and the booking form |
| `formEndpoint` | Where booking requests go. Paste a form address from a service such as Formspree. While it is empty, nothing is sent. |
| `reviews` | Real customer reviews. The section appears once there is one. |
| `owner` | Name, short bio and photo. Adds a "Meet your technician" section to the About page. |

Before launch, also:

1. Delete the `robots` line at the top of `index.html` so search engines can find the site.
2. Change the sample note at the bottom of the page.
3. Read the policies (cancellation fee, 14-day guarantee, privacy) and keep only what you will honor.
4. If you use a custom domain, update the `canonical` and `og:` addresses at the top.

## Files

- `index.html`: the whole site
- `archivo.woff2`: the typeface (Archivo, SIL Open Font License)
- `og.png`: the picture shown when the link is shared
- `favicon.svg`, `apple-touch-icon.png`: icons
- `404.html`: shown for broken links
