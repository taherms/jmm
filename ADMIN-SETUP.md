# Admin setup — updating the website (Decap CMS)

Editors update the site via **Admin login** in the page footer
(or directly at https://taherms.github.io/jmm/#admin). They sign in with GitHub and
edit simple forms for each section (Announcements, About, Forms,
Schedule, Tahfeez, Useful Links). Saving commits the change to this
repository and the site updates automatically in a minute or two.
Gallery events are managed separately — see `gallery/events/README.md`.

## Who can edit

Anyone with **write access** to `taherms/jmm`. Invite editors in
GitHub: repository **Settings → Collaborators → Add people**.
Remove access there to revoke editing.

## One-time setup: GitHub login (OAuth proxy)

GitHub login from a static page needs a tiny server-side helper that
holds the OAuth client secret. This is a free Cloudflare Worker,
deployed once:

1. **Create a GitHub OAuth App**
   GitHub → Settings → Developer settings → OAuth Apps → New OAuth App.
   - Application name: `Jamali Madrasa CMS`
   - Homepage URL: the worker URL from step 2 (fill in after deploying,
     or use a placeholder and edit it later)
   - Authorization callback URL: `<worker URL>/callback`
   Save the **Client ID** and generate a **Client Secret**.

2. **Deploy the OAuth proxy worker** (free Cloudflare account)
   Use the open-source `sveltia-cms-auth` worker (works with Decap):
   https://github.com/sveltia/sveltia-cms-auth
   - Deploy to Cloudflare Workers (the repo README has a one-click
     deploy button and manual steps).
   - Set worker environment variables:
     - `GITHUB_CLIENT_ID` = Client ID from step 1
     - `GITHUB_CLIENT_SECRET` = Client Secret from step 1 (secret)
     - `ALLOWED_DOMAINS` = `taherms.github.io` (add the official
       domain here later, comma-separated)
   - Note the worker URL, e.g.
     `https://jamali-cms-auth.<account>.workers.dev`.
   - Go back to the GitHub OAuth App and set Homepage URL to the
     worker URL and callback to `<worker URL>/callback`.

3. **Point Decap at the proxy**
   In `index.html`, set `OAUTH_PROXY_BASE_URL` to the worker URL and
   commit. The "Login with GitHub" button in the admin now works.

When the site moves to its official domain/server, add that domain to
`ALLOWED_DOMAINS` — nothing else changes. The same admin page and
content file work on any static host.

## Notes

- Content lives in `content/site-content.json`. The page falls back to
  its built-in text if that file is missing, so the site never breaks.
- Every edit is a Git commit: full history and rollback in GitHub.
- Media uploaded through Decap goes to `assets/uploads/`. Event gallery
  photos/videos still go in `gallery/events/<date-event>/` folders.
