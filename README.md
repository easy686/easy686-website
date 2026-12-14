# EASY 686 — Official Website

Official artist and business website for **EASY 686** (Amapiano and Afrobeats, Namibia), the record label **686 Entertainment** and the brand **My Family, My Gang**.

Built with plain HTML, CSS and JavaScript. No frameworks, no trackers, no build step. Fonts are included in the project, so the site makes no calls to Google or other font services. It is made for **Cloudflare Pages**, with one Pages Function for the booking form.

---

## 1. What you must do before the site is fully live

The site is complete and working, but some things can only come from you:

| To do | Where | Why |
|---|---|---|
| Replace the placeholder photos | `assets/images/` | The grey/gold images are placeholders |
| Add your real social links | `js/content.js` | Empty links show as "link coming soon" |
| Add your music and videos | `js/content.js` | Nothing was invented, so the lists start empty |
| Set up booking-form email | Section 6 | Static hosting cannot send email on its own |
| Read the About, label and brand text | the `.html` files | Wording uses only facts you supplied. Add your real story. Never add anything untrue |

Until booking email is set up, the form does **not** pretend to work. It tells the visitor the enquiry was not sent and shows your WhatsApp and email links.

---

## 2. Project structure

```
index.html                  Home
about.html                  About EASY 686
music.html                  Music (reads js/content.js)
videos.html                 Videos (reads js/content.js)
entertainment.html          686 Entertainment (record label)
my-family-my-gang.html      My Family, My Gang (own light visual identity)
bookings.html               Booking and enquiry form
contact.html                EASY 686 Management contact page
404.html                    "Page not found" page
css/style.css               All styling. Colours are at the top of the file
js/content.js               THE FILE YOU EDIT: contact, socials, music, videos, products
js/main.js                  Site behaviour (you normally never edit this)
functions/api/booking.js    Cloudflare Pages Function that receives the booking form
assets/images/              Photos and artwork
assets/icons/               Favicon and app icons
assets/fonts/               Self-hosted fonts (Syne, DM Sans; both SIL Open Font License)
_headers                    Security headers (Cloudflare reads this automatically)
sitemap.xml, robots.txt     Search engine files
manifest.json               Web app manifest
.dev.vars.example           Template for local testing secrets
```

---

## 3. Preview the site on your computer

**Quick look (design only, booking form will not send):**
Double-click `index.html`. Navigation works because links point to the `.html` files.

