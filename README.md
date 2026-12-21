# Access Pages Preview for Home Assistant

This `next` branch is the separate test channel for Access Pages. Install it
from the Home Assistant App Store with:

`https://github.com/AZDane/access-pages-app#next`

Select **Access Pages Preview**. The preview has its own App identity and data.
Pages, guests, and settings from the regular Access Pages App are not copied.
The local guest HTTPS port defaults to disabled; if you enable it while the
regular App is running, assign a different host port.

Preview version: **0.1.187** — Items 1–3 for testing.

- **Layout:** responsive packed columns, compact headers, optional branding and
  More settings. Source selection stays steady during live updates. Switching
  from Local to LayerV without a key opens the setup form automatically.
- **Device controls:** separately approved climate presets, fan and swing modes,
  and supported light colour and colour temperature. Brightness remains
  available while supported lights are off. Enable additional controls in the
  page editor; existing pages gain no new permissions automatically.
- **Guest languages:** English, Thai, Dutch, Spanish, French, German and Danish,
  with browser-language selection, a guest selector, optional translated owner
  wording and selectable invitation/email languages. Administration stays in
  English. Non-English wording still needs fluent-speaker review.

Wall Tablet and Wi-Fi/guest QR features are not included in this Preview.

[Setup and operating documentation](access_pages_dev/DOCS.md) ·
[Changelog](access_pages_dev/CHANGELOG.md) ·
[Source and feedback](https://github.com/AZDane/access-pages/pull/176)
