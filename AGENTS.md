# Architecture rules

- Keep sitewide search and social metadata in the static `index.html` head so non-JavaScript crawlers can read it without changing application routes.
- Netlify publishes Vite's `dist` directory using the existing build command; deployment metadata changes must not introduce routing rewrites.
- Keep the favicon and sharing thumbnail as transformed PNG files in `public` to preserve the explicitly required root asset paths on static deployments; social image tags use absolute production URLs.