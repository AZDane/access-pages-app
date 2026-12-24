# Access Pages Preview for Home Assistant

This `next` branch is the separate test channel for Access Pages. Install it
from the Home Assistant App Store with:

`https://github.com/AZDane/access-pages-app#next`

Select **Access Pages Preview**. The preview has its own App identity and data.
Pages, guests, and settings from the regular Access Pages App are not copied.
The local guest HTTPS port defaults to disabled; if you enable it while the
regular App is running, assign a different host port.

Preview version: **0.1.202** — browser-only tablet setup, active guest sharing, clear waiting messages and the guest calendar. Inactive tablet pages avoid repeated disk writes, and guest email no longer blocks tablet refresh or revocation.

Version 0.1.202 fixes tablet control clicks incorrectly ending access and restores automatic recovery after temporary authorization failures. Server-side expiry and revocation remain enforced; failed commands are not replayed.

The inactive tablet now explains when room controls will appear and how to add a guest stay, instead of incorrectly saying that no controls are assigned.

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

Open a saved page's **Preview → Arrange layout** to move cards within areas,
reorder whole areas, adjust columns and compact cards, and inspect phone/tablet
sizes before saving. Cancel discards changes. Hide the arrange handles to
check final guest spacing. Grouped areas now have a subtle enclosing box.
The Preview toolbar fits phones and tablets. Drop anywhere on a card to take
its position; Earlier/Later buttons move one place in the order.
In **Edit**, choose the default guest language and whether guests see the
language selector. A hidden selector always uses the owner's language setting.
**Show Access Pages branding** controls the restored top logo; the small footer
logo stays visible.
Device controls pause while arranging; the owner session is required to save.

Wall Tablet mode supports one enrolled tablet per page in local-only mode.
Use Tablet setup to send a short-lived setup link or display its QR; the tablet
needs only a browser. Use Guests to select non-overlapping stays on the colored
calendar. Share active guest access by link, QR download or configured email.
Wi-Fi and phone-access QR cards are hidden between stays. Tablets and phones
must be able to reach the local Access Pages HTTPS endpoint.

[Setup and operating documentation](access_pages_dev/DOCS.md) ·
[Changelog](access_pages_dev/CHANGELOG.md) ·
[Source and feedback](https://github.com/AZDane/access-pages/pull/182)
