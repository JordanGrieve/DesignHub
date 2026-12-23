# DesignHub

A one-page website for a made-up design studio in Edinburgh. I built it to practise
carousels, animation and a layout with a fixed sidebar in React.

**Live:** <https://design-hub-navy.vercel.app>

![The DesignHub home page: a fixed sidebar on the left, a large "User-centered" headline in the middle and a list of services on the right](docs/images/home.jpg)

It's the front end only. The studio and its portfolio are invented, the contact form doesn't
send anything, and the Contact Us and other call-to-action buttons are placeholders.

## What's in it

- A hero carousel that plays by itself, with four slides
- A portfolio carousel
- A contact section with an accordion and a form
- A fixed sidebar on wide screens, hidden on small ones. The burger icon is a placeholder and
  doesn't open a menu

## Tech stack

- React 19, built with Vite
- Tailwind CSS 4
- Embla Carousel and React Alice Carousel
- Material UI for the accordion, Motion for animation

## Run it

You need Node.js 20.19 or newer in the 20 series, or 22.12 or newer.

```bash
npm install
npm run dev
```

Then open the address Vite prints, usually http://localhost:5173.
