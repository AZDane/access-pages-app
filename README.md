# Access Pages Preview for Home Assistant

This `next` branch is the separate test channel for Access Pages. Install it
from the Home Assistant App Store with:

`https://github.com/AZDane/access-pages-app#next`

Select **Access Pages Preview**. The preview has its own App identity and data.
Pages, guests, and settings from the regular Access Pages App are not copied.
The local guest HTTPS port defaults to disabled; if you enable it while the
regular App is running, assign a different host port.

Preview version: **0.1.186** — Item 1 guest layout, stable source selection and LayerV setup fix.
The source dropdown stays open during live updates, both inline and in More
settings. Changes to allowed sources and access still take effect.
Switching from local-only mode now opens the LayerV API-key form automatically
inside Home Assistant when no key has been configured.

Cards pack into responsive
columns without large gaps beneath shorter cards. Owners can choose automatic
layout or up to four columns, a smaller header with optional branding, and
optional dialogs for supplementary settings. Narrow screens automatically use
fewer columns. This preview does not include the new device controls, guest
languages, or Wall Tablet features.

[Setup and operating documentation](access_pages_dev/DOCS.md) ·
[Changelog](access_pages_dev/CHANGELOG.md) ·
[Source and feedback](https://github.com/AZDane/access-pages/pull/170)
