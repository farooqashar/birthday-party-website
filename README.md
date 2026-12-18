# Birthday Party Website

A single-page birthday party invitation with the event details and an RSVP form.

Live site: https://farooqashar.github.io/birthday-party-website/

## Features

- Invitation card with who, date, time, location, and dress code.
- RSVP dialog asking for name, email, and number of guests (1–5), with inline validation messages.
- Accessible modal: focus moves into the dialog, the background is made inert, and Escape or clicking outside closes it.
- Confetti animation and a confirmation message once an RSVP is accepted.
- Shows a "this party has already taken place" notice after the event date.

## Tech stack

Plain HTML, CSS, and vanilla JavaScript in `index.html`, plus `favicon.svg`. No build step or dependencies.

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
# then visit http://localhost:8000
```

## Setting up RSVPs

The page is static, so RSVPs need a form endpoint to go anywhere. Set `RSVP_ENDPOINT` in the `<script>` block of `index.html` to a form URL (for example a Formspree form, `https://formspree.io/f/<form id>`). The form is sent as a `POST`, and the confirmation only shows once the endpoint accepts it.

While `RSVP_ENDPOINT` is empty, the RSVP button is hidden and guests are asked to reply to whoever sent them the invitation.

## Customizing

Edit the event details (name, date, time, venue, dress code) directly in `index.html`. The `datetime` attribute on the date's `<time>` element drives the "already taken place" notice.
