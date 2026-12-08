# Sunday Studio photography booking prototype

A free, mobile-friendly, single-file website prototype for Katherine and Shriya.

## Run locally
Open `index.html` in any browser. No installation or server required.

## Deploy for free
1. Create a free GitHub repository and upload `index.html`.
2. Connect the repository to Cloudflare Pages and deploy it as a static site, or enable GitHub Pages.
3. Use the provided free subdomain. A custom domain is optional and may cost money.

## Customize
Edit `CONFIG` near the end of `index.html`:
- `hourlyRate` and `deposit` are **illustrative**, not confirmed prices.
- `bookingEmail` should be replaced with the actual recipient email address before publishing.
- `photographers` contains equipment and base-suburb placeholders; confirm them with both photographers.
- Replace the placeholder brand name, copy and external stock photography. Use only images you have permission to publish.

## Current behavior and limitations
- Five-step interactive booking flow: client details, date/location, shoot type/duration, photographer/travel, summary.
- Client chooses their own approximate distance band; the website does **not** calculate distances automatically.
- Both photographers are shown as options regardless of calendar availability. It does **not** read Google Calendar or prevent double-booking.
- The final action creates an email draft using the visitor's email app; it does **not** submit a booking to a database. If the visitor has no email client configured, the action may not work.
- There is **no** payment processing, real deposit collection, automatic confirmation, or automatic calendar blocking.
- No visitor data is saved by the site itself. Avoid adding third-party trackers without appropriate disclosures.
- Do not represent this prototype as a production booking/payment system.

## Recommended next steps
1. Replace mailto with a free hosted form service or serverless endpoint so booking requests work even without a configured email app.
2. Add a booking database, separate photographer calendars and an atomic reservation check before accepting deposits.
3. Use verified server-side Stripe checkout and webhook confirmation; never put payment secrets in browser JavaScript.
4. Calculate travel using verified routing distance from each photographer's base, and define the >10 km policy.
5. Add privacy policy, cancellation/refund terms, and confirm pricing before launch.
