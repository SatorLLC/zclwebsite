# zeldaclewis.com — Zelda C. Lewis Ministries

A copy of the Wix site (zeldaclewis.wixsite.com/my-site-3) rebuilt as a plain static website. It needs no Wix, no database, and no build step.

```
index.html                 Home (includes the ZCL College section, #college)
about/index.html           About
invite-zlm/index.html      Invite ZLM booking form
thank-you/                 Shown after the mailing-list or invite form is sent
404.html                   "Page not found"
css/site.css               All styling
images/                    All images (WebP, optimized)
netlify.toml               Netlify settings: no build step, security headers
```

The page URLs (`/about`, `/invite-zlm`) are the same as on Wix. The old Bloom Brunch page was removed; `/bloom-brunch/` redirects to the homepage.

---

## 1. How it is hosted

- **Code:** this GitHub repository (SatorLLC/zclwebsite), branch `main`.
- **Hosting:** Netlify project `zclwebsite`, connected to this repo. Every change pushed to `main` goes live within about a minute.
- **Domain:** zeldaclewis.com, registered at GoDaddy. Its DNS (GoDaddy → Domain → DNS) points at Netlify:
  - `A` record, name `@`, value `75.2.60.5`
  - `CNAME` record, name `www`, value `zclwebsite.netlify.app`
- **HTTPS:** free certificate from Netlify (Let's Encrypt), renewed automatically. Nothing to buy.

## 2. If the domain ever needs reconnecting

1. In Netlify, open the project and go to **Domain management → Add a domain**, then enter `zeldaclewis.com`.
2. Make sure the GoDaddy DNS records above are in place, with no other `A` or `CNAME` records for `@` or `www`.
3. Wait for **HTTPS** in Netlify's Domain management to show the certificate as active.

## 3. Turn on form email notifications

After the first deploy, Netlify finds the two forms by itself: `mailing-list` and `invite-zlm`.

- See submissions under **Site → Forms**.
- To get an email for each new one, go to **Site configuration → Notifications → Emails and webhooks → Form submission notifications → Add notification → Email**.
- The free plan includes 100 submissions a month.

## 4. Updating the ZCL College section

The college section is in `index.html`, inside `<section class="home-college" id="college">`. Its dates, times and Register link are plain text there. Its styles are at the end of `css/site.css`.

## 5. Editing text

Every page is plain HTML. Open the page's `index.html` in any text editor, change the words and save it to the `main` branch on GitHub (you can edit files right on github.com with the pencil icon). Netlify updates the live site within a minute. Colors and fonts are at the top of `css/site.css`.

## Notes on the copy

- Fonts: Playfair Display, Open Sans, Lato, Oswald and Nunito Sans (Google Fonts) stand in for Wix's built-in fonts. The script "Open" in "Prison Doors Open" was a demo font (Leborn) that isn't licensed for websites, so it uses Playfair Display Italic.
- The "Upcoming Events" button on the About page did nothing on Wix. It now opens the Bloom Brunch page.
- The site works on phones: below 1000px wide the layout becomes one column and the menu becomes a ☰ button.
