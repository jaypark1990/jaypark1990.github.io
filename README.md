# jaypark1990.github.io

Host-root files for the GitHub Pages sites under this account:

- `robots.txt`: host-wide crawler rules and the Little Us sitemap.
- `.well-known/apple-app-site-association`: Universal Links for the Little Us iPhone app (invitations under `/i/`).
- `i/`: the fallback page for an invitation link opened without the app. It is `noindex`; invitation tokens live in the URL fragment and never reach this server.
- `index.html`: points to the Little Us site at `/support-library-site/little-us/`.

Project sites (for example `/support-library-site/`) are served from their own repositories.