**Full test including the booking function** (needs [Node.js](https://nodejs.org) installed):

```
cd easy686
npx wrangler pages dev .
```

Open the address it prints (usually `http://localhost:8788`). To test email sending locally, copy `.dev.vars.example` to `.dev.vars` and fill it in.

---

## 4. Updating content (no programming needed)

Use any text editor (Notepad, TextEdit in plain-text mode, VS Code). Keep all quote marks `"` and commas `,` exactly as they are. After editing, redeploy (Section 7).

### Replace the photos
Save your new image **with the same file name** over the placeholder in `assets/images/`:

| File | Used for | Size |
|---|---|---|
| `artist-hero.jpg` | Home page main photo | Portrait 4:5, about 1000 × 1250 px |
| `artist-about.jpg` | About page photo | Portrait 4:5, about 1000 × 1250 px |
| `entertainment.jpg` | 686 Entertainment page | Landscape 14:9, about 1400 × 900 px |
| `og-image.jpg` | Preview picture when the site is shared on WhatsApp, Facebook, X | Exactly 1200 × 630 px |
| `cover-placeholder.jpg`, `product-placeholder.jpg` | Shown when a release or product has no image | Square, 800 × 800 px |

Keep each image under about 300 KB (export as JPG, quality 75 to 85, or use squoosh.app). Smaller images make the site faster.
If your new photo is a `.png` or `.webp`, change the file name in the matching `<img src="...">` line inside the `.html` file and update the `alt` text to describe the real photo.

### Contact details, socials, music, videos, products
Everything is in **`js/content.js`**, with examples written inside the comments.

- **Contact details:** edit the `contact` block. These appear in the footer, contact page and booking page. Also search the `.html` files and `index.html`'s structured data for the old number or email, so search engines see the new ones too (VS Code: Ctrl+Shift+H).
- **Social links:** paste the full profile address (starting `https://`) between the quotes. Leave `""` for accounts you do not have. Delete a line to remove a platform.
- **Add a song, EP or album:** copy the example block in `releases`, paste it inside the square brackets, and fill it in. `type` must be exactly `"single"`, `"ep"` or `"album"`. Put the cover in `assets/images/` and write its path, for example `"assets/images/my-song.jpg"`. Paste only the streaming links you have. Newest first.
  - **Latest releases** on the home page shows the newest three.
  - The Music page groups releases into Albums, EPs and Singles (sections with nothing in them are hidden). A "Latest releases" group appears once you have more than three.
  - Optional Spotify player: set `spotifyEmbed` (Spotify → Share → Embed → copy the `src` address). Only Spotify, Apple Music and SoundCloud player addresses are accepted.
- **Add a video:** copy the example in `videos`. `youtubeId` is the part after `v=` in the YouTube link. `category` is `"Music video"` or `"Performance"`. `featured: true` shows it large at the top. Videos load only when a visitor clicks play, which keeps the page fast and uses YouTube's privacy-enhanced mode.
- **Add products (My Family, My Gang):** copy the example in `products`.

### Changing text
Open the `.html` file in a text editor. Text you can safely change sits between tags like `<p>…</p>`. Spots meant for your own words are marked with `<!-- EDIT: ... -->` comments. The About, label and brand copy is deliberately general. Replace it with your real story.

### Changing colours
At the top of `css/style.css`, the `:root` block holds the palette (`--gold`, `--gold-hi`, `--bg`, and so on). The My Family, My Gang page uses the `.theme-gang` block just below.

---

## 5. Pages and how they meet the brief

Home, About, Music (albums, EPs, singles, streaming buttons, player embeds), Videos (YouTube, featured and performance filter), 686 Entertainment (mission, vision, collaboration and artist-submission enquiries), My Family, My Gang (philosophy, product showcase, enquiries), Bookings (form, WhatsApp), Contact (WhatsApp, email, business enquiry, social links), a social section, a mobile menu, SEO files and structured data.

Nothing was invented: no releases, awards, signed artists, social usernames or products. Anything you have not supplied appears as a clearly empty state.

---

## 6. Booking form and managing enquiries

### How it works
1. A visitor fills in `bookings.html`. The browser checks the fields.
2. The form sends the data to `/api/booking` (`functions/api/booking.js`).
3. That function checks everything again on the server, blocks bots, and **emails the enquiry to easy686management@gmail.com**. The visitor's email is set as the reply-to address, so you simply press Reply.
4. **Nothing is stored in a database.** The email is your record. Keep important enquiries in your inbox or a spreadsheet.

Cloudflare Pages cannot send email by itself, so the function uses **Resend** (resend.com), an email delivery service. It has a free plan; check their site for current limits and pricing.

### Set up email delivery (about 15 minutes)
1. Create an account at **resend.com**.
2. In Resend, add the domain **easy686.com** and add the DNS records it shows you (in Cloudflare: DNS → Records). Wait until it says **Verified**.
3. In Resend, create an **API key** with sending permission and copy it once.
4. In Cloudflare: **Workers & Pages → your project → Settings → Variables and Secrets**, add for **Production**:

| Name | Type | Value |
|---|---|---|
| `RESEND_API_KEY` | Secret | the API key from step 3 |
| `BOOKING_FROM_EMAIL` | Text | `EASY 686 Website <bookings@easy686.com>` (any address on your verified domain) |
| `BOOKING_TO_EMAIL` | Text (optional) | where enquiries go. Defaults to easy686management@gmail.com |

5. Redeploy once so the new variables are picked up (Deployments → the latest one → Retry deployment, or push any change).
6. Open your live site, send a test enquiry, and check your inbox. Check Spam the first time.

Never write the API key into any file in this project. Secrets live only in Cloudflare.

### Spam protection included
- Hidden "honeypot" field that real people never fill.
- Minimum time-on-page check.
- Same-site-only requests (other websites cannot post to it).
- Server-side validation, length limits and cleaning of all fields.
- Optional **Cloudflare Turnstile** (free, no puzzles for most people):
  1. Cloudflare dashboard → **Turnstile** → add a widget for `www.easy686.com`.
  2. Paste the **Site key** into `turnstileSiteKey` in `js/content.js`.
  3. Add the **Secret key** as the secret `TURNSTILE_SECRET_KEY` (same place as above). Set both or neither.
  4. If the box does not appear after deployment, open the browser console and look for blocked-content messages; the security headers in `_headers` already allow Cloudflare's challenge domain.
- For heavy abuse, add a Cloudflare **rate-limiting rule** for the path `/api/booking` (Security → WAF).

---

## 7. Deploy to Cloudflare Pages

> **Important:** Cloudflare's **drag-and-drop upload does not compile the `functions` folder** (Cloudflare documents this). If you drag and drop, the site will look right but the booking form cannot send. Use Option A or B below.

### Option A (recommended): GitHub
1. Create a free GitHub account and a **private** repository (for example `easy686`).
2. Upload all files from this project to the repository (GitHub → Add file → Upload files). `index.html` must be at the **top level** of the repository.
3. In Cloudflare: **Workers & Pages → Create → Pages → Connect to Git** and choose the repository.
4. Build settings: **Framework preset: None. Build command: leave empty. Build output directory: `/`** (or leave empty). Save and Deploy.
5. Your site appears at `https://<project-name>.pages.dev`. Every time you change a file in GitHub, Cloudflare redeploys automatically.

### Option B: Wrangler command line
Needs [Node.js](https://nodejs.org).
```
cd easy686
npx wrangler login
npx wrangler pages deploy . --project-name easy686
```
The `functions` folder is uploaded automatically this way. Repeat the last command after each change. Do not add a `wrangler.toml` file: it would make the dashboard variables read-only.

Cloudflare's dashboard menus and wording change from time to time. If a label differs, check the current Pages documentation at developers.cloudflare.com/pages.

---

## 8. Connect www.easy686.com

1. Cloudflare dashboard → **Workers & Pages → your project → Custom domains → Set up a custom domain**.
2. Enter `www.easy686.com` and continue.
3. **If easy686.com is already on Cloudflare DNS:** Cloudflare creates the DNS record for you. Confirm it.
4. **If the domain is registered elsewhere:** the simplest route is to add the domain to Cloudflare (Add a site) and change the nameservers at your registrar to the two Cloudflare gives you. Then repeat step 1 to 3. Propagation can take from minutes to a day.
5. Make the bare domain forward to www: in Cloudflare, Rules → Redirect Rules, redirect `easy686.com/*` to `https://www.easy686.com/${1}` (301). Add a proxied DNS record for `easy686.com` if Cloudflare asks for one.
6. HTTPS certificates are issued automatically. Wait for the domain status to show **Active**.
7. Visit `https://www.easy686.com` and test: navigation, WhatsApp button, email button, the booking form.

All canonical links, the sitemap and the social-share tags already point to `https://www.easy686.com`.

---

## 9. After launch: search engines

1. Add the site to **Google Search Console** (search.google.com/search-console) and submit `https://www.easy686.com/sitemap.xml`.
2. When your profiles exist, add them to the structured data in `index.html` so Google can link them to you. Inside the `Person` block add, for example:
   `"sameAs": ["https://www.instagram.com/your-profile", "https://www.youtube.com/@your-channel"]`
3. Search ranking depends on many things outside this code, and no site can guarantee a position. Regular releases, YouTube videos with the name "EASY 686", and links from other sites help the most.

---

## 10. Security and privacy summary

- Content-Security-Policy and other security headers in `_headers`.
- External links open with `rel="noopener noreferrer"`. Only `https://` links from `content.js` are ever used.
- Content from `content.js` is inserted as plain text, never as HTML.
- No API keys or secrets in the code. No tracking or analytics scripts. No cookies set by the site. YouTube loads only after a visitor clicks play, from `youtube-nocookie.com`.
- No payments, no fake checkout.

## 11. Troubleshooting

| Problem | Fix |
|---|---|
| Form says "booking service is unavailable" | Email variables are missing or the deployment was not redone after adding them (Section 6). The domain must be verified in Resend |
| Form works on `pages.dev` but not on your domain | Check the domain is Active, and that you are testing the live site, not an old tab |
| A song or video does not show | Check commas between blocks and that `type` / `youtubeId` are valid. An invalid video ID is skipped on purpose |
| Social button shows "link coming soon" | The `url` is empty or does not start with `https://` |
| Changes not visible | Redeploy, then hard-refresh the browser (Ctrl+Shift+R) |
| Page shows old picture | Browsers cache images. Rename the file and update the `src`, or hard-refresh |

## 12. Fonts and licences
Syne and DM Sans are free under the SIL Open Font License (licence files in `assets/fonts/`).
