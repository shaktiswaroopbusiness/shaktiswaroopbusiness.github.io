# Website

This public repo is the website at https://shaktiswaroopbusiness.github.io. It shows all our Android apps.

- `app-ads.txt`: **don't move, rename or delete this file.** AdMob checks it for all our apps. If you edit it, use only the lines AdMob gives you.
- `index.html`: the home page. When an app is live on Google Play, follow the note in this file to add its Play Store link.
- `site.css`: how the pages look.
- `assets/`: images and the Manrope font. The font's licence is in the same folder.
- `404.html`, `robots.txt`, `sitemap.xml`: files that help visitors and search engines.

The privacy pages are in the separate `apps` repo, at `/apps/<app>/privacy.html`. **Don't make an `apps` folder in this repo**, because that address belongs to the `apps` repo. Google Play and the apps link to those pages, so don't change their addresses.

To add an app, put its privacy page in the `apps` repo. Then add the app to `index.html` and `sitemap.xml`.

This repo is public. Don't add source code, passwords or private details.
