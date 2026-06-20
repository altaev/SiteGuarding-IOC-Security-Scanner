# SiteGuarding IOC Security Scanner — WordPress Plugin

This WordPress plugin functions as a specialized, lightweight diagnostic tool designed to detect indicators of compromise (IOCs) associated with the 13-year supply-chain backdoor operation detailed by Austin Ginder.

## Original Threat Research
This scanner implements detection vectors based entirely on the investigative technical analysis from Anchor Hosting:
👉 **[From a 7 KB file to a 13-year backdoor operation](https://anchor.host/from-a-7-kb-file-to-a-13-year-backdoor-operation/)**

---

## Technical Overview
The backdoor architecture analyzed in the article leverages several sneaky deployment techniques to maintain silent persistence across WordPress sites. This utility performs targeted runtime scans to ensure your system is clear of these specific vectors:

1. **Root Directory Integrity Auditing** Scans the site's `ABSPATH` root folder for standalone drop tools and components left by the dropper (`siteguarding_tools.php`, `plugin.dat.tmp`, `core.web.vitals.php`).

2. **`wp-config.php` Code Injection Parsing** Analyzes the active configuration files to flag hidden `include_once` directives that load remote control logic prior to the formal WordPress initialization sequence.

3. **Deep Non-PHP Binary Inspection** Recursively searches through `wp-content/plugins/` to locate data blobs (`.dat`, `.gzs`, `.bin`) under 50 KB, dynamically executing `zlib` decompression sequences to catch hidden base64 PHP structures and associated C2 domain patterns (`cmsplughub.com`, `safetybis.com`, `siteguarding.com`).

4. **Malicious Portfolio Blacklisting** Cross-references current active and inactive plugins against the known footprint list of 15 malicious burner plugins and modules tied directly to the attacker infrastructure.

---

## Installation & Deployment

1. Navigate to your local server's plugin path: `wp-content/plugins/`.
2. Create a dedicated structural folder: `wp-malware-ioc-scanner/`.
3. Drop the functional file inside: `wp-malware-ioc-scanner.php`.
4. Access your WordPress Dashboard, open **Plugins**, and click **Activate** on the **SiteGuarding IOC Security Scanner**.
5. Head over to **Tools > IOC Scanner** and trigger the validation engine.

---

## Code Infrastructure Snapshot
The plugin builds a distinct management window inside the core administration board:
* **Menu Hook:** Assigned via `admin_menu` under the `manage_options` capability to ensure only administrators can trigger scanning.
* **Nonce Validation:** Uses security tokens via `wp_nonce_field` to obstruct unauthorized remote execution requests.
* **Recursive Scanning:** Leverages PHP's standard `RecursiveIteratorIterator` to efficiently traverse deeply nested directories without impacting memory limits.

## Disclaimer
*This scanning utility is designed to address specific indicators explicitly verified in the referenced document. It should be paired with proactive external firewalls and runtime monitoring applications for broader threat mitigation.*