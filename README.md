# Pasupuleti & Dandu Wedding Invitation

A responsive, bilingual Telugu Hindu wedding invitation built as a single HTML page.

## View the invitation

Open `index.html` in a browser. No installation or build step is required.

For local development, you can serve the folder with Python:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Files

- `index.html` — invitation page, styles, scripts, and inline SVG favicon.
- `music.mp3` — ambient wedding music played after a guest opens the invitation.
- `.gitignore` — ignores common operating-system, editor, and generated files.

Keep `music.mp3` beside `index.html` so the audio player can find it. Playback begins after the guest clicks **Open Invitation**, fades to full media volume, and can be muted with the floating music button.

## Invitation features

- English and Telugu language toggle.
- Live countdown to the wedding muhurtham.
- Bride and groom family details, event itinerary, and venue map.
- Google Calendar links and directions.
- Blessings button with a flower-petal animation.

Tailwind CSS and Google Fonts are loaded from their CDNs, and the map is embedded from Google Maps; an internet connection is needed for those external resources.

## Celebration details

- **Reception & Dinner:** Tuesday, 15 December 2026, from 7:00 PM.
- **Sumuhurtham:** Wednesday, 16 December 2026, 3:10–4:10 AM (Subha Thula Lagnam).
- **Venue:** B.D.S Function Hall, Molakaladinne, Punganur Road, Madanapalli.
