# 21BY72 Alternative Plan: Redesign Inside the Existing Child Theme

This is the alternative to `MIGRATION-PLAN.md` (new theme + `21by72-core` plugin).
Here the redesign is built **inside `eventchamp-child`**. The parent `eventchamp` stays installed but its design is switched off.

Source reviewed (read-only): `d:\xampp\htdocs\21by72`.

## Idea in one line

Do not move any business logic. Leave `functions.php`, `customApis.php`, `inc/`, `custom/` and `woocommerce/` where they are. Only replace the visual layer (header, footer, page templates, CSS, JS) with the new design.

## Why choose this plan

- **Lowest risk to functionality.** Ticketing, hotel booking, invoices, QR, 11za messaging, FCM and the 61 `/api/v1` mobile-app routes are not touched.
- **Faster to a first result.** No code migration step. Design work starts on day 1.
- **Fewer things to test** at the start (only the design changes).

## What you accept with this plan

- 4,505 lines of backend code stay inside the theme. Switching theme later will break the site.
- Parent `eventchamp` must stay installed and updated. Its scripts and CSS are loaded globally and must be turned off by hand.
- You fight the parent: Bootstrap 4, its main JS, WPBakery and OptionTree CSS can clash with the new Bootstrap 5.3 layout.
- Harder for a new developer to understand (design and business logic mixed).

## Parent files that affect the design

- Parent templates: `header.php`, `footer.php`, `index.php`, `page.php`, `single.php`, `single-event.php`, `single-speaker.php`, `single-venue.php`, `archive.php`, `404.php`, `woocommerce*.php`. Child can override any of these by using the same file name.
- Child already has its own `header.php`, `include/header.php` and a `woocommerce/` folder (cart, checkout, emails, PDF).
- Parent loads (in `include/theme-setup.php`): Bootstrap 4 CSS/JS (handle `bootstrap`), Popper, Font Awesome, Swiper, moment, fullcalendar, flexmenu, counterup, waypoints, scrollbar, datepicker, instantclick and the main script `eventchamp`. Customizer CSS (`eventchamp-custom`, `eventchamp-fonts`) is also added.
- Child enqueues parent `style.css`, its own `style.css`, daterangepicker and `lw-set-post.js` (needed for hotel booking). Keep the last three.

## Steps

### 1. Safety
- Full backup (files + DB), `git init` the working copy, work on a local copy of the site, not live.
- Make a branch or folder snapshot of `eventchamp-child` before editing.

### 2. Cut the parent design on the front end
In child `functions.php` (or a new file `inc/design-reset.php`, loaded from it), on `wp_enqueue_scripts` with a late priority (for example 100):
- `wp_dequeue_style/script` the parent handles (`bootstrap`, `popper`, `fontawesome`, `swiper`, `fullcalendar`, `flexmenu`, `eventchamp`, `eventchamp-custom`, `eventchamp-fonts`, `eventchamp-style` and so on).
- Also dequeue WPBakery front-end CSS where no page uses it.
- Enqueue the new design assets: Bootstrap 5.3, Slick, GSAP, Lenis and `assets/` from `21by72-frontend`.
- **Keep** what business logic needs: jQuery, `ivy-moment`, `ivy-dp`, daterangepicker CSS, `ivy` (`lw-set-post.js`), WooCommerce scripts, Razorpay scripts.
- Do it by testing: remove handles in small groups and check the ticket, hotel and checkout pages after each group.

### 3. Header and footer
- Replace child `header.php` with the new navbar markup (loader, progress bar, nav). Make `wp_nav_menu` render the new `.nav-link` classes (small custom walker or filters).
- Add a child `footer.php` with the new footer, `wp_footer()` and the new script tags (or enqueue them).
- `ti_custom_javascript` in `functions.php` prints the "Book now" popup and booking form in `wp_footer`. Restyle those two files in `custom/` to match.

### 4. Home page
- `front-page.php` in child with the new home sections. Use the `WP:` comments already in the HTML.
- Loops: speakers (plugin CPT `speaker`), sponsors/partners, testimonials, team, blog, media, schedule (CPT `agenda` or `event`). Use ACF fields or small options for headings.

