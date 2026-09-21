# SKYNET

**Router firewall & security enhancements for Asuswrt-Merlin**

Control what connects. See what gets blocked.

[Project home](https://github.com/Adamm00/IPSet_ASUS) · [User guide](https://github.com/Adamm00/IPSet_ASUS/tree/master/docs) · [Screenshots](https://github.com/Adamm00/IPSet_ASUS#explore-the-interface) · [Community support](https://www.snbforums.com/threads/skynet-v8-router-firewall-security-enhancements.96167/)

Skynet v9 combines IPv4 blocking, managed threat feeds and traffic visibility with an integrated WebUI and a full SSH interface. Open **Firewall → Skynet** on your router, or run `firewall` over SSH.

[![Skynet dashboard with illustrative demo data](https://raw.githubusercontent.com/Adamm00/IPSet_ASUS/master/assets/screenshots/overview.png)](https://github.com/Adamm00/IPSet_ASUS#explore-the-interface)

*Screenshots use fictional statistics, addresses and devices.*

## Start here

| Guide | What you will find |
| --- | --- |
| **[Getting started](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/getting-started.md)** | Requirements, installation, updating from v8 and your first visit. |
| **[Using the WebUI](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/webui.md)** | A tour of each tab, with steps for rules, feeds, history, IoT and backups. |
| **[Command reference](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/user-guide.md)** | All CLI commands and detailed operating notes. |
| **[Troubleshooting](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md)** | Common symptoms, diagnostics and reporting a problem. |

The user guide is maintained alongside the source code so documentation changes can be reviewed with each release. This wiki is the starting point for those guides.

## Updating Skynet

Existing users can update directly:

```sh
firewall update
```

Upgrades from public v8 releases preserve supported settings and saved policy. For a fresh installation, follow [Getting started](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/getting-started.md#install-or-update).

## Common Issues

| What you are seeing | Where to start |
| --- | --- |
| A website or application is blocked | [Find the destination and matching rule](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#a-website-or-application-is-blocked) |
| The WebUI is missing | [Check WebUI integration](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#skynet-is-missing-from-the-webui) |
| Charts are empty or stale | [Check logging and refresh statistics](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#charts-are-empty-or-stale) |
| History is empty or unavailable | [Check filters, collection and retention](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#history-is-empty-or-unavailable) |
| A command is busy or locked | [Let the active operation finish](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#a-command-reports-a-lock-or-busy-state) |
| A feed or country update fails | [Inspect source health](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#a-feed-or-country-update-fails) |
| Time-dependent features are pending | [Check router time](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#router-time-is-not-synchronized) |
| Storage or integrity checks fail | [Storage and integrity](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#storage-and-integrity) |

## Help and feedback

Run `firewall debug info` when investigating a problem. Include your router model, firmware and Skynet versions, the steps taken and relevant diagnostic output. Review logs and screenshots for private information before posting.

[Ask the community](https://www.snbforums.com/threads/skynet-v8-router-firewall-security-enhancements.96167/) · [Report a bug](https://github.com/Adamm00/IPSet_ASUS/issues) · [Support development](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=BPN4LTRZKDTML)

<details>
<summary>Following a link from older documentation?</summary>

These headings preserve links from previous versions of this wiki. Use the current guides for v9 behaviour.

### Lock File Detected

Let the active operation finish; do not remove an active lock. [Current guidance](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#a-command-reports-a-lock-or-busy-state).

### Application.exe or Website.com Is Blocked

Investigate recorded outbound destinations before adding an allowance. Whitelists apply to all clients. [Current guidance](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#a-website-or-application-is-blocked).

### Diversion Plus Content Failed

This message belongs to older Skynet documentation. For current source failures, use [threat-feed troubleshooting](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#a-feed-or-country-update-fails). Include the exact message and installed version if it persists.

### NTP Failed To Start

In v9, permanent protection can remain available while time-dependent features wait for synchronization. [Current clock behaviour](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#router-time-is-not-synchronized).

### IPSet Version Not Supported

Skynet supports IPSet 6 and 7 on supported Asuswrt-Merlin firmware. [Current requirements](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/getting-started.md#what-you-need).

### IPSet Extensions Not Enabled

Historical firmware minimums are not a current compatibility guarantee. [IPSet support and diagnostics](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#ipset-support-or-extensions).

### Problem With USB Install Location

Check that the expected partition is mounted, writable and has free space. [Storage guidance](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#usb-location-is-missing-or-not-writable).

### Conflicting Script Detected

Capture the exact message and review other firewall scripts or add-ons. [Integrity diagnostics](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#firewall-rule-integrity).

### Internet Connectivity Error

Check source reachability, DNS and router time. [Source troubleshooting](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#a-feed-or-country-update-fails).

### List Content Error Detected

Threat feeds need usable IPv4 addresses or CIDRs, not HTML pages or domain-only lists. [Source troubleshooting](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#a-feed-or-country-update-fails).

### Rule Integrity Violation

Inspect diagnostics and recent firewall changes. [Current reconciliation behaviour](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#firewall-rule-integrity).

### /jffs/scripts/firewall: line 1: arithmetic syntax error

Capture the error and inspect storage health before changing files. [Configuration and script errors](https://github.com/Adamm00/IPSet_ASUS/blob/master/docs/troubleshooting.md#configuration-or-script-errors).

</details>
