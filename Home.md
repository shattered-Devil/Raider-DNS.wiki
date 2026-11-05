<p align="center">
  <img src="assets/raider_dns_banner.png" alt="Raider DNS — Windows DNS management and network diagnostics" width="100%">
</p>

<h1 align="center">Raider DNS</h1>

<p align="center">
  <strong>Windows DNS management, encrypted DNS controls, resolver diagnostics and managed network engines.</strong>
</p>

<p align="center">
  <a href="https://github.com/shattered-Devil/Raider-DNS">Repository</a> ·
  <a href="https://github.com/shattered-Devil/Raider-DNS/releases">Releases</a> ·
  <a href="https://github.com/shattered-Devil/Raider-DNS/issues">Issues</a>
</p>

> **Project status:** Raider DNS 0.2 beta. This is a beta release intended for careful testing. Windows DNS changes, encrypted resolver behavior, TUN routing, engine shutdown, and installer behavior should be validated on the target Windows system before everyday use.

---

## Contents

- [About Raider DNS](#about-raider-dns)
- [At a glance](#at-a-glance)
- [Interface overview](#interface-overview)
- [DNS modes and traffic scope](#dns-modes-and-traffic-scope)
- [DNS Providers and profiles](#dns-providers-and-profiles)
- [DNSCrypt Proxy](#dnscrypt-proxy)
- [sing-box TUN tunneling](#sing-box-tun-tunneling)
- [Engine Supervisor](#engine-supervisor)
- [Diagnostics and recovery](#diagnostics-and-recovery)
- [Benchmark Lab](#benchmark-lab)
- [DNS Security Center](#dns-security-center)
- [Settings, themes and language](#settings-themes-and-language)
- [Privacy and data handling](#privacy-and-data-handling)
- [Installation](#installation)
- [Run from source](#run-from-source)
- [Build from source](#build-from-source)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)
- [Licensing and notices](#licensing-and-notices)
- [Contributing and support](#contributing-and-support)

## About Raider DNS

Raider DNS is a Windows desktop application built with **Python, PySide6 and Qt Widgets**. It provides a single control surface for Windows adapter DNS configuration, encrypted DNS transports, resolver testing, DNSCrypt Proxy management, and optional full-device traffic routing through sing-box.

The application is designed around a clear separation of responsibilities:

- **DNS configuration** changes the resolver settings used by Windows or a supported browser.
- **DNS encryption** protects DNS requests when the selected transport and resolver are correctly configured.
- **DNSCrypt Proxy** provides a local DNS proxy process with its own upstream resolver and rule configuration.
- **sing-box TUN** can route general device IP traffic according to a user-provided sing-box configuration. It is separate from DNS-only encryption.
- **Diagnostics and recovery** help users inspect connectivity and restore known DNS state without automatically modifying unrelated adapters, routes or drivers.

Raider DNS does not provide a remote proxy service, proxy subscription, or server account. A working sing-box tunnel requires a compatible configuration and a reachable remote outbound endpoint supplied by the user.

## At a glance

| Area | What it provides |
|---|---|
| Windows DNS | Configure standard DNS and supported Windows-native encrypted DNS settings for a selected adapter. |
| Browser DNS | Manage supported browser-native DoH settings separately from system DNS. |
| DNS Providers | Built-in and custom resolvers, favourites, ordering and reusable profiles. |
| DNSCrypt Proxy | Local encrypted DNS proxy integration with managed configuration and optional rules/logging. |
| sing-box TUN | Full-device IP traffic routing using a compatible user-provided JSON profile. |
| Benchmarking | Compare resolver response using DNS queries, TCP/53 and ICMP measurements. |
| Diagnostics | Inspect connectivity, DNS behavior and selected-link status; run supported selective repairs. |
| Engine Supervisor | Observe Raider DNS-managed DNSCrypt and sing-box process state. |
| Localization | English and Persian interface options, including right-to-left layout. |

## Interface overview

The v0.2 navigation is organized into nine pages:

1. **Dashboard** — current connection context, selected DNS mode/provider, profile-match context and managed-engine state.
2. **Connections** — choose a DNS transport, manage DNSCrypt Proxy, and start or stop the sing-box TUN workflow.
3. **DNS Providers** — manage resolver entries and reusable DNS profiles in one place.
4. **DNS Tools** — DNSCrypt tools such as query monitoring and supported rule management.
5. **DNS Security Center** — inspect DNS configuration and security-related resolver state.
6. **Benchmark Lab** — run resolver performance measurements and review results.
7. **Diagnostics** — run connectivity checks and review evidence-based, non-destructive recovery guidance.
8. **Activity Log** — review local application actions and export supported history.
9. **Settings** — configure appearance, language, monitoring, health thresholds, history retention and backups.

### Dashboard

The Dashboard consolidates the former Network Intelligence overview into the main connection page. It is intended to provide at-a-glance status rather than a hardware inventory screen. The v0.2 Dashboard does **not** display adapter/Wi-Fi hardware inventory or a separate Network Recovery panel. Network recovery guidance is presented in Diagnostics when relevant.

### Historical application screenshots

The available genuine screenshots below are from **v0.1.7**. They are included as historical interface references, not as exact screenshots of the redesigned v0.2 pages. Replace these two images with current v0.2 captures when available.

**Dashboard — historical v0.1.7 reference**

![Raider DNS Dashboard historical screenshot](assets/screenshots/dashboard-legacy-v0.1.7.png)

**Connections — historical v0.1.7 reference**

![Raider DNS Connections historical screenshot](assets/screenshots/connections-legacy-v0.1.7.png)

## DNS modes and traffic scope

The available modes have different scopes. Selecting an encrypted DNS mode does not automatically tunnel all application traffic.

| Mode | Scope | What it does | Important distinction |
|---|---|---|---|
| Standard DNS | Selected Windows adapter | Sets the configured DNS resolver addresses. | Standard DNS does not encrypt DNS transport. |
| Windows DNS-over-HTTPS (DoH) | Windows DNS Client / selected adapter | Uses supported Windows-native DoH registration and configuration. | Registration and active adapter configuration are separate states and must be verified. |
| Windows DNS-over-TLS (DoT) | Windows DNS Client / selected adapter | Uses supported Windows DNS Client encrypted DNS configuration. | Availability depends on Windows build and resolver compatibility. |
| Browser DoH | Supported browser | Configures browser-specific secure DNS behavior. | It may bypass the system DNS path and does not affect every application. |
| DNSCrypt Proxy | Local DNS listener | Sends DNS requests through the local DNSCrypt Proxy engine to its configured upstream resolver. | Only queries sent to the local proxy receive this treatment. |
| sing-box TUN | Device IP traffic described by the sing-box profile | Creates a TUN-based traffic path according to the supplied inbound, DNS and outbound rules. | Requires a valid profile and reachable remote proxy endpoint; DNS behavior depends on that profile. |

**DNS encryption is not the same as a full-device tunnel.** DoH, DoT and DNSCrypt protect DNS requests. sing-box TUN can route general IP traffic, but only according to the active sing-box configuration.

## DNS Providers and profiles

The DNS Providers page combines the resolver catalogue and reusable DNS profiles.

### Resolver catalogue

Depending on the provider entry and current application configuration, users can:

- Select built-in DNS providers.
- Add and manage custom provider entries.
- Mark providers as favourites.
- Reorder provider cards.
- Search and select a resolver for a supported DNS mode.

A provider being selected in the interface does not by itself prove that Windows is already using it. Apply the desired configuration and verify the resulting adapter state.

### Reusable DNS profiles

The unified page retains profile workflows such as creating, applying, deleting, importing and exporting saved DNS profiles. Profile data is stored locally by the application.

### Automatic network profiles

Automatic matching is deliberately conservative:

- Matching uses exact saved SSID and/or adapter identity, not fuzzy name matching.
- Automatic application is opt-in and disabled by default.
- Automatic apply is limited to Standard DNS and Windows-native DoH in this release.
- Applying Windows DNS configuration requires the appropriate elevation.
- Saved DoT and DNSCrypt profiles can be retained for manual use; they are not automatically applied by this matching workflow.

## DNSCrypt Proxy

Raider DNS manages the official `dnscrypt-proxy` executable as a separate local process. The engine handles the DNSCrypt protocol and upstream resolver communication; Raider DNS does not implement a replacement DNSCrypt protocol stack.

### How the local DNS path works

```text
Application / Windows DNS Client
             |
             v
       Local DNS listener
        127.0.0.1 / ::1
             |
             v
      dnscrypt-proxy.exe
             |
             v
   Configured encrypted resolver
```

### Management capabilities

The v0.2 application includes managed DNSCrypt configuration and supported DNS tools such as:

- Starting and stopping the local proxy through the application.
- Managing supported configuration and resolver behavior.
- Supported allow/block rules and forwarding rules.
- Split DNS forwarding for matching domains.
- Supported resolver selection/load-balancing settings.
- Optional query-log monitoring through the local DNSCrypt log.

The exact available rule types and reload behavior depend on the installed DNSCrypt Proxy version and the generated configuration. Main configuration changes may require an engine restart; only supported rule-file changes can be hot-reloaded.

### DNS safety requirement

Before Windows adapter DNS is left pointing at the local loopback proxy, Raider DNS checks that the local DNSCrypt service responds successfully. When stopping DNSCrypt, the application must account for adapters that may still depend on loopback DNS. Do not manually delete the engine or its files while an adapter is still configured to use it.

## sing-box TUN tunneling

Raider DNS integrates the official sing-box command-line engine as a separately managed process. The user does not browse for an arbitrary EXE in the Connections interface: the application discovers the bundled/installed engine in its expected installation location.

### Engine location

The installed engine is expected at:

```text
<Raider DNS installation directory>\engines\sing-box\sing-box.exe
```

Keep the complete official Windows CLI package together, including companion DLLs and the upstream license file. The application does not search the Windows `PATH` or arbitrary folders for a different sing-box executable.

### User configuration

The default per-user profile directory is:

```text
%APPDATA%\RaiderDNS\sing-box\
```

A sing-box TUN profile is user-provided. It must match the installed sing-box version and provide a valid TUN inbound, routing behavior, DNS configuration and a working outbound proxy. Raider DNS validates the configuration with the bundled sing-box CLI before trying to start it and rejects profiles that explicitly disable TUN DNS handling.

On sing-box versions where TUN automatic routing enables DNS hijacking by default, that default still does not replace the need to define a working DNS resolver and appropriate routing rules. Do not assume a running process proves that all traffic or DNS is routed correctly.

### What Raider DNS does not provide

- It does not provide a remote proxy server or subscription.
- It does not create credentials or invent a working outbound profile.
- It does not guarantee that every application uses the tunnel solely because the process is running.
- It does not automatically delete unknown adapters, default routes or driver devices during recovery.

## Engine Supervisor

The Engine Supervisor observes the process state of Raider DNS-managed DNSCrypt Proxy and sing-box engines.

Its responsibilities include:

- Tracking whether a managed process is running.
- Distinguishing deliberate stops from unexpected process exits.
- Reporting unexpected exits without treating process existence as proof of network health.
- Using bounded polling and deduplicated failure notifications.

The supervisor does **not** automatically restart a failed engine, force-kill a process, or rewrite Windows routes. DNSCrypt response checks and sing-box tunnel/route validation belong to their respective workflows.

## Diagnostics and recovery

Diagnostics provides connectivity and DNS checks for the selected network context, presents results, and offers supported selective repair actions.

The integrated recovery guidance is advisory and non-destructive. It does not automatically:

- Reset or disable network adapters.
- Reinstall or remove network drivers.
- Delete unknown routes or virtual adapters.
- Terminate unrelated VPN or networking processes.

The separate Network Recovery page and visible adapter/Wi-Fi inventory panels were removed in v0.2. Only bounded, coarse local diagnostic history is retained for relevant guidance; older saved data is sanitized when loaded.

## Benchmark Lab

The resolver tools measure different parts of a network path. Results should not be treated as interchangeable:

- **DNS query latency** measures a DNS request/response to the selected resolver.
- **TCP/53 connection time** measures establishing a TCP connection to the resolver on port 53; it is not the same as a completed DNS query.
- **ICMP latency** measures network round-trip response where ICMP is permitted; some networks block or deprioritize it.

The advanced benchmark workflow compares repeated same-name DNS queries with unique-name queries and reports multiple sample statistics. DoH/DoT should not be assumed to have the same benchmark coverage as the UDP DNS test modes unless the current application explicitly reports that mode.

Benchmark values depend on the active network, resolver location, cache state, test type, system load and routing. Repeat tests under comparable conditions before drawing conclusions.

## DNS Security Center

The DNS Security Center is intended to inspect the current DNS configuration and relevant resolver/security state. A successful configuration command is not proof that DNS resolution or HTTPS connectivity works; read-back and reachability checks are separate concerns.

Optional external DNS leak testing contacts a third-party test service. That service may observe the public IP address and recursive resolvers used during the test. Review the test description before running it.

## Settings, themes and language

Settings include application preferences and local maintenance controls, including:

- Light and dark appearance families and additional themes.
- Theme-aware on/off preference switches.
- English and Persian language selection; Persian enables right-to-left layout.
- Fixed tooltip delay of 750 ms; there is no user-facing tooltip-delay setting.
- Engine Supervisor enablement and polling interval.
- Network-change monitoring interval.
- DNS health thresholds.
- Local activity-history retention limit (100–5,000 entries).
- Settings backup/export and restore/import controls.

Provider labels, IP addresses, hostnames and user-entered data are not translated. Some Windows, third-party engine or runtime messages may remain in English.

## Privacy and data handling

Raider DNS is designed to keep its application configuration and diagnostic history local by default. Users should still understand what specific features may record or transmit:

- **Automatic network matching** may read the currently connected SSID and adapter identity for exact local profile matching. These identifiers are not displayed in the Dashboard profile list.
- **Recovery history** is bounded and stores coarse link/diagnostic state rather than raw adapter names, SSIDs, gateway addresses or raw diagnostic details.
- **DNSCrypt query logging** is opt-in. Query logs can contain queried domain names, resolver information and client addresses. Keep logging disabled unless it is needed, and protect or delete log files appropriately.
- **External leak tests** contact a third-party service and can expose public network metadata to that service.
- **Diagnostic exports** may contain network details. Review and redact exports before posting them publicly.

The project does not claim that DNS encryption alone anonymizes browsing or hides all device traffic.

## Installation

The Windows installer can install the Raider DNS application and provide separate installer components for DNSCrypt Proxy and sing-box TUN Engine. The project installer configuration may preselect both engine components; whether a user can deselect them depends on the component flags in the exact installer build.

The engines are **not automatically activated just because they are installed**. Users explicitly start and configure the applicable engine inside Raider DNS.

### Before installing

- Use a supported 64-bit Windows system.
- Obtain the installer from the project's official [Releases](https://github.com/shattered-Devil/Raider-DNS/releases) page.
- Verify the downloaded installer with the published SHA-256 checksum when one is provided.
- Read the installation notes and third-party notices.
- Keep a recovery path available before changing system DNS.

### Uninstallation warning

The uninstaller does not silently rewrite Windows adapter DNS settings. Before uninstalling, open Raider DNS, restore the previous DNS settings where applicable, stop DNSCrypt Proxy only after confirming that no adapter depends on loopback DNS, and stop any active sing-box TUN tunnel. Removing an engine while Windows still depends on it can interrupt connectivity.

## Run from source

### Requirements

- Windows 10/11 x64 for system DNS operations; Windows 11 is the recommended target.
- Python 3.11 or newer for development/build workflows.
- PySide6 (`requirements.txt`).
- Internet access if installer preparation needs to download the pinned DNSCrypt Proxy archive.
- Inno Setup 6 or newer to compile Windows installers.

### Setup

Open a terminal in the source project directory:

```powershell
python -m pip install -r requirements.txt
python .\main.py
```

Run tests:

```powershell
python -m compileall -q main.py raider_dns tests
python -m unittest discover -s tests -v
```

Live adapter DNS changes and TUN tests should be performed only on a test machine or a disposable VM with a recovery plan.

## Build from source

### Build the single-file application EXE

Install the project requirements and PyInstaller:

```powershell
python -m pip install -r requirements.txt
python -m pip install --upgrade "PyInstaller>=6.22,<7"
python -m pip check
```

From the project root, build the application:

```powershell
python -m PyInstaller `
    --noconfirm `
    --clean `
    --onefile `
    --windowed `
    --name "Raider DNS" `
    --icon "assets\app_icon.ico" `
    --version-file "installer\version_info.txt" `
    --add-data "assets;assets" `
    --add-data "COPYRIGHT_AND_THIRD_PARTY_NOTICES.txt;licenses" `
    --distpath "release" `
    --workpath "build\pyinstaller-onefile" `
    --specpath "build\spec-onefile" `
    main.py
```

Copy the legal notice files beside the resulting EXE when distributing it:

```powershell
Copy-Item "COPYRIGHT_AND_THIRD_PARTY_NOTICES.txt" "release\" -Force
Copy-Item "LICENSE_STATUS.md" "release\" -Force
Copy-Item "THIRD_PARTY_NOTICES.md" "release\" -Force
```

The application version resource uses a numeric Windows version while the user-facing release label can include `beta`. The EXE build alone does **not** install the external DNSCrypt and sing-box engines.

### Build the Windows installer

For the one-file application installer, first stage the complete official sing-box Windows CLI package in `engines\sing-box\`, preserving its companion files and upstream license. Then run the project's build scripts:

```powershell
.\build_onefile_exe.bat
.\build_onefile_installer.bat
```

The DNSCrypt preparation step downloads and verifies the pinned DNSCrypt Proxy archive. The sing-box package is staged from the local `engines\sing-box\` directory. The installer compiles the application and the selected engine components into the setup package.

The alternative `build_installer.bat` builds the onedir application layout; use the installer script that matches the PyInstaller output layout. Do not compile an onedir `.iss` file against a one-file output (or vice versa), because the source paths will not match.

The application copyright notice is:

```text
Copyright © 2026 Nima Zahedi GitHub: Shattered-Devil
```

Keep all required third-party notices and upstream license texts with redistributed engines.

## Troubleshooting

### Windows DNS stopped resolving after changing modes

1. Open Raider DNS and use **Restore Previous DNS Settings** if available.
2. Check the selected adapter and its effective DNS configuration.
3. Run Diagnostics and review the reported checks.
4. Do not assume **Restore automatic DNS** is identical to restoring the exact previous manual configuration.
5. Do not uninstall or remove DNSCrypt while an adapter may still point to `127.0.0.1` or `::1`.

### DNSCrypt Proxy will not start

- Confirm the engine component is installed.
- Review the local DNSCrypt log and the activity/diagnostic message.
- Check whether the configured local port is already in use.
- Confirm the generated configuration is valid for the installed engine version.
- Do not leave adapter DNS pointed at loopback unless the local proxy has passed its response check.

### sing-box is not discovered

- Confirm `sing-box.exe` exists at `<installation directory>\engines\sing-box\sing-box.exe`.
- Preserve required companion DLLs and the upstream license file.
- Do not rely on PATH or an arbitrary alternate EXE location; frozen builds intentionally restrict discovery to the app's expected locations.

### sing-box configuration is rejected

- Confirm the JSON profile matches the installed sing-box version.
- Run the built-in validation and review the exact `sing-box check` error.
- Confirm the TUN inbound, route, DNS resolver and outbound are coherent.
- Confirm the remote outbound endpoint is reachable and the necessary credentials are valid.
- A syntactically valid config does not prove that a remote connection or DNS route works.

### Tunnel will not stop cleanly

- Use the Stop Tunnel action and wait for the controller's result.
- Do not force-kill sing-box or manually delete virtual adapters/routes while the process may still own them.
- If Raider DNS reports that shutdown cannot be confirmed, keep the application open and follow its diagnostic guidance. Inspect the exact managed session before taking recovery action.

### Installer reports missing source files

Check that the installer variant matches the PyInstaller output. A one-file installer expects `release\Raider DNS.exe`; an onedir installer expects the `dist\Raider DNS\` directory. Also confirm that DNSCrypt and sing-box staging folders exist before compiling the installer.

## Known limitations

- Raider DNS 0.2 is a beta release; live Windows behavior must be validated on supported hardware and Windows builds.
- Windows-native DoH/DoT support depends on Windows version, resolver support and accepted DNS Client configuration.
- Browser-native DoH only affects supported browsers and can bypass system DNS controls.
- Split DNS and DNSCrypt filtering affect queries routed through the local DNSCrypt proxy; they do not automatically govern browser DoH or unrelated DNS paths.
- Automatic network-profile application is limited to Standard DNS and Windows-native DoH in this release.
- sing-box requires a user-provided compatible JSON profile and remote outbound endpoint; Raider DNS does not supply proxy service credentials or servers.
- A running engine process does not prove DNS reachability, successful remote proxy authentication, leak-free routing or coverage of every application.
- Unexpected engine exits are reported; the supervisor does not automatically restart or force-kill engines.
- UI rendering, RTL localization, installer behavior, CPU/RAM use and network recovery should be verified on the user's Windows system.

## Licensing and notices

**Application copyright:**

```text
Copyright © 2026 Nima Zahedi GitHub: Shattered-Devil
```

Raider DNS uses third-party software, including PySide6/Qt and external DNS/traffic engines. Each dependency retains its own license and notices. Consult the repository's `LICENSE_STATUS.md` and `THIRD_PARTY_NOTICES.md` before redistributing the application or its installer.

The sing-box distribution includes an upstream license and additional upstream terms. Keep the complete license and required companion files with the redistributed package, and review the upstream redistribution and naming requirements. Raider DNS is an independent project and is not endorsed by the sing-box project.

## Contributing and support

- Report reproducible defects through [GitHub Issues](https://github.com/shattered-Devil/Raider-DNS/issues).
- Include the Raider DNS version, Windows build, Python version (for source runs), exact steps to reproduce, and relevant redacted logs.
- Never publish proxy credentials, subscription links, private sing-box profiles, full DNS query logs or unredacted network diagnostics in public issues.
- Review `CONTRIBUTING.md` and `SECURITY.md` in the main repository before submitting changes or security reports.

---

<p align="center">
  <strong>Raider DNS</strong><br>
  Copyright © 2026 Nima Zahedi GitHub: Shattered-Devil
</p>