### 5. Inner pages
Create templates in the child theme, one per page: about, exhibitors, speakers, schedule, partners, pitching, gallery, blogs, tickets, stalls, rooms, contact, and season pages (one template, data per season).
- `single-speaker.php`, `single-event.php`, `single-venue.php`, `single.php`, `archive.php`, `404.php`, `page.php` overrides.
- CPT archives and single pages for exhibitor, startup, pitch, livedeal, community.

### 6. Rebuild the three parent functions in new design
`eventchamp_event_tickets()` (ticket cards, `functions.php:97-930`), `eventchamp_post_list_style_1()` (blog card, `1817-1940`) and `eventchamp_reading_time`. They are already overridden in the child, so edit them in place and keep the logic (OptionTree options, prices, stock, add to cart).

### 7. WooCommerce
- Restyle `woocommerce/cart`, `checkout`, `emails`, `pdf` (invoice, packing slip) and my account. Do not change the logic.
- Check Razorpay modal, coupon rules, GST field, hotel cart rules and sold-out text.

### 8. SEO and launch
- Keep permalinks. Add 301 redirects where URLs change. Check Rank Math / Yoast, sitemap, robots.
- Get the client's latest live backup, restore locally, run the checklist, then go live.

## Risks and rules

- **Over-dequeuing:** removing a parent script can silently break ticket quantity, add to cart, datepicker or checkout. Test after each change.
- **Bootstrap clash:** parent Bootstrap 4 and the new Bootstrap 5.3 must never load together on the same page.
- **Parent updates:** update Eventchamp only on a copy first. It can re-add handles or change templates.
- **Secret in code:** `functions.php:3514` has a hardcoded 11za `authToken`. Move it to `wp-config.php` and keep it out of git.
- **Mobile app:** do not change `/api/v1` routes, responses, JWT or URLs.
- **Possible past hack:** the old copy has `spam-link.txt`, `spam1.txt` in root. Scan `mu-plugins` and `uploads` for stray `.php`. Do not copy unknown files.
- **Credentials:** `wp-config.php` has real DB credentials. Keep it local and out of git.
- **Dead code:** leave `bkp_03-02-23_functions.php` and `error_log` files out of the commit.

## Regression checklist

- [ ] Buy a ticket end to end (cart, checkout, Razorpay payment)
- [ ] Invoice PDF and QR link emails
- [ ] Hotel: room search, availability, add to cart, checkout
- [ ] Coupons (apply, remove, single-coupon rule, room coupon rule), GST field
- [ ] Admin: order columns/filters, QR lists, bulk QR sender, CSV export
- [ ] WhatsApp/SMS: OTP, QR send, attendee phone update
- [ ] Mobile app: login (JWT), a few `/api/v1` calls, push notification
- [ ] Speaker, event, agenda, exhibitor, startup, pitch, livedeal, community pages
- [ ] Contact Form 7 forms
- [ ] No console errors on home, a ticket page, checkout and the hotel page
- [ ] Existing URLs, redirects, sitemap

## Comparison with the main plan

| | Child theme plan (this file) | New theme + core plugin (`MIGRATION-PLAN.md`) |
|---|---|---|
| Risk to existing functions | Lowest | Medium (code is moved) |
| Time to first visible result | Fast | Slower (move first) |
| Total effort | Lower now | Higher now, lower later |
| Parent CSS/JS conflicts | Yes, must dequeue by hand | None |
| Page speed | Needs cleanup work | Clean from start |
| Switching theme later | Breaks the site | Safe |
| Long-term maintenance | Harder | Easier |

## Possible middle path

Start with this plan to ship the redesign fast. Later, move the business logic into the `21by72-core` plugin step by step (module list in `MIGRATION-PLAN.md`). The child theme then shrinks to design only. This gets the speed of this plan and the clean result of the other.

## Open questions for the client

- Latest live backup (files + DB).
- Is the mobile app live and who maintains it?
- Are livedeal, share_deal_valuation, company_master and community still used?
- Is the WooCommerce engraving field still needed?
