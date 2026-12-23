# Ewan Guards signed updates

Current release: **5.3.36**, sequence **122**.

Owner update source:

```
https://raw.githubusercontent.com/mahmoudbassem283-sys/ewan-guards-updates/main/feed.json
```

Optional per-device Web Push notifications use the Ewan logo and program name. Each device requires an explicit enable action and browser permission. Alerts and the authenticated details page are filtered by current section permissions. Only encrypted count summaries are sent to the browser's push provider; names and national IDs are not included in Push payloads.

The host must remain online. Delivery after closing a page depends on browser/OS background support; force-stopping a browser can prevent delivery. iOS/iPadOS requires a supported Home Screen web app (16.4+). Provider acceptance of a test is not proof of device delivery; verify on the target device.

Validation: 180-test regression run, additional logout/lease/logo/native-click checks, 8 device-UI assertions, service-worker checks, cryptographic round-trip and VAPID verification, and actual supervised signed-upgrade/restart plus three start/stop cycles. Real Windows/mobile push receipt remains a device acceptance check.

The updater verifies the pinned signing key, package SHA-256, size and payload manifest. Packages are pinned to immutable commits. Installation remains an owner action inside the program.

This repository contains signed distribution packages only. No customer databases, account credentials, configuration, backups or private signing keys are published.

4.9.3: explicitly re-alerts when replacing an existing tagged notification; activates the updated worker and checks it before a test send. Cumulative package includes 4.9.1 and 4.9.2 changes. Validated with 30 targeted backend/updater tests, 8 device-UI assertions, repeated-push/worker-activation checks, and a supervised 4.9.2-to-4.9.3 HTTP upgrade with the VAPID key and a pre-existing device subscription preserved. Native popup presentation remains subject to browser/OS policy and a target-device check.

4.9.4: remaining-duration columns for licenses, cars and driver licenses, calculated against the server's current date. Column settings use section/table selection; label settings are grouped by section with search, excluding record values and national IDs. Existing labels, ordering and visibility are preserved through a one-time migration. Validated with 186 regression tests, 14 settings/duration UI assertions, 9 existing column-configuration UI checks, and a supervised signed 4.9.3-to-4.9.4 upgrade with business records, Push subscriptions and customized/hidden license columns preserved. Published to this public update repository with the owner's explicit approval.

4.9.5: optional driver-license photos in the driver editor, with upload/replace/remove and a clickable thumbnail next to the driver's name. Uses the existing vehicle-section view/edit/delete permissions and backup store. Migrates the photo table without losing vehicle/item images. Validated with 191 regression tests, 9 driver-photo UI assertions including an actual upload, and a supervised 4.9.4-to-4.9.5 HTTP upgrade preserving existing images, business fields, settings and Push subscriptions. Published with the owner's explicit approval. No actual driver photographs or customer records are included in this code package.

4.9.6: central show/hide control for the vehicle follow-up tab; separate first image columns for vehicles, driver licenses, licenses and equipment; document-date controls inside vehicle/driver editors. Adds an actual monthly PNG sheet with four named angles and the Arabic month/year in the image, immutable per-month revisions, latest-month display, protected image/ZIP downloads, and backup/restore support using the existing attachment store. Validated with 198 regression tests, 17 monthly/vehicle UI assertions, 9 existing driver-photo UI assertions, and a supervised 4.9.5-to-4.9.6 upgrade preserving business records, photos, column customizations and Push subscriptions. Published with explicit owner approval. No user photographs, records, credentials or private signing key are included in the update package.

4.9.7: center photo/monthly headers and cells by stable column identity, including renamed columns; keep both saved monthly sheets and empty four-angle sheets at the primary thumbnail size (84 × 66 pixels). Full image and archive remain available on click. Validated with 17 functional monthly/vehicle UI assertions, JavaScript syntax checks and signed-package verification. Browser visual QA was unavailable because the remote browser could not reach the local test server. Published under the owner's standing authorization for code-only update packages.

4.9.8: standalone image printing for primary car, driver-license, license and equipment photos. Monthly archive printing supports the selected revision or all current/previous immutable revisions, one image per A4 page with vehicle/month/revision/date captions. Checks section print permission, waits for all selected images, aborts on load failure, and restores the page after print/cancel. Validated with 34 functional DOM assertions including actual archive uploads and isolated print-content selection, JavaScript syntax checks and signed-package verification. Native print-dialog layout remains a target-device acceptance check. Published with explicit owner approval; no customer photos, records, credentials or private signing key are included.

4.9.9: remaining-duration warnings use yellow for 21–30 days and red for 20 days or fewer, including expiry; alert summaries distinguish both stages. Monthly thumbnails open only the saved image; editing and revision archives are accessed through the vehicle editor. Adds column sorting/filtering and browser/account-scoped manual row ordering, default license urgency ordering, global dashboard label/order editing, isolated employee-detail printing with ID masking and section print permission, simplified compliance labels, direct saved Drive employee-file links, and removal of equipment quantity confirmation badges. Validated with 198 existing backend tests, 3 added stage/layout tests, 22 functional DOM assertions, signature/package checks, and a supervised signed 4.9.8-to-4.9.9 HTTP upgrade plus three start/stop cycles preserving data, settings, photos and Push subscriptions. Native browser/Windows print presentation remains a target-device acceptance check. Published with explicit owner approval; this package contains code only and no customer records, photographs or private signing key.

5.3.29 adds printing to reference and Drive previews on the 5.3.27 line. Private reference scans stay off this public feed.

5.3.30 uses PDF.js (Apache-2.0) for in-app document preview. Equipment incidents no longer reduce inventory in draft statements.

5.3.31 adds document zoom, native PDF printing where supported and parallel section loading.
