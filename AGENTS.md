# Architecture rules

- Keep sitewide search and social metadata in the static `index.html` head so non-JavaScript crawlers can read it without changing application routes.
- Netlify publishes Vite's `dist` directory using the existing build command; deployment metadata changes must not introduce routing rewrites.