# zlmin.com — Zelda C. Lewis Ministries

A copy of the Wix site (zeldaclewis.wixsite.com/my-site-3) rebuilt as a plain static website. It needs no Wix, no database, and no build step.

```
index.html                 Home
about/index.html           About
bloom-brunch/index.html    Bloom Brunch + registration form
invite-zlm/index.html      Invite ZLM booking form
thank-you/                 Shown after the mailing-list or invite form is sent
registration-received/     Shown after a brunch registration
404.html                   "Page not found"
css/site.css               All styling
images/                    All images (WebP, optimized)
```

The page URLs (`/about`, `/bloom-brunch`, `/invite-zlm`) are the same as on Wix.

---

## 1. Put it online (Netlify, free)

The forms are set up for **Netlify Forms**, so Netlify is the easiest host.

1. Create a free account at https://app.netlify.com.
2. Open **Add new site → Deploy manually**.
3. Drag the `zlmin-site` folder (or unzip `zlmin-site.zip` and drag the folder) onto the page.
4. Netlify gives you a temporary address like `something.netlify.app`. Open it and check the site.

To update the site later, open the site in Netlify, go to **Deploys**, and drag the folder in again.

## 2. Connect zlmin.com

1. In Netlify, open the site and go to **Domain management → Add a domain**, then enter `zlmin.com`.
2. Netlify shows you the DNS records to add. Log in to the company where you bought zlmin.com (GoDaddy, Namecheap, Google/Squarespace Domains, etc.) and either:
   - **Easiest:** change the domain's nameservers to the 4 Netlify nameservers it lists, **or**
   - keep your current DNS and add:
     - `A` record, host `@`, value `75.2.60.5`
     - `CNAME` record, host `www`, value `<your-site>.netlify.app`
3. Delete any old `A`/`CNAME` records for `@` and `www` that point to Wix.
4. DNS changes can take anywhere from a few minutes to 24 hours. Netlify then turns on free HTTPS by itself.

If zlmin.com is currently connected to the Wix site, disconnect it in Wix (**Settings → Domains**) first.

## 3. Turn on form email notifications

After the first deploy, Netlify finds the three forms by itself: `mailing-list`, `bloom-brunch-registration` and `invite-zlm`.

- See submissions under **Site → Forms**.
- To get an email for each new one, go to **Site configuration → Notifications → Emails and webhooks → Form submission notifications → Add notification → Email**.
- The free plan includes 100 submissions a month.

## 4. Collect the $20 brunch payment (optional)

On Wix the payment was built into the form. A static site needs a payment link instead:

1. Make a $20 payment link in **Stripe** (Payment Links), **PayPal**, **Square** or **Cash App**.
2. Open `registration-received/index.html` and replace the "BACK TO HOME" button with:
   ```html
   <a class="btn pay" href="YOUR-PAYMENT-LINK">PAY $20 TO RESERVE MY SEAT</a>
   ```
People who register then go straight to the payment button.

## 5. Editing text

Every page is plain HTML. Open the page's `index.html` in any text editor, change the words, save, and deploy again. Colors and fonts are at the top of `css/site.css`.

## Notes on the copy

- Fonts: Playfair Display, Open Sans, Lato, Oswald and Nunito Sans (Google Fonts) stand in for Wix's built-in fonts. The script "Open" in "Prison Doors Open" was a demo font (Leborn) that isn't licensed for websites, so it uses Playfair Display Italic.
- The "Upcoming Events" button on the About page did nothing on Wix. It now opens the Bloom Brunch page.
- The site works on phones: below 1000px wide the layout becomes one column and the menu becomes a ☰ button.
