# Steep

*by Tea Powered Solutions*

▶ **Watch the intro video:** [Introducing Steep](https://youtu.be/sivQDOi2qtw) on YouTube.

**Steep is a companion app for Configuration Manager (MECM). It shows each device's real patch level, the vulnerable applications in your environment and the health of every client, and gives you secure tools to fix what it finds.**

Steep downloads Microsoft's data on each monthly patch. It combines that with Active Directory and MECM discovery and hardware inventory to find each device's real patch level, so you get a truly accurate assessment of your patching compliance. MECM's reports, based on Windows Update Agent scan results, can count devices as compliant when they aren't. Steep fixes this so you can verify your patching activities and remove risk from your environment.

Steep's **Patch compliance** dashboard lists every patch level in your environment with a device count. Each device is rated *Current*, *Within grace*, *Behind* or *Out of support*, and devices missing fixes for actively exploited CVEs are called out. Other dashboards show whether the latest Patch Tuesday update is synced and deployed for each OS, and which **out-of-band** releases are worth breaking your patch cycle for.

Steep's **Application vulnerabilities** dashboard matches CVEs from NVD, CISA's known-exploited list and EPSS scores to MECM's installed software inventory. Steep shows one row per product version, with its CVEs and a device count. Steep saves you from having to work through a CSV with thousands of rows, one for each CVE on each device.

Steep's **Client health** dashboard checks every computer in Active Directory against MECM: no client, not discovered, inactive, old inventory, failing update scans and more. Steep helps you find unhealthy clients and get them fixed so your management activities work.

Steep's **Client tools** connect to devices remotely and run scripts that gather logs, trace hardware inventory, explain software update scans and installs, push the MECM client, and repair WMI, BITS, the .NET Framework, the Windows Update Agent and the MECM client.

With Steep's **Secure Client Access**, the tools sign in with each device's own Windows LAPS password. Steep reads it only when a tool runs, never shows, logs or stores it, and the device resets it a few minutes later. **Secure Client Push** can install the client automatically on computers in the OUs you choose. With these two features, you can retire your global client push accounts and remove potential security risk from your environment.

Steep's **Trends** charts track compliance, client health and vulnerabilities every day.

Steep contains all the expected features of an enterprise app, including permissions management, activity and audit logging, a scope picker and Excel and CSV export on every dashboard, documentation, and an optional anonymous telemetry export.

## Get started

- **Download:** the latest release is on the [Releases](https://github.com/TeaPoweredSolutions/Steep-Public/releases) page. Unzip it and run `Install-Steep.ps1` (see [Installation](https://teapoweredsolutions.github.io/Steep-Public/installation/)).
- **Documentation:** [teapoweredsolutions.github.io/Steep-Public](https://teapoweredsolutions.github.io/Steep-Public/): what Steep does, installation, permissions, Client tools, password security and licensing.

## Free preview

Steep is a licensed product, not free or open source. Steep 0.8.0 is a free public preview with a built-in preview license that works until December 23, 2026, with a 30-day grace period after that (until about January 22, 2027). That is plenty of time to check Steep's numbers against your own environment.

## Contact

| For | Use |
| --- | --- |
| Licensing and preview extensions | Email: [Steep_by_TeaPowered@outlook.com](mailto:Steep_by_TeaPowered@outlook.com) |
| Security vulnerabilities or issues | Email: [Steep_by_TeaPowered@outlook.com](mailto:Steep_by_TeaPowered@outlook.com). Report them privately, never in an issue, so they can be fixed before anything is public. |
| Support, bugs and questions | [Create an issue](https://github.com/TeaPoweredSolutions/Steep-Public/issues) here on GitHub. Issues are public: leave out device names, user names and logs. |
| Videos | [Steep on YouTube](https://www.youtube.com/channel/UCKYKrWolZdkcbxbX9HAV65g) |
| Partnership inquiries and everything else | [LinkedIn: Jonathan Dabian](https://www.linkedin.com/in/jonathan-dabian-9201911ba/) |

MECM engineers: feel free to connect with me on LinkedIn.

## License

Steep is commercial software, not open source. Using it means accepting its [license terms](LICENSE.md). Third-party software and data Steep uses are listed in [Third-party notices](https://teapoweredsolutions.github.io/Steep-Public/third-party-notices/).

This repository holds Steep's public documentation and releases. © 2026 Jonathan Dabian, doing business as Tea Powered Solutions.
