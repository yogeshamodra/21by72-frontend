# 21BY72 WordPress Migration Plan

Goal: redesign the whole 21by72.com site using the new layout in `21by72-frontend`, without breaking the existing ticketing, hotel booking, invoicing, messaging and mobile-app functionality.

Source reviewed (read-only): `d:\xampp\htdocs\21by72` (old WordPress copy, snapshot from May 2026).

## Decision

- Build a **new standalone theme** `21by72-theme` (design and templates only). Do not use a child theme of Eventchamp.
- Move all custom business logic out of `eventchamp-child/functions.php` into a **plugin** `21by72-core`, so functionality no longer depends on whichever theme is active.
- Keep these plugins active: `theme-event-champ-elements` (speaker/event/venue/agenda CPTs), `option-tree` (ticket options), WooCommerce, `woo-razorpay`, `wp-hotel-booking` (+ WooCommerce bridge), `jwt-authentication-for-wp-rest-api`, `contact-form-7`, ACF Pro, Rank Math / Yoast, PDF invoices plugin.

## What lives where today

`eventchamp-child/functions.php` is 4,505 lines. It is the site's backend, not just theme code.

| Lines | What it does | Destination |
|---|---|---|
| 1-95 | Child CSS enqueue, engraving field | New theme enqueue. Drop engraving if unused |
| 97-930 | `eventchamp_event_tickets()` ticket cards UI (overrides parent, uses OptionTree options) | **Theme**: rebuild as a template part |
| 933-1000, `inc/views/*` | Admin menus: QR list, visitors QR, meal QR, bulk QR sender | **Plugin** `admin` |
| 1002-1060, `custom/*` | Shop redirect, "Book now" popup, booking check form | Markup in **theme**, logic in **plugin** |
| 1096-1140 | `export_csv` | Plugin `admin` |
| 1144-1760 | Hotel booking: `ivy_check_room`, `lw_j_search_rooms`, AJAX add to cart, cart validation, price html | **Plugin** `hotel` |
| 1764-1815 | GTM / gtag in `wp_head` | Theme, or the existing GTM plugin (check for duplicates) |
| 1817-1940 | `eventchamp_post_list_style_1()` blog card | **Theme**: new blog card |
| 1940-1970 | Login logo, admin bar, admin footer | Plugin `admin` |
| 1973-2060 | Coupon rules, "sold out" text, mime types | Plugin `commerce` |
| 2058-2815 | Order custom fields, `insert_custom_order_data`, invoice + QR mail, order columns, payment-complete action | **Plugin** `orders` |
| 2817-3160 | CPTs: exhibitor, Community, pitch, upcoming-events, startup, livedeal, share_deal_valuation, company_master; taxonomies exhibitor_category, live_deal_label, community_category, community_tag | **Plugin** `cpt` |
| 3162-3195 | GST checkout field | Plugin `commerce` |
| 3198-3330 | Startup founder meta box | Plugin `cpt` |
| 3330 + `customApis.php` (264 KB) | 61 REST routes under `/api/v1`, JWT middleware (mobile app backend) | **Plugin** `api` (move as is) |
| 3343-3610 | 11za WhatsApp/SMS: OTP, QR send, attendee phone, phone validation | **Plugin** `messaging` |
| 3663-3810 | Admin order filters, hotel item meta, web-stories title | Plugin `orders` / `hotel` |
| 3874-4356 | FCM app notifications | Plugin `notifications` |
| 4356-4505 | Razorpay cancel check, room coupon validation | Plugin `commerce` / `hotel` |
| `woocommerce/*` | Cart, checkout, emails, PDF invoice/packing-slip overrides | New theme `woocommerce/` folder. Keep emails/PDF logic, restyle only |
| `include/header.php` | Eventchamp header styles (depend on parent walker) | Drop. New header in the new theme |

## Parent theme dependency (small)

- Only 3 parent functions are overridden: `eventchamp_event_tickets`, `eventchamp_post_list_style_1`, `eventchamp_reading_time`. Rebuild these in the new theme.
- `ot_get_option(...)` (ticket price, currency, quantity, style) comes from the OptionTree **plugin**, not the parent.
- `speaker`, `event`, `agenda` CPTs come from the `theme-event-champ-elements` **plugin**.
- Conclusion: removing the parent does not break functionality as long as the plugin code is moved and the plugins above stay active.

