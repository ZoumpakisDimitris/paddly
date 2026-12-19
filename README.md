# Paddly

A concept and prototype for an all-in-one platform for padel players: find partners, book courts and track performance.

Built as the term project for **CSE350 – E-Commerce and the Internet** (B.Sc. Computer Information Systems, European University Cyprus, May 2025).

## The idea

Padel players struggle to find suitable partners and open courts, and the tools they use today are scattered across WhatsApp groups, Facebook and basic booking apps. Paddly combines three things in one place:

1. **Matchmaking**: suggestions based on skill level and location.
2. **Court booking**: live availability and instant reservation.
3. **Player stats**: match history, leaderboards and progress tracking.

## What was actually built

This is a student prototype. The table below says what works and what doesn't.

| Feature | Status |
|---|---|
| Court booking | Working, built on the Bookly plugin |
| Website and e-commerce stack | Working: WordPress, Astra theme, Elementor, WooCommerce |
| Shop (rackets, balls, accessories) | Working, built on WooCommerce |
| Leaderboard | Concept only: a static table with sample data |
| Skill-based matchmaking | Planned |
| Player statistics dashboard | Planned |

## Tech stack

WordPress, Astra, Elementor, WooCommerce, Bookly, Stripe and PayPal payment plugins, hosted locally with Local by Flywheel.

The site is configuration and content on top of existing plugins, so it has no custom code. The WordPress files are left out of this repository on purpose.

## Documents

All in [`docs/`](docs/):

| Document | What it covers |
|---|---|
| [Business Plan](docs/Paddly%20Business%20Plan.pdf) | Market, competitors, SWOT, revenue model (freemium, booking fees, ads), go-to-market starting in Cyprus |
| [System Analysis](docs/Paddly%20System%20Analysis.pdf) | Business objectives mapped to system functions and information requirements |
| [Website Documentation](docs/eCommerce%20Website%20Documentation.pdf) | Purpose, audience, functionality and use cases |
| [Presentation](docs/Paddly%20Presentation.pdf) | Final course presentation |

## Screenshots

### Homepage
Hero, feature highlights and featured products. The feature cards describe the full product vision, including matchmaking, which is still planned (see the status table above).

![Paddly homepage](screenshots/00-homepage.png)

### Book Courts
Partner clubs in Nicosia, each linking to the booking flow.

![Book Courts page listing partner padel clubs](screenshots/01-book-courts.png)

### Booking flow
A five-step Bookly wizard: Service, Time, Details, Payment, Done.

![Bookly court booking form](screenshots/02-booking-form.png)

### Shop
A WooCommerce store for rackets, balls, shoes and accessories.

![Padel equipment shop](screenshots/03-shop.png)

### Leaderboard (concept)
A static mock-up with sample players. It is **not** connected to real match data yet.

![Leaderboard mock-up with sample data](screenshots/04-leaderboard.png)

## What I'd do next

- Build the leaderboard and player profiles as a custom plugin (PHP and MySQL).
- Prototype a simple rating-based matchmaking algorithm before adding any "AI" claims.
- Add UML and ER diagrams to the system analysis.

## Author

Dimitris Zoumpakis
