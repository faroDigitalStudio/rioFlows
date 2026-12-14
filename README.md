# The Rio Flows

**Move different.** A flow arts community and movement gym in development in the Rio Grande Valley, Texas.

[therioflows.com](https://therioflows.com/) · Prelaunch · v0.3.0 · GitHub Pages

## Pages

- `source/index.html`: Introduce the gym, Open Flow nights, training paths and movement philosophy. Collect Founding List signups, event alerts and general inquiries.
- `source/classes.html`: Explore planned courses and badges, choose class alerts by discipline and preferred time, or apply to teach.
- `source/artists.html`: Watch artist reels, plan performance sets and breaks, request a booking or workshop, or apply to perform.

The Founding List is free. Class alerts do not reserve a spot, and booking requests require confirmation. Keep the facility address and opening date private until announced.

## Development

Adapted from BootstrapMade’s Mentor template using Bootstrap 5, Bootstrap Icons, HTML, CSS and vanilla JavaScript. No build step or custom backend.

From the repository root, run `python -m http.server 8000 --directory source` and open [localhost:8000](http://localhost:8000/). Local forms use the live endpoint.

- `source/assets/css/main.css`: shared branding, responsive layouts and motion styles.
- `source/assets/js/main.js`: navigation, Canvas animation, SVG motion, forms, artist filtering, reel playback, set planner and analytics.
- `source/assets/img/`: logos, `hero-flow.png` and `flowbiwan.jpg`.
- `source/assets/vid/flowbiwan/01.mp4`: Flowbi-wan’s performance reel.

To add an artist, duplicate the `.rio-profile` card in `artists.html`. Update the copy, links, media and data attributes. Roles and disciplines drive booking choices and filters. Search appears with the second profile.

## Integrations

- **Formspark:** All forms share endpoint `177Ye2q6F`. Email subjects identify each request. Use the `gym_updates`, `open_flow_updates` and `class_updates` fields to distinguish opt-ins from inquiries. Follow up and process opt-outs manually.
- **GA4:** `G-74NJ8V9TXS` tracks calls to action, class preferences, reel engagement, planner use and form activity. Only successful submissions trigger `generate_lead`, grouped by `form_type`.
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
- Evaluate a Flow Lab storefront for original accessories and merchandise.

## Version history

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
