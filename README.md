# The Rio Flows

**Move different.** A flow arts community and movement gym in development in the Rio Grande Valley, Texas.

[therioflows.com](https://therioflows.com/) · Prelaunch · v0.4.1 · GitHub Pages

## Pages

- `source/index.html`: Introduce the gym, Open Flow nights, training paths and movement philosophy. Collect Founding List signups, event alerts and general inquiries.
- `source/classes.html`: Explore planned courses and badges, choose class alerts by discipline and preferred time, or apply to teach.
- `source/artists.html`: Watch reels, plan sets, book a performance or workshop, or apply to perform or teach. Event planning inquiries can go directly to [Oddfield Productions](https://oddfieldproductions.com/#contact).
- `source/flow-lab.html`: Request a Training Weapons quote, or choose alerts for Flow Toys, LED Props, Fire Props, Gloving Tech, Accessories, Apparel and Custom Made.

The Founding List is free. Class alerts do not reserve a spot, and booking requests require confirmation. Keep the facility address and opening date private until announced.

## Development

Adapted from BootstrapMade’s Mentor template using Bootstrap 5, Bootstrap Icons, HTML, CSS and vanilla JavaScript. No build step or custom backend.

From the repository root, run `python -m http.server 8000 --directory source` and open [localhost:8000](http://localhost:8000/). Local forms use the live endpoint.

- `source/assets/css/main.css`: shared branding, responsive layouts and motion styles.
- `source/assets/js/main.js`: navigation, Canvas animation, SVG motion, forms, artist filtering, reel playback, set planner and analytics.
- `source/assets/img/`: logos, `hero-flow.png` and `flowbiwan.jpg`.
- `source/assets/vid/flowbiwan/01.mp4`: Flowbi-wan’s performance reel.

To add an artist, duplicate the `.rio-profile` card in `artists.html`. Update the copy, links, media and data attributes. Roles and disciplines drive booking choices and filters. Search appears with the second profile.

## Flow Lab

Edit `source/assets/js/flow-lab-catalog.js`. Keep IDs stable so shared links and reports continue to work.

| Status | Visitor action | Setup |
| --- | --- | --- |
| `inquiry` | Request pricing and timing | Reserved for `training`. Share `flow-lab.html#training`. |
| `alert` | Choose one or more collections | Share `flow-lab.html#notify-gloving`, replacing `gloving` with the collection ID. |
| `live` | View a listing in the shop | Set `storeUrl` and the item's `url` on the same HTTPS storefront. |
| `hidden` | No visible card | Catalog data is still public. |

The quote form collects a prop, wood preference, quantity, city or ZIP, contact details and optional notes. Choosing Other requires a description. Confirm availability and pricing by email. Custom Made collects interest only.

Earlier links to `#staffs` and `#notify-training` open the quote form. `#notify-swinging` selects Flow Toys.

Add a product with a unique ID to keep its collection open for alerts. Set `image` and `alt` to replace the animated print with a photo. Add `back` and `backAlt` for a second view. The external store handles inventory, payments and shipping. No checkout is connected yet.

## Integrations

- **Formspark:** All forms share endpoint `177Ye2q6F`. Filter opt-ins by `gym_updates`, `open_flow_updates`, `class_updates` or `flow_lab_updates`. Send Lab notices manually to opted-in contacts for the selected `product_ids`. Quote requests are reply-only. Honor opt-outs across exports.
- **GA4:** `G-74NJ8V9TXS` tracks calls to action, class preferences, reel engagement, planner use and form activity. Only successful submissions trigger `generate_lead`, grouped by `form_type`.
- **Lab and referrals:** Compare `training_inquiry` and `flow_lab` leads. Count collection choices with `rio_lab_signup` (one per selection) and Oddfield referrals with `rio_partner_click`.
- **SEO:** Each page includes a canonical URL, social metadata and Organization JSON-LD.

## Release checklist

- [x] Check responsive layouts, internal links and simulated form submissions
- [ ] Verify the deployed profile photo, MP4 playback and motion controls on mobile
- [ ] Confirm Formspark inbox delivery and opt-in fields with live test submissions
- [ ] Verify GA4 events in DebugView, mark `generate_lead` as a key event and register `form_type` as an event-scoped custom dimension
- [ ] Preserve the existing MailerLite subscriber’s preferences before retiring the old list

## Next

- Publish confirmed class dates, registration links and Open Flow events.
- Add approved artist and instructor profiles, guided flows and original footage.
- Publish membership options once finalized.
- Photograph the first products, connect a storefront and test an order that combines studio gear with print-on-demand apparel.

## Version history

### v0.4.1 - 2026-12-16

- Group staff and practice spear inquiries under Training Weapons
- Add prop and wood choices, conditional requests and mobile form refinements
- Add Custom Made alerts and preserve existing collection links

### v0.4.0 - 2026-12-16

- Introduce Flow Lab with eight animated collections, staff quotes and release alerts
- Add shareable form presets, store links for future products and GA4 tracking
- Simplify navigation and add an Oddfield planning referral below artist booking

### v0.3.0 - 2026-12-13

- Add dedicated Classes and Artists pages, instructor applications and performance booking
- Replace the MailerLite embed and Eventbrite registration link with Formspark interest forms
- Introduce River Weave, animated Open Flow artwork, illustrated badges and movement diagrams
- Simplify navigation, expand the footer and track visitor actions in GA4

### v0.2.0 - 2026-10-22

- Add hero, classes, Open Flow and community image placements
- Introduce training paths, badge icons and equipment-access guidance
- Expand Open Flow event content and independent-practice FAQs
- Refine typography, brand accents, navigation and signup buttons
- Improve responsive image sizing, section spacing and footer styling

### v0.1.0 - 2026-10-13

- Establish the branded Rio Flows homepage
- Introduce classes, movement philosophy and community content
- Connect founding-list signup, Eventbrite and social profiles
- Add analytics, SEO foundations and accessible navigation
