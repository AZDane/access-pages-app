# Access Pages for Home Assistant

Access Pages gives temporary guests access to a small, explicitly
approved part of Home Assistant without making Home Assistant or the
home network publicly reachable.

A guest can be given a purpose-built page containing only the devices,
information, and controls they need. They do not need a Home Assistant
account, password, or VPN access, and no inbound router port needs to be
opened.

## Install Access Pages

[![Open in Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FAZDane%2Faccess-pages-app)

The button opens Home Assistant with the repository URL filled in. Confirm
**Add**, then select **Access Pages → Install → Start → Open Web UI**.

You need a Home Assistant installation that supports Apps, running on amd64
or aarch64 hardware with Home Assistant Core 2026.10.4 or later. Remote guest
access also requires a [LayerV account and dedicated API key](https://layerv.ai/qurl/dashboard/keys/).

To add the repository manually, or if the button cannot reach your Home Assistant:

1. Open **Settings → Apps → Install app** to enter the App store.
2. Open the top-right menu and select **Repositories**.
3. Add `https://github.com/AZDane/access-pages-app` and confirm **Add**.
4. Select **Access Pages**, choose **Install**, then **Start** and **Open Web UI**.
5. Choose **Connect LayerV (Recommended)** using your dedicated API key,
   or follow the [local-only setup guide](https://github.com/AZDane/access-pages/blob/main/homeassistant-app/LOCAL_ONLY_SETUP.md).

[Installation](access_pages/DOCS.md#installation) ·
[LayerV setup](access_pages/DOCS.md#set-up-layerv) ·
[Owner responsibility](#owner-responsibility) ·
[Configuration](access_pages/DOCS.md#configuration-reference) ·
[Upgrading and recovery](access_pages/DOCS.md#security-update-in-app-01138) ·
[Current release](#installation-and-current-release) ·
[Changelog](access_pages/CHANGELOG.md)

## What it looks like

Access Pages lets you create purpose-specific pages for different guests,
then share only the controls that guest needs.

<p align="center">
  <img src="https://raw.githubusercontent.com/AZDane/access-pages/30ad2605ce7f4f0f4cc536fd1f4fb705041a991d/docs/images/admin.png"
       alt="Access Pages administration showing purpose-specific Home Assistant access pages"
       width="48%">
  <img src="https://raw.githubusercontent.com/AZDane/access-pages/30ad2605ce7f4f0f4cc536fd1f4fb705041a991d/docs/images/guest.png"
       alt="Access Pages guest view showing limited vacation-rental controls"
       width="32%">
</p>

## The challenge

Giving temporary guests access to Home Assistant creates a difficult set
of requirements:

-   Home Assistant and the home network should not become publicly
    reachable.
-   No inbound router ports should need to be opened.
-   Temporary visitors should not require Home Assistant accounts,
    passwords, or VPN access.
-   Guests should see only the devices and controls they need.
-   Access should expire automatically and remain revocable at any time.
-   Revoking one guest should not interrupt anyone else.

AI-assisted reconnaissance and exploitation are rapidly shrinking the
time between the discovery of a vulnerability and active attacks against
it. As attacks move toward machine speed, protecting a publicly
discoverable service becomes an increasingly difficult race.

**The safest endpoint is one an unauthorized attacker cannot discover or
reach. You cannot attack what you cannot see.**

## Local by design

This approach aligns with Home Assistant's vision of the Open Home,
which places privacy, choice, and sustainability at the heart of the
smart home.

Home Assistant states that devices should work locally and that cloud
connections should be additional and opt-in. Access Pages preserves that
local-first model: Home Assistant, its devices, and its administrative
interface remain inside the home.

The goal is not to move Home Assistant into the cloud. It is to let an
authorized guest reach a small, explicitly approved part of it without
exposing Home Assistant or the home network to the public internet.

## An invisible path to the home

Access Pages uses the **Network-Infrastructure Hiding Protocol (NHP)**,
a cryptography-powered Zero Trust protocol based on an
**authenticate-before-connect** model.

Traditional remote-access services expose an endpoint first and
authenticate the visitor after a connection has been made. NHP reverses
that order. The protected endpoint remains invisible and unreachable
until access has been cryptographically verified.

NHP is the open-source network-hiding technology developed by OpenNHP.
The [LayerV](https://layerv.ai) team are core builders of OpenNHP, and LayerV's founding team
co-authored the Cloud Security Alliance (CSA) NHP specification. LayerV
provides the external managed NHP/qURL connectivity service and developer
tools currently used by Access Pages. The protocol is also documented in
an IETF Internet-Draft.

For more about the relationship between LayerV, OpenNHP, the CSA
specification, and the IETF work, see
[LayerV's OpenNHP standards page](https://layerv.ai/standards/).

Access Pages is independently developed open-source software. It
determines and enforces the Home Assistant capabilities available
through that connection.

The Access Pages App establishes the protected NHP/FRP path. A guest
reaches that path through a valid LayerV qURL rather than through a
public Home Assistant or Gateway endpoint.

## Purpose-limited guest access

After the protected path is available, the Access Pages Gateway limits
what the guest can actually use.

Each guest receives an independent access grant. The grant determines
how long access lasts and whether the invitation is renewable or
single-use where supported.

The guest-facing page is narrowly limited to the capabilities selected
by the Home Assistant administrator.

Depending on the devices integrated with Home Assistant and the categories
enabled by the owner, a **Guest** page might allow someone to:

-   turn selected lights on or off;
-   check room temperature and adjust a thermostat;
-   turn a garden water feature on or off;
-   switch Jacuzzi jets on or off;
-   play or pause music on selected speakers; and
-   view periodic still images from a selected camera.

The owner can also choose additional supported actions, such as unlocking
a selected door, where appropriate for their installation.

It does not expose the regular Home Assistant dashboard, configuration,
history, or unrelated entities.

The Gateway enforces the approved capabilities on the server. The
browser cannot gain additional Home Assistant capabilities simply by
changing what it submits.

## Owner Responsibility

Home Assistant owners control what guests can access and are responsible
for deciding what is appropriate and safe for their installation. Home
Assistant is highly customizable: entities and actions can control
physical equipment, locks, doors, gates, appliances, security equipment,
or other systems where unintended operation has real-world consequences.
Access Pages cannot determine whether an entity or action is safe for
guest use. Owners must review what each entity actually controls, the
actions they expose, and whether the available protections are appropriate.

The App defaults to
`include_domains: "light,switch,fan,media_player,climate,vacuum,sensor"`.
Edit this setting to choose domains, or leave it empty to allow all domains,
subject to other configured filters and exclusions. Entity categories are
configuration aids, not safety classifications; even a `light` entity is
not inherently safe.

Treat qURLs as access credentials. Once a qURL is provided for sharing,
Access Pages cannot control how an owner or guest stores, transmits,
forwards, screenshots, publishes, or otherwise distributes it. Someone
who obtains a valid qURL may be able to reach the associated guest access,
subject to any additional protections configured by the owner.

The owner is responsible for deciding who receives a qURL, how it is
distributed, how long access remains valid, and whether protections such
as email verification, proximity requirements for actions, expiration,
or revocation are appropriate.

## More than a hidden URL

Access Pages does not rely on the secrecy of a public web address.

The NHP-controlled access path is kept out of reach until admission
succeeds, while the Gateway independently limits the capabilities
available after admission.

The guest-facing runtime is also isolated from privileged Gateway
functions. It is not given general Home Assistant administrative
authority or the credentials used to manage [LayerV](https://layerv.ai) access.

Additional controls include expiration, individual revocation, optional
email-code verification, optional proximity requirements for actions,
guest activity records, security events, administrator alerts, and
read-only camera stills.

## Getting started

Access Pages runs as a Home Assistant App. [LayerV](https://layerv.ai) is
the Recommended and strongest guest-access mode, including remote access.
Access Pages also offers optional local-only HTTPS for trusted private
networks; that mode does not require a LayerV account.

1.  Install **Access Pages**.
2.  Choose an access mode:
    - **LayerV (Recommended):** [create or sign in to a LayerV account](https://layerv.ai/qurl/dashboard/keys/),
      create a dedicated API key with **Read qURLs**,
      **Create, update & delete qURLs**, and
      **Mint qURL Connector enrollment tokens**, and connect the App.
      Leave **Redeem tokens and share by CRID (headless access)** unchecked.
    - **Local-only HTTPS:** use a dedicated DuckDNS hostname and DNS-01
      credentials, restrict allowed source networks, and expose the guest
      port only to the intended trusted private network.
3.  Create an Access Page and choose its Home Assistant entities and
    permitted actions.
4.  Create a guest, choose the access lifetime and optional protections,
    and share the generated guest link.

See [DOCS.md](access_pages/DOCS.md) for complete setup and operating instructions.

## Installation and current release

This is the public Home Assistant App Store repository for **Access Pages 0.1.202**. Access Pages shares selected Home Assistant controls through expiring, revocable guest links. [LayerV](https://layerv.ai) qURL/NHP remains the Recommended and strongest mode; a LayerV account and dedicated management API key are required only when using LayerV. Optional local-only HTTPS is available for trusted private networks.

The default domains are `light,switch,fan,media_player,remote,climate,vacuum,sensor`. Clear `include_domains` to allow all domains, subject to other configured filters and exclusions. Entity categories are configuration aids, not safety classifications; owners remain responsible for reviewing what each entity controls and how guest qURLs are shared.

Release 0.1.202 fixes tablet control clicks incorrectly ending access and restores automatic recovery after temporary authorization failures. Server-side expiry and revocation remain enforced; failed commands are not replayed.

Release 0.1.201 clarifies the inactive Wall Tablet screen: controls appear automatically when a scheduled guest stay begins. It replaces the misleading empty-page warning between stays in all seven guest languages.

Release 0.1.200 adds local-only Wall Tablet mode with one paired tablet per page, non-overlapping guest stays, a colored selection calendar, and movable Wi-Fi and phone-access QR cards. The tablet needs only a browser and stays enrolled between guests; controls and QR access follow the guest dates. Owners can share active guest access by link, QR download or configured email. Inactive pages avoid repeated disk writes, and email delivery no longer blocks tablet refresh or revocation. See the [Wall Tablet guide](https://github.com/AZDane/access-pages/blob/main/docs/wall-tablet.md).

Release 0.1.193 adds responsive guest layouts and an editable Preview with drag-and-drop arrangement, area grouping, and compact cards. It includes optional advanced climate and light controls, seven guest languages including Danish, configurable top branding with a permanent footer logo, and a guest language selector that is off by default. It also fixes source-picker refresh interruptions and opens API-key setup when switching from local-only mode to LayerV without a key. Existing permissions do not expand automatically.

Release 0.1.179 groups approved TV remote volume controls together on guest cards. This release also adds explicit Android TV Remote, Sony Bravia TV, and Apple TV command profiles. Page owners choose each remote integration and approve individual keys; guests cannot choose arbitrary commands. Owner preview shows Home Assistant rejection status when a command fails.

Release 0.1.167 adds optional local-only guest HTTPS with dedicated DuckDNS DNS-01 certificates, source-network restrictions, and separate listener and provisioner identities. LayerV remains the Recommended default and keeps the local guest port closed. Existing settings, pages, grants, and LayerV connections are preserved; switching access modes revokes guest grants and sessions.

Release 0.1.169 enables scheduled invitations in local-only HTTPS mode when SMTP and the private-network guest listener are ready. Each occurrence receives its own expiring local link, with the existing delivery, retry, history, and revocation controls. Release 0.1.168 improved the guest-mode switch while preserving existing pages and settings.

Version 0.1.162 defaults verification codes to unchecked for new scheduled guests and warns about unsaved entity and page edits. Existing verification choices are preserved; Apply selections keeps a draft until Save page succeeds. Advance delivery remains available for scheduled guests. Choose **24 hours before** (the new-schedule default), **1 hour before**, or **When access starts**; one-time schedules also offer **Immediately after saving**. If the selected email time has passed, a highlighted notice explains that delivery is queued immediately after saving. The original access window remains unchanged. Existing schedules keep their prior delivery timing. See [schedule management documentation](access_pages/DOCS.md#guest-cards-combined-history-and-retention).

Editing, pausing, or deleting a schedule cancels invitations whose access has not started. Active invitations keep their original end unless explicitly revoked. **Revoke guest** ends all current and future invitations for that guest. A fresh link is issued for each occurrence; delivery and access status are shown separately. Registered-account lifetime limits have not been live-tested for a 25-hour invitation; the anonymous account's separate one-day limit is not applied to registered schedules.

Choose **Access now** or **Scheduled access** from **Add guest**. Scheduled invitations require SMTP and use your browser's local timezone by default, with a selector for other zones. Each window receives a fresh emailed guest link and ends at its original deadline, including open sessions. Local-only guest links are reachable only from allowed private networks.

Schedules survive ordinary restarts and upgrades. Home Assistant cold backups exclude a scheduling authorization marker so restored schedules are blocked and their restored grants are revoked before guest services start. Review and resume future invitations after restoring; manual filesystem restores must omit the marker too. Back up the App before updating. No connection reset is required. Both architecture images are validated before publication with SBOMs, provenance and Cosign signing. Nine bounded application-specific non-applicability assessments remain in use and must be reassessed before February 26, 2027 00:00 UTC. These assessments are not package fixes. The isolated Home Assistant Green evaluation covered installation, upgrade, restart and rollback; its owner confirmed email delivery and guest control of a demo entity.

Existing saved pages and guest access remain intact. Before saving an existing page again, allow the domains it uses or remove those controls. This release packages qURL CLI 4.11.2 with [LayerV](https://layerv.ai) Connector 0.14.13 and retains saved Home Assistant settings, administrator configuration and Connector identity. No guest-link migration or automatic identity reset is introduced.

Back up the App and stop the old version completely before updating through Home Assistant. Existing guest links have no compatibility guarantee; revoke unwanted guests through the normal controls, allow durable remote cleanup to finish, and create new invitations as needed. Do not delete the ownership lock or reset the account/Connector merely to upgrade. Follow the [installation and recovery instructions](access_pages/DOCS.md#security-update-in-app-01138).

All required source checks and AMD64/ARM64 build and runtime probes passed. For 0.1.183, a disposable anonymous enrollment upgraded from qURL 4.2.0 to 4.11.2 without another login; resource identities were retained and both post-upgrade content transfers passed. The 4.2.0 baseline transfers reported service busy, so this was not a successful before-and-after transfer comparison. Separate Chromium checks verified guest revocation and denial of restored sessions and invitations. Native HAOS testing independently covered local-data upgrade, restart and backup restoration. The combined live LayerV/browser/native-restore flow and mobile/network-reconnect acceptance remain unverified. With temporary diagnostic capture Off, verify fresh guest publication, a harmless action followed by fresh state, expiry, individual/bulk revocation, warm restart and mobile/network reconnect using disposable guests. Check the target appliance's AppArmor audit logs. The historical timeout is not claimed resolved.

The native **Temporary diagnostic capture request** option explains its one-shot behavior. To capture an issue, choose 30 minutes, save and restart. New `ap_diag` records include UTC timestamps. Use the App's Logs and Download logs controls. Capture expires automatically; the saved duration is not runtime status. Restarting a consumed selection must not restart capture. Re-arm by choosing Off, saving and restarting, then choosing a duration, saving and restarting again.

Diagnostic output remains bounded. An unsampled request that hangs without a detected failure may leave no useful early-boundary evidence. See the [0.1.128 acceptance notes](https://github.com/AZDane/access-pages/releases/tag/v0.1.128) and [operating documentation](access_pages/DOCS.md) for remaining acceptance checks and diagnostic limitations.

Use the [installation button or manual steps](#install-access-pages) to add the repository, then install or update **Access Pages** on an amd64 or aarch64 Home Assistant installation that supports Apps.

- [Installation and operating documentation](access_pages/DOCS.md)
- [App changelog](access_pages/CHANGELOG.md)
- [Application source](https://github.com/AZDane/access-pages)
- [Private vulnerability reporting](https://github.com/AZDane/access-pages/security/advisories/new)

The App uses the versioned image `ghcr.io/azdane/access-pages-app:0.1.202`. This normal release also updates the latest image tags; existing versioned images remain available. See the [0.1.202 release notes](https://github.com/AZDane/access-pages/releases/tag/v0.1.202).

## License and branding

Access Pages LLC owns the founder-owned Access Pages intellectual property
assigned to it by John Raahauge. Third-party and contributor-owned material
remains subject to its existing ownership and licenses.

The Access Pages Gateway source code is licensed under the MIT License.

The MIT License also covers the Gateway documentation. The App icon and logo
are Access Pages artwork. The license does not grant permission to use the
[LayerV](https://layerv.ai) name, trademarks, wordmarks, logos, or other brand assets except as
necessary to identify an unmodified copy of this software.

Files specifically covered by this exclusion include:

- `static/layerv.png`
- `static/layerv-wordmark.png`

Do not use LayerV branding to imply sponsorship, endorsement, affiliation, or
official status without prior written permission from LayerV.

See [BRAND_ASSETS.md](https://github.com/AZDane/access-pages/blob/main/BRAND_ASSETS.md)
for the full notice. For brand-use questions, visit [LayerV](https://layerv.ai).
