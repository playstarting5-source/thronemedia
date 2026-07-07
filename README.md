# thronemedia.co

One-page site for Throne Media. There is no build step and no framework: the whole
site is `index.html` plus fonts and images. Edit the file, push, done.

## How to edit copy

1. Open `index.html` in any text editor.
2. Every section is labeled with a banner comment (`HERO`, `PROOF STRIP`, `SERVICES`,
   `HOW I WORK`, `ABOUT`, `CASE STUDY`, `CLOSING CTA`).
3. Change the text between the tags, save, then commit and push (see "How it deploys").

Brand colors live in one place: the `:root` block at the top of the `<style>` section.

## Set the booking link (do this once you have a Calendly URL)

Find-and-replace **`{{BOOKING_URL}}`** in `index.html` and replace **all**
occurrences (it appears 5 times: the 3 buttons plus 2 comments). Replace it with your Calendly link,
e.g. `https://calendly.com/yourname/intro-call`.

Until you replace it, the site is still safe to use: a small script at the bottom of
the page makes every "Book a call" button open an email to info@thronemedia.co
instead, so nothing is ever a dead link.

## Show the case study (when the first client story is ready)

In `index.html`, find the `CASE STUDY` comment. Fill in the real copy (real numbers
only), then delete the word `hidden` from the `<section class="case paper" hidden>`
tag. It's invisible to visitors until you do that.

## How it deploys

The site is served by **GitHub Pages** from the `main` branch of
`playstarting5-source/thronemedia`. Any push to `main` redeploys automatically in
about a minute. Nothing else to run.

Temporary URL until DNS is set up: https://playstarting5-source.github.io/thronemedia/

## Point thronemedia.co at the site (DNS)

At your domain registrar (wherever thronemedia.co is registered), set these records:

| Type  | Host/Name | Value                              |
|-------|-----------|------------------------------------|
| A     | @         | 185.199.108.153                    |
| A     | @         | 185.199.109.153                    |
| A     | @         | 185.199.110.153                    |
| A     | @         | 185.199.111.153                    |
| CNAME | www       | playstarting5-source.github.io     |

Then, in GitHub: repo **Settings → Pages → Custom domain**, enter `thronemedia.co`
and save. Wait for the DNS check to pass (can take up to an hour), then tick
**Enforce HTTPS**.

That's it. The site will answer at https://thronemedia.co and https://www.thronemedia.co.

## Files

- `index.html`: the entire site (copy, styles, everything)
- `fonts/`: self-hosted webfonts (Archivo + Source Serif 4)
- `assets/`: favicon, Apple touch icon, social-share image (`og.jpg`)
- `.nojekyll`: tells GitHub Pages to serve files as-is

## Still owed (site works without them)

- Booking link (see above)
- Confirm the Kalshi deal allows naming them publicly. If not, change the proof
  strip line to "a leading prediction-market brand"
- Optional headshot for the About section
