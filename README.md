# Mica WebP Optimizer

Convert supported PNG and JPEG images to WebP locally and update safe note references.

## Release 3.4.93

Preserves runtime error reporting while avoiding duplicate conversion failure reports. Local build and tests passed. [Published on GitHub](https://github.com/tutivsoft-com/tool-app-Obsidian-Mica-WebP-Optimizer/releases/tag/3.4.93) and confirmed in Obsidian Community on 4 December 2026.

## Use

Install or update the plugin through Obsidian Community plugins, enable it, and open its settings. Open a note and run **Scan current folder and optimize**, or use **Scan complete vault and optimize**. To limit a scan to a folder or selected images, use the file menu. Enable **Review before conversion** to check the list before starting. Scans and previews are free. Connect an account before converting.

Use **View conversion log** to check results. **Rollback most recent optimization batch** keeps newer note edits and retains unresolved entries for another attempt.

See the [3.4.93 offline checks and screenshots](docs/acceptance/2026-12-17/README.md) for test coverage and known issues.

## Account and billing

Connect your Constance account in plugin settings. If you create an account, confirm the email link and then connect again. Authentication, current offers, free allowance, purchased balance and payment confirmation use the Constance v2 service at https://app.tutivsoft.com.

Current paid names, descriptions, prices, currencies and included units come from the payment provider through Constance. Refresh the displayed offers before buying. If current pricing cannot be verified, buying is unavailable. Only canonical payment fulfillment grants credits. A completed purchase stays saved until the refreshed balance is saved and acknowledged. Pending requests retain their original identity after a retry or restart. Account and Buy credits use separate theme-aware sections with standard Obsidian controls. Balance summaries stay with Account. Purchase progress and elapsed time appear directly below the offers. Automatic checks begin after three seconds, then every five seconds for up to five minutes. Check payment and Cancel current purchase are the only purchase-status actions. Completion requires canonical fulfillment, a saved refreshed balance and acknowledgement of the original purchase. A browser return or timer does not grant credits.

**Known issue in 3.4.93.** Check payment can say "Purchase status checked" when the service returns an error or an empty response. This message does not confirm payment. Keep the pending purchase and retry the check later. Avoid starting another purchase while confirmation is pending.

Mica retains its configured payment vendors and currencies. Existing historical purchases retain their original provider. No payment credentials are bundled in the plugin.

## Privacy and recovery

Account requests send authentication and billing information to Constance. Passwords are not saved. Session credentials and recovery state are kept in local plugin settings. Billing requests do not contain note or image contents. The main processing workflow stays local. Basic app usage events use the existing analytics service without note contents. The local diagnostic buffer is separate from automatic startup and plugin error reports sent to Datadog. Reports include the plugin version, platform, error details and recent action names. Credentials are redacted; details from a failed operation can include file paths or content.

Uncertain older billing records are retained and are never replayed as new v2 charges. Connect the original account and contact support if an earlier operation needs recovery.

## Earlier release 3.4.89

Improves image conversion, preserves Markdown code and valid image links, and detects animated PNG chunks. [Release on GitHub](https://github.com/tutivsoft-com/tool-app-Obsidian-Mica-WebP-Optimizer/releases/tag/3.4.89).

## Earlier release 3.4.86

Version 3.4.86: Rollback preserves newer note and image edits. Automatic conversion retains collision protection, reference updates and refreshed balances.

Obsidian Community release **3.4.86** requires Obsidian **1.5.0** or later. [GitHub release](https://github.com/tutivsoft-com/tool-app-Obsidian-Mica-WebP-Optimizer/releases/tag/3.4.86).

## Support

Choose **Open Help** in settings or run **Open documentation** from the command palette. For a billing problem, retain the original purchase or operation identity and use the account portal. Do not share passwords or session tokens.