## Target structure

```
wp-content/plugins/21by72-core/
  21by72-core.php            loader, loads modules
  modules/cpt.php            CPTs, taxonomies, startup meta box
  modules/commerce.php       coupons, GST, sold-out text, Razorpay cancel check
  modules/hotel.php          room check, add to cart, cart rules, room coupon rule
  modules/orders.php         order fields, invoice/QR mail, columns, filters
  modules/messaging.php      11za OTP/WhatsApp/SMS, phone validation
  modules/notifications.php  FCM
  modules/api.php            customApis.php + JWT middleware
  modules/admin.php          QR pages, CSV export, admin branding
  views/                     from inc/views/*

wp-content/themes/21by72-theme/
  style.css, functions.php, header.php, footer.php, front-page.php
  page-*.php, single-*.php, archive-*.php
  template-parts/            hero, impact, about, schedule, sponsors, speakers, ...
  woocommerce/               cart, checkout, emails, pdf
  assets/                    css, js, img (from 21by72-frontend)
```

## Steps

1. **Safety first**: full backup (files + DB `u901649484_21by72`), `git init` the working copy, work on a copy of the site (e.g. `21by72-new`), never on live.
2. **Plugin skeleton**: create `21by72-core` with an empty loader. Activate it.
3. **Move modules one at a time**, in this order: `cpt` > `admin` > `commerce` > `orders` > `hotel` > `messaging` > `notifications` > `api`. After each module: remove it from the child `functions.php`, reload, run the related test checks below.
4. **Build the new theme**: skeleton, header/footer, front page, then each static page as a template, wired to CPT/ACF data using the `WP:` comments already in the HTML.
5. **WooCommerce styling**: cart, checkout, my account, emails, PDF invoice. Highest effort. Do not change logic.
6. **Switch theme** to `21by72-theme`; deactivate Eventchamp and child. Fix missing helpers.
7. **SEO and URLs**: keep existing permalinks. Add 301 redirects for any changed URL. Verify Rank Math / Yoast settings, sitemap, robots.
8. **Final**: get the client's latest live backup, restore it locally, repeat the checklist, then go live.

## Risks and rules

- **Secret in code**: `functions.php:3514` has a hardcoded 11za `authToken`. Move it to a `wp-config.php` constant and keep it out of git. Also review other API keys in `customApis.php`.
- **Mobile app**: the 61 `/api/v1` routes serve an app. Do not change route names, response shapes, JWT behaviour or URLs. Inform the app team before go-live.
- **External services**: `qrcode.21by72.com` (separate app, `qrcode/` folder in site root), `app.11za.in`, `sms.engees.in`, FCM, Razorpay, Google Tag Manager. Test each.
- **Possible past hack**: the old copy has `spam-link.txt`, `spam1.txt` in root. Scan `mu-plugins` and `uploads` for stray `.php` files. Do not copy unknown files to production.
- **Dead code**: do not move `bkp_03-02-23_functions.php`, `error_log` files, or the commented-out `app_notification` CPT.
- **Credentials**: `wp-config.php` has real DB credentials. Keep this copy local, never commit it.

## Regression checklist (run after each module and before go-live)

- [ ] Buy a ticket end to end (cart, checkout, Razorpay payment)
- [ ] Invoice PDF and QR link emails are sent and look correct
- [ ] Hotel: room search, availability, add to cart, checkout
- [ ] Coupons: apply, remove, single-coupon rule, room coupon rule
- [ ] GST number field validates and saves on the order
- [ ] Admin: order columns/filters, QR lists, bulk QR sender, CSV export
- [ ] WhatsApp/SMS: OTP, QR send, attendee phone update
- [ ] Mobile app: login (JWT), a few `/api/v1` calls, push notification
- [ ] Exhibitor, speaker, event, agenda, startup, pitch, livedeal, community pages render
- [ ] Contact Form 7 forms submit and mail
- [ ] Existing URLs resolve, redirects work, sitemap valid

## Open questions for the client

- Latest live backup (files + DB) for final testing.
- Is the mobile app live? Who maintains it?
- Are livedeal, share_deal_valuation, company_master and community still in use?
- Is the engraving field (WooCommerce) still needed?
- Should Eventchamp pages that have no new design (if any) be kept as is?
