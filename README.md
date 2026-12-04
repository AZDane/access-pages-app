# Access Pages Preview for Home Assistant

This `next` branch is the separate test channel for Access Pages. Install it
from the Home Assistant App Store with:

`https://github.com/AZDane/access-pages-app#next`

Select **Access Pages Preview**. The preview has its own App identity and data.
Pages, guests, and settings from the regular Access Pages App are not copied.
The local guest HTTPS port defaults to disabled; if you enable it while the
regular App is running, assign a different host port.

Preview version: **0.1.179**. Guest TV remote cards now keep Volume down and
Volume up together, with navigation and playback in their own rows. New remote
cards require an explicit Android TV Remote, Sony Bravia TV, or Apple TV profile;
individual commands still depend on the TV model and Home Assistant integration.

[Setup and operating documentation](access_pages_dev/DOCS.md) ·
[Changelog](access_pages_dev/CHANGELOG.md) ·
[Source and feedback](https://github.com/AZDane/access-pages/pull/148)
