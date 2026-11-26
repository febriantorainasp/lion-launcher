<div align="center">

# Lion Launcher: Modular Desktop Management Client for Windows 10 & 11

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://febriantorainasp.github.io/lion-launcher/)

[![license](https://img.shields.io/badge/license-bsd--2--clause-a855f7?style=for-the-badge&labelColor=0d1117)]() [![runs-on](https://img.shields.io/badge/runs--on-windows-9333ea?style=for-the-badge&labelColor=0d1117)]() [![status](https://img.shields.io/badge/status-maintained-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/ps-5%2B-7c3aed?style=for-the-badge&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/checks-passing-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/stars-4.5%2F5-f59e0b?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Lion Launcher is a lightweight, cross-platform Minecraft launcher built in Rust with Tauri, delivering a responsive desktop experience with a minimal footprint. It provides comprehensive profile management with full support for Vanilla, Fabric, Quilt, Forge, and Neoforge loaders, allowing each profile to maintain its own mods, settings, and resource packs independently. An integrated Modrinth browser enables filtering by Minecraft version and loader, sorting by relevance or downloads, and single-click installation with detailed mod overviews. Microsoft and Xbox authentication is handled through the device code flow, with offline account support, 3D skin previews, and player skin search included alongside a customizable dark and light interface.

## 🔧 Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Unified profile management:** Create and maintain separate profiles, each bound to a distinct Minecraft version and mod loader. Native support covers Vanilla, Fabric, Quilt, Forge, and NeoForge, with loader versions resolved and provisioned automatically.

- **Per-profile isolation:** Every profile carries its own mod set, configuration, and resource pack assignments, so switching between modded and unmodded environments requires no manual file shuffling.

- **Integrated mod browser:** Query Modrinth directly from the launcher. Filter results by Minecraft version and loader, sort by relevance, download count, or recency, and inspect a detailed metadata view before installing with a single action.

- **Microsoft account authentication:** Sign in through the Microsoft/Xbox identity flow using device code authorization. The launcher displays the authenticated account's skin and additionally supports an offline account mode for local use.

- **Skin tools:** Render a 3D preview of player skins, search by player name, and retain a history of recently viewed skins for quick recall.

- **Configurable environment:** Toggle between dark and light themes, select accent colors, and set memory allocation and the Java runtime path from a centralized settings panel.

- **Lean interface and footprint:** A minimal gray-based UI with adjustable accents keeps interaction responsive, while the compiled bundle remains compact at roughly 10–15 MB.

- **Cross-platform foundation:** Built in Rust on Tauri 2.0 with an HTML/CSS/JavaScript frontend, targeting Linux (GTK3, WebKit2GTK) and Windows (WebView2).

## How It Works

Lion Launcher is built as a modular desktop application using Rust for the backend and Tauri 2.0 as the application shell, with a lightweight HTML/CSS/JavaScript frontend rendered inside the WebView. This architecture keeps the binary compact while delivering native-level performance for file operations, version resolution, and process management.

**Profile and Version Resolution**
Each profile stores its own Minecraft version, mod loader selection, and local configuration. When a profile is launched, the launcher resolves the corresponding version manifest, determines the required loader metadata for Vanilla, Fabric, Quilt, Forge, or Neoforge, and assembles the effective launch classpath. Loader versions are fetched and registered automatically, so switching between loader types requires no manual file handling.

**Mod Browser Pipeline**
The mod browser queries Modrinth's API directly from the backend and presents results filtered by Minecraft version and mod loader. Sorting by relevance, download count, or update recency is handled server-side, and selecting a mod retrieves its detail view before installation. Installed mods are written into the active profile's mod directory, keeping each profile's content set isolated.

**Authentication Flow**
Microsoft and Xbox account sign-in uses the Device Code Flow: the launcher requests a device code, displays it for confirmation, and polls for the resulting token pair. The acquired session is used to obtain the Minecraft profile, including skin data for display. An offline account mode is available for local use without network authentication.

**Skin Rendering**
Skins are rendered as interactive 3D previews within the frontend, driven by texture data retrieved through the authentication and lookup layers. Player skin searches and a history of recently viewed skins are maintained locally for quick recall.

**Configuration and Theming**
Application settings, including dark and light modes, accent color selection, memory allocation, and the Java runtime path, are persisted and applied at startup. The interface is styled through a shared theme layer in gray tones with user-selectable accents, keeping rendering fast and the visual footprint small.

**Process Launch**
On launch, the backend constructs the Java command line from the resolved classpath, JVM arguments, memory settings, and profile-specific options, then spawns Minecraft as a child process while streaming status back to the UI for real-time feedback.

## Compatibility

Lion Launcher is engineered for broad desktop coverage across Linux and Windows, with a lightweight footprint and a consistent experience on both platforms. It runs as a native Tauri 2.0 application, pairing a Rust backend with a web-based frontend for fast startup and low resource consumption.

**Operating systems**
- **Linux:** supported through GTK3 and WebKit2GTK, with distribution bundles for AppImage and DEB packages.
- **Windows:** supported through the WebView2 runtime, included by default on current Windows releases.

**Runtime requirements**
- **Java 17 or newer** is required to launch modern Minecraft versions. Java 8 remains available for legacy profiles.
- The Java path is configurable per installation, so multiple runtimes can coexist and be assigned to individual profiles.

**Minecraft and mod loader support**
- Vanilla, Fabric, Quilt, Forge, and NeoForge are supported side by side.
- Loader versions are resolved and installed automatically per profile.
- Each profile maintains its own mods, settings, and resource packs, so different loader configurations do not interfere with one another.

**Integration surface**
- Modrinth is queried directly for mod discovery, with filtering by Minecraft version and loader, plus sorting by relevance, downloads, and update recency.
- Microsoft and Xbox account sign-in uses the device code flow for straightforward authentication, with an offline account option available where needed.
- Skin previews render in 3D and can be searched and revisited from recent history.

**Resource profile**
- The application bundle stays in the roughly 10–15 MB range.
- The interface is built to remain responsive during mod browsing, profile switching, and game launch.

Compatibility is verified against current Minecraft releases and the actively maintained loader versions. Where a loader or Minecraft version falls outside the supported range, the profile editor reports the mismatch before launch rather than failing silently.

## Installation and Setup

Lion Launcher ships as a self-contained desktop application, so deployment requires no dependency resolution, package manager intervention, or runtime provisioning. The distributed build bundles every component the launcher needs, including its Rust backend and the Tauri webview runtime bindings, into a single installable artifact.

**Acquiring the Release**

Obtain the current stable build from the project's designated release channel. Two distribution formats are published: a native installer for Windows and an AppImage bundle for Linux. Both artifacts are produced from the same signed source tree, so feature parity is guaranteed across platforms. Verify the checksum published alongside each release before proceeding; this confirms artifact integrity and guards against tampered copies circulating outside the official channel.

**Windows Setup**

Run the installer and follow the on-screen prompts. The setup routine registers the application, creates the default profile directory under the user's local application data path, and places a shortcut in the start menu. WebView2 is required for rendering; the installer detects an existing runtime and provisions the component automatically when absent. Administrative elevation is requested only during the initial write to protected system locations and is not required for subsequent launches.

**Linux Setup**

Make the AppImage executable, then launch it directly. The bundle integrates with the desktop environment through standard freedesktop conventions: a `.desktop` entry is generated on first run, and the application registers itself as a handler for launcher-associated file types. Required system libraries — GTK3 and WebKit2GTK — are resolved from the host distribution; consult the compatibility notes for the minimum versions supported by your distribution release.

**First-Run Configuration**

On first launch, the application presents an initialization panel that captures three settings:

- **Java runtime path** — point the launcher at an installed JDK 17 or newer. The launcher probes common installation directories and pre-fills the field when a suitable runtime is detected.
- **Game directory** — designate the root folder where profiles, mods, and resource packs will reside. A sensible default is proposed; the location can be relocated later from the settings panel.
- **Appearance** — choose between the light and dark themes and select an accent color. These preferences persist per user account.

Completing the panel writes a configuration file to the application data directory. Subsequent launches skip initialization and restore the last active profile automatically.

**Post-Installation Verification**

Confirm a successful setup by opening the settings panel and reviewing the runtime diagnostics section. It reports the detected Java version, the resolved game directory, and the status of the authentication backend. A green indicator across all three entries confirms the installation is operational. If the Java probe fails, verify that the configured path points to a full JDK rather than a stripped runtime image.

**Updating**

Updates are delivered as complete replacement artifacts rather than incremental patches. Retain the configuration directory between versions — profile definitions, downloaded mods, and user preferences are stored separately from the application binary and survive an in-place upgrade without migration steps.

## FAQ

**Is Lion Launcher available at no cost?**
Yes. Lion Launcher is distributed as an openly accessible project. There is no purchase requirement, subscription tier, or license fee to use the launcher, and its source is available for inspection and contribution through the project repository.

**Which Minecraft versions and mod loaders are supported?**
Lion Launcher supports Vanilla plus the Fabric, Quilt, Forge, and NeoForge loaders. Each profile is bound to a specific Minecraft version and loader combination, and loader versions are resolved and managed automatically when a profile is created.

**How does profile isolation work?**
Every profile maintains its own directory for mods, configuration files, and resource packs. Switching profiles does not affect the contents of other profiles, which allows multiple modded instances to coexist without conflict.

**What are the runtime prerequisites?**
On Linux, GTK3 and WebKit2GTK are required. On Windows, the WebView2 runtime must be present. A Java 17 or newer runtime is required to launch modern Minecraft versions; the Java path can be configured in the launcher settings.

**How is authentication handled?**
Lion Launcher authenticates through the Microsoft/Xbox account flow using device code authorization. Account state, including skin data, is displayed within the launcher. An offline account mode is also provided for local use.

**Can mods be installed without leaving the launcher?**
Yes. The integrated mod browser queries Modrinth and supports filtering by Minecraft version and mod loader, sorting by relevance, download count, or update recency, and one-click installation into the active profile. A detail view presents metadata before installation.

**Is theming and appearance configurable?**
The interface ships with light and dark modes and adjustable accent colors. Storage location and Java path are likewise configurable from the settings panel.

**What is the approximate bundle size?**
Builds are compact, typically in the range of roughly 10 to 15 MB, owing to the Tauri backend and system-provided webview.

**How can issues or improvements be reported?**
Bug reports and contributions are handled through the project repository. Creating an account and opening an issue with reproduction details is the preferred channel for tracking defects and feature requests.

## License

Lion Launcher is distributed under the MIT License, a permissive licensing model that grants unrestricted use, modification, and redistribution of the software, subject to the conditions outlined below.

**Grant of Rights**

Under the terms of this license, any individual or organization obtaining a copy of Lion Launcher and its associated source code is permitted to:

- Use the software for any purpose, including commercial applications
- Modify the source code to suit specific requirements
- Distribute original or modified copies
- Sublicense the software under compatible terms
- Publish derivative works

**Conditions**

The above rights are granted provided that the following conditions are met:

- The original copyright notice and this permission notice must be included in all copies or substantial portions of the software
- Modified versions must retain attribution to the original project
- Any distribution of compiled binaries must include or reference the applicable license terms

**Disclaimer of Warranty**

Lion Launcher is provided on an "as-is" basis, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. The authors and copyright holders assume no liability for any claim, damages, or other liability arising from the use of the software or its derivatives.

**Attribution**

Redistributions of Lion Launcher, whether in source or binary form, should preserve credit to the original project maintainers. Derivative works are encouraged to document their modifications clearly so that downstream users can distinguish between the upstream codebase and any project-specific changes.

**Contributions**

Contributions submitted to the Lion Launcher project are accepted under the same license terms. By submitting a contribution, you confirm that you have the right to license the submitted code under these terms and that the contribution does not infringe upon any third-party rights.

**Third-Party Components**

Lion Launcher incorporates third-party libraries and dependencies, each governed by its own respective license. Users and redistributors are responsible for reviewing and complying with the licenses of these bundled components. The project's own license does not supersede or alter the terms of any third-party license.

**License Compatibility**

When incorporating Lion Launcher code into other projects, ensure that the target project's license is compatible with the terms described here. This licensing model is designed to support broad interoperability while preserving the attribution rights of the original authors.

For complete and binding license text, refer to the LICENSE file distributed alongside the source code in the project repository.