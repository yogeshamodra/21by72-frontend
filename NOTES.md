# 21BY72 redesign - working notes

Local notes so a new chat / new person can pick up. No secrets are written here. Do not commit this file.

## Goal
Redesign https://www.21by72.com (WordPress, EventChamp theme) for Season 6 (10-11 April 2027, Avadh Utopia, Surat).
The new design is built first as a static Bootstrap prototype (this folder), then converted into the WordPress child theme.

## Static prototype (this folder: D:\xampp\htdocs\21by72-frontend)
- `index.html` - main page, LIGHT theme (light hero + light sections, dark footer). `schedule.html` - full agenda.
- CSS: `assets/css/style.css` (all styles, table of contents at the top), `assets/css/theme-light.css` (loaded by index, about, exhibitors and schedule pages; scoped under `.theme-light`).
- JS: `assets/js/` - marquee, countdown, hero-hex (canvas), sliders (Slick), animations (GSAP, ScrollTrigger, Lenis).
- Libraries via CDN: Bootstrap 5.3.3, jQuery 3.7.1, Slick 1.8.1, GSAP 3.12.5, Lenis.
- Section order on index.html: hero, ticker, impact bar, about (YouTube autoplay), our story (masonry), schedule (compact), sponsors (6 cards), supported by (5 logos), booking, speakers, testimonials, leaders, partners, core team, blog, footer.
- Every section has a banner comment with the intended WP template part (`template-parts/section-*.php`) and the loop / ACF hint.
- Content is real data scraped from 21by72.com. The agenda is still Season 5 (13-14 June 2026) - replace when Season 6 is confirmed.
- GitHub: https://github.com/yogeshamodra/21by72-frontend (static prototype only).

## WordPress (local copy: D:\xampp\htdocs\21by72)
- Local site is a COPY of live. `DB_HOST` is localhost, database `u901649484_21by72` in local XAMPP MySQL, table prefix `NKRG46_`. It is not connected to the live database.
- Theme: `eventchamp` (parent) + `eventchamp-child` (in `wp-content/themes`). Plan: build the redesign inside the child theme, not a brand new theme.
- The child theme is heavy (functions.php ~4,500 lines): hotel/room booking AJAX, cart/checkout rules, coupons, QR-code admin pages, CSV export, Razorpay, JWT + custom REST APIs, WooCommerce template overrides (cart, checkout, emails, PDF invoices). Do NOT touch the booking / payment / QR logic - only restyle with CSS.
- The `qrcode/` folder sits in the site root (outside wp-content). Not needed for design work.
- Post types come from the plugin `theme-event-champ-elements`: `event`, `venue`, `speaker` (+ taxonomies eventcat, organizer, event_tags, venuecat, venue_tags, speaker-category, speaker-tags, location). The schedule lives inside the event post (`event-grouped-schedule`).
- The child theme registers: `exhibitor`, `Community`, `pitch`, `upcoming-events`, `startup`, `livedeal`, `share_deal_valuation`, `company_master`.
- The live homepage is a WPBakery page (plugin `js_composer`), there is no `front-page.php` yet.
- Exact speaker / event post meta keys are NOT confirmed yet - check one speaker and one event in the database before writing templates.
- Required plugins: Contact Form 7, Easy Google Fonts, Envato Market, Eventchamp Elements, OptionTree, WP Events Importer, WPBakery, WooCommerce. Other plugins on the site: ACF Pro, wp-hotel-booking, woo-razorpay, mailchimp.
- `wp-content/themes/eventchamp-child/firebase.json` holds a Google service-account PRIVATE KEY. Never commit it, never send it, never paste its content. (Part of it was printed once in a chat; rotating the key in Google Cloud is the safe option.)
- `21by72/stag` is a staging copy with its own database (`u901649484_IipDW`, not in local MySQL).
- `21by72-new` is a blank test WordPress (EventChamp installed, OptionTree and Easy Google Fonts failed to install, probably PHP 8.4 or download problem). The local PHP is 8.4.

## Backups
- Zips of eventchamp and eventchamp-child exist (theme files only; no database, plugins or uploads). Keep them on this computer; they contain secrets.
- Database dump started: `D:\backup\21by72.sql` (large, mostly WooCommerce Action Scheduler logs). Check that the end of the file says `Dump completed`.
- Take a FRESH backup of live (database + theme files) right before launch.
- The D: drive was ~92% full (about 11 GB free) when checked. Avoid copying the whole site; link `uploads` instead of copying.

## Decisions so far
- The child theme is NOT in git (user's choice; zip is the backup).
- Build the new homepage as `front-page.php` + `header.php` + `footer.php` in the child theme, sections as `template-parts/section-*.php`, data from the post types above.
- Work locally first, then staging, then live.

## Next steps
1. Confirm the DB dump finished.
2. Fix siteurl/home in the local DB to `http://localhost/21by72` if it redirects to live.
3. Find the exact speaker / event meta keys.
4. Build front-page.php, header.php, footer.php in the child theme; enqueue the prototype CSS/JS.
5. Convert sections one by one; restyle shop / cart / checkout with CSS only.
6. Test mobile and the booking flow, then staging, then live.
