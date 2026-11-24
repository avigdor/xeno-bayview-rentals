# Project architecture

This is a static bilingual hospitality website, hosted directly on Netlify. There is no framework, build step, backend or persistent application state.

- `index.html`: semantic sections, English content and sharing metadata.
- `style.css`: responsive visual design, animations and reduced-motion preferences.
- `app.js`: Greek translations, URL-based language selection and accessible toggle states.
- `netlify.toml`: publish root and remote image CDN allowlist.

Keep every `data-i` text key translated in `app.js`. English is captured from the HTML. Language changes update the document language, title, button states and URL. Do not store language preference in a database; the URL is the source of truth.

Use plain HTML/CSS/JavaScript and retain keyboard focus indicators, semantic headings and responsive layouts. Property details have not been supplied; avoid inventing amenities, rates, capacity, addresses or booking links. Existing photos are explicitly illustrative. The transport guide gives approximate travel information and asks visitors to verify current ferry schedules.

Netlify performs build validation. Do not add generated build artifacts. No secrets belong in frontend code.
