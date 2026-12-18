# avm-site-23

## `web/` – the live site (single page)

African Vision Malawi's supporter page, explaining that AVM's work is now part of gold-youth.
It is plain HTML with no build step. Netlify deploys the `web/` folder (see `web/netlify.toml`).

- The video loads from YouTube (`h_ZhEdTI4IQ`) only when someone presses play.
- The sign-up form uses Netlify Forms (form name `signup`). Submissions are emailed to
  fundraising@goldyouth.org through a form notification set up in the Netlify dashboard.
- `web/_redirects` sends links to old pages of the previous site to the homepage.

Preview locally with any static server, for example:

    npx serve web

## `eleventy-site-backup/` – the previous full site

The original Eleventy site, kept so it can still be run locally. It is not deployed.
The last commit of it in its original `web/` location is tagged `eleventy-site-backup`.

    cd eleventy-site-backup
    yarn install   # first time only
    yarn dev       # http://localhost:8080 with live reload
    # or: yarn build && yarn start

## `new design/`

The design file the single page was built from.
