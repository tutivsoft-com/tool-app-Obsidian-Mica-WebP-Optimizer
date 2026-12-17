# Mica WebP Optimizer 3.4.93 offline checks

On 17 December 2026, the [public plugin](../../../README.md) ran in headless Chromium with desktop (840 x 850) and touch (390 x 850) layouts. The tested main.js matched the 3.4.93 Git tag. A test host supplied Obsidian controls, in-memory files, synthetic account responses and a clipboard stub. Plugin styles ran alongside test host styles. Network access was blocked.

## Results

- File checks passed for PNG, JPEG, unsupported extensions, folder boundaries, output collisions, relative paths and animated PNG detection.
- Both layouts opened Help, folder selection, review and log views. A mixed scan included two images and skipped a GIF and an animated PNG. Selecting the same image twice produced one entry for that image. Starting without an account prompted connection.
- The bundled encoder converted generated PNG and JPEG images in lossy and near-lossless modes. Each 120 x 80 input produced a decodable 60 x 40 WebP. Invalid and animated inputs were rejected.
- An in-memory note kept its inline code and image width while its Markdown and wiki links changed to WebP. Rollback preserved a later edit and retained the recovery entry. Retrying against the expected content restored the original note.
- Progress and larger-file dialogs ran with simulated batch state. Pause, resume, cancel and both file choices called the expected handlers.

## Known issues and regression checks

1. Open settings in Simple mode and scroll to the bottom. Both layouts display Version 3.4.93 twice. Expect one version below Help and diagnostics.
2. Resume a saved purchase in a test account and choose Check payment. Supply HTTP 503 or HTTP 200 with no status data. Both layouts incorrectly report "Purchase status checked". A thrown network error correctly asks the user to retry. All three failures kept the original pending record in memory and in saved settings. Expect the retry message and unchanged record for each failure.

## Screenshots

| View | Desktop layout | Touch layout |
| --- | --- | --- |
| Account | [Desktop](desktop/01-account.png) | [Touch](mobile/01-account.png) |
| Help | [Desktop](desktop/02-help.png) | [Touch](mobile/02-help.png) |
| Simple settings | [Desktop](desktop/03-simple.png) | [Touch](mobile/03-simple.png) |
| Advanced settings | [Desktop](desktop/04-advanced.png) | [Touch](mobile/04-advanced.png) |
| Empty conversion log | [Desktop](desktop/05-log.png) | [Touch](mobile/05-log.png) |
| Folder picker | [Desktop](desktop/06-folder.png) | [Touch](mobile/06-folder.png) |
| Mixed scan review | [Desktop](desktop/07-review.png) | [Touch](mobile/07-review.png) |
| Paused progress | [Desktop](desktop/08-paused.png) | [Touch](mobile/08-paused.png) |
| Larger output | [Desktop](desktop/09-larger.png) | [Touch](mobile/09-larger.png) |
| Unverified purchase status | [Desktop](desktop/10-purchase.png) | [Touch](mobile/10-purchase.png) |

These checks did not run inside native Obsidian. Real vault writes, background file events, live authentication, offer retrieval, payment, fulfillment and telemetry delivery remain unverified. See the [earlier desktop report](../2026-11-24/CASE_REPORT.md) for separate testing of 3.4.86.
