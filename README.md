# Access Pages Preview for Home Assistant

This `next` branch is the separate test channel for Access Pages. Install it
from the Home Assistant App Store with:

`https://github.com/AZDane/access-pages-app#next`

Select **Access Pages Preview**. The preview has its own App identity and data.
Pages, guests, and settings from the regular Access Pages App are not copied.
The local guest HTTPS port defaults to disabled; if you enable it while the
regular App is running, assign a different host port.

Preview version: **0.1.178**. New remote cards require an explicit choice of
Android TV Remote, Sony Bravia TV, or Apple TV before saving. If a preview command fails,
the owner sees whether Home Assistant rejected it and the HTTP status. Check
the integration attached to each remote entity, then select the matching profile.
Individual commands still depend on the TV model and Home Assistant integration.

[Setup and operating documentation](access_pages_dev/DOCS.md) ·
[Changelog](access_pages_dev/CHANGELOG.md) ·
[Source and feedback](https://github.com/AZDane/access-pages/pull/148)
