# Dynamics 365 Contact Center — Screen-Lock Presence Guard

[![License: MIT](https://img.shields.io/badge/License-MIT-0f766e.svg)](./LICENSE)
[![Microsoft Edge](https://img.shields.io/badge/Microsoft%20Edge-145%2B-0078D7?logo=microsoftedge&logoColor=white)](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/idledetectionallowedforurls)
[![Power Platform PCF](https://img.shields.io/badge/Power%20Platform-PCF%20%2B%20Web%20Resource-742774)](./src/pcf)
[![Live Simulator](https://img.shields.io/badge/Live%20Demo-State%20Machine%20Testbench-b11f4b)](https://adekola.github.io/d365-cc-screenlock-presence/)

> **Browser-native OS screen-lock presence automation for Dynamics 365 Contact Center & Customer Service (Copilot Service workspace) — zero desktop tray agent, zero Supervisor privileges required.**
>
> **Try the Interactive `Win+L` State-Machine Testbench:** **[https://adekola.github.io/d365-cc-screenlock-presence/](https://adekola.github.io/d365-cc-screenlock-presence/)** *(open in Edge or Chrome on Windows)*

> [!CAUTION]
> **Do NOT import this solution directly into a Production environment.**
> Always import the **Unmanaged Solution (`ScreenLockPresenceGuard_1_0_0_0_unmanaged.zip`) into an isolated DEV / Sandbox environment first**. Inspect the source code, validate all routing, voice, break, browser-policy, and VDI scenarios end-to-end in DEV and UAT, and promote to higher environments **only through your organization's standard ALM pipeline** after full sign-off.

![Before and After in Copilot Service workspace](./assets/before-after-overview.svg)

---

## Why This Exists: Eliminating the "20–30 Second RONA Tax"

Enterprise security training gives every service representative automatic muscle memory to press **`Win+L`** whenever they step away from their desk—yet representatives routinely forget to switch their **Dynamics 365 Contact Center** presence from **Available** to **Away** first.

Out of the box:
1. **Missed Notifications (`Inactive`) fires too late:** Unified Routing still pushes the call or chat first, burning **20–30 seconds of customer ring/wait time** per attempt, inflating RONA (Redirect on No Answer) metrics, and leaving the representative stuck in `Inactive` until manually reset.
2. **Teams Presence Sync intentionally ignores `Away`:** First-party Teams Presence Sync only synchronizes `Busy / In a Call` and `Busy / In a Conference Call` (`Busy DND in Teams Call`).
3. **Desktop Companion App is voice/recording-only:** It handles WebRTC audio continuity and screen recording uploads, not OS session-lock presence transitions.

### How This Accelerator Solves It Purely in the Browser

Modern Chromium browsers (**Microsoft Edge ≥ 145** / Chrome) expose the W3C **`IdleDetector` API**, whose `screenState` property emits `"locked"` and `"unlocked"` immediately upon OS screen lock/unlock—and can be pre-authorized silently via standard Microsoft Edge Enterprise Policy (`IdleDetectionAllowedForUrls`).

Paired with Microsoft's publicly documented **`Microsoft.CCaaS.StandaloneSDK.presence`** (Public Preview) and **`Microsoft.CIFramework`** (GA) client APIs—plus standard Dataverse reads on `msdyn_presence`, `msdyn_agentstatus`, and `msdyn_ocliveworkitem`—this solution pauses inbound routing the instant a workstation locks and restores the representative's previous presence after a configurable headset-readiness buffer on unlock.

---

## Six Built-In Contact Center Safety Guardrails

Naive "set Away on lock, set Available on unlock" scripts break real contact center operations. This solution enforces six deterministic guardrails:

![Technical Architecture](./assets/architecture.svg)

| # | Guardrail | Operational Problem Prevented |
|---|---|---|
| **G1** | **Active Voice Call Protection** | Representatives often lock screens during long calls or ACW. Queries live `msdyn_ocliveworkitems` (`msdyn_channel = 192370000`) and skips the transition whenever an active voice call exists. |
| **G2** | **Manual Break & Lunch Preservation** | Only transitions from `Available` (and optionally `Busy` async chat). If an agent manually selected `Appear away` or `Do not disturb` before locking for lunch, unlocking **never** flips them back to `Available`. |
| **G3** | **`BroadcastChannel` Multi-Tab Leader Lock** | Elects a single primary browser tab per `orgId + userId` so accidental duplicate workspace tabs never fire conflicting `setPresence` calls. |
| **G4** | **Crash-Safe Snapshot with 4-Hour Shift TTL** | Persists the pre-lock presence snapshot in `localStorage` with a 4-hour expiration so brief tab reloads survive while stale snapshots never leak into the next day's shift. |
| **G5** | **Mid-Lock Supervisor Override Respect** | Re-verifies live presence via `StandaloneSDK.presence.getPresence()` / `CIFramework.getPresence()` before restoring; if a supervisor changed the agent's status while locked, auto-restore aborts cleanly. |
| **G6** | **Headset-Readiness Unlock Grace Toast** | Displays a non-blocking countdown banner (*default 10s*) on unlock with **Resume Now** and **Stay Away** actions so calls don't ring before the headset is back on. |

---

## Repository Contents

```text
d365-cc-screenlock-presence/
├── solutions/
│   └── ScreenLockPresenceGuard_1_0_0_0_unmanaged.zip   # Import into DEV / Sandbox first, then promote via your ALM
├── policies/
│   ├── intune-settings-catalog.json                    # Ready-to-import Intune Settings Catalog policy
│   ├── Apply-EdgeScreenLockPolicies.ps1                # Idempotent PowerShell GPO/Registry helper
│   └── windows-edge-policies.reg                       # Registry template for lab validation
├── src/
│   ├── pcf/                                            # TypeScript PCF Global Productivity Tool source
│   └── webresource/ccg_screenlock_guard.html           # Standalone HTML Web Resource alternative
├── docs/index.html                                     # Interactive Win+L Testbench & State Simulator
└── scripts/pack-solutions.py                           # Reproducible Dataverse solution packager
```

---

## 5-Minute Deployment Guide

### Step 1: Apply Microsoft Edge Prerequisites

Deploy the two URL policies for `https://[*.]dynamics.com` via **Microsoft Intune** (`policies/intune-settings-catalog.json`), **Group Policy** (`MSEdge.admx`), or PowerShell (`policies/Apply-EdgeScreenLockPolicies.ps1`):

| Edge Policy | Minimum Version | Purpose |
|---|---|---|
| **`IdleDetectionAllowedForUrls`** | Edge ≥ 145 | Pre-grants `IdleDetector` permission silently with **zero** user prompts or clicks. |
| **`SleepingTabsBlockedForUrls`** | Edge ≥ 88 | Prevents Edge from freezing the background workspace tab while locked (which would otherwise disconnect SignalR after 2.5 minutes). |

> **Tip:** Both policies support *Dynamic Policy Refresh*—visit `edge://policy` and click **Reload policies** to activate without restarting Edge.

### Step 2: Create the Custom Presence Status (Recommended)

1. Open **Copilot Service admin center** → **Support experience** → **Productivity** → **Custom Presence** → **Manage** → **+ New**:
   - **Name:** `Away - Workstation Locked`
   - **Presence text:** `Away - Workstation Locked`
   - **Base status:** `Away`
2. Click **Save**. *(If skipped, the control automatically falls back to out-of-the-box `Appear away`.)*

### Step 3: Import the Unmanaged Solution into DEV / Sandbox First

> [!WARNING]
> **Never import community solutions directly into Production.** Start in **DEV**, validate thoroughly across your channels, security roles, Edge policies, and VDI setup, and export/promote your own signed-off managed package to UAT and Production via your standard ALM pipeline.

1. In **[make.powerapps.com](https://make.powerapps.com)**, switch to your **DEV / Sandbox** Contact Center environment → **Solutions** → **Import solution**, and upload:
   - **`solutions/ScreenLockPresenceGuard_1_0_0_0_unmanaged.zip`** *(recommended starting point so your team owns and inspects every component before promoting via ALM)*.
2. Configure the optional **Environment Variables** during import (or anytime via your solution):
   - **`Screen-Lock Target Presence Text`** (`ccg_ScreenLockTargetPresence`) — default: `Away - Workstation Locked`
   - **`Screen-Lock Unlock Grace Seconds`** (`ccg_ScreenLockUnlockGraceSeconds`) — default: `10`
   - **`Screen-Lock Allow Async Chat Transition`** (`ccg_ScreenLockAllowAsyncChat`) — default: `false`

### Step 4: Enable in Copilot Service Workspace

Choose **Option A (PCF Global Productivity Tool — Recommended)** or **Option B (HTML Web Resource)**:

#### Option A: Native Global Productivity Pane Tool (Zero Dashboard Edits)
1. Open **Copilot Service admin center** → **Support experience** → **Productivity** → **Productivity tools** → **Manage** → **+ New**:
   - **Name:** `Screen-Lock Presence Guard`
   - **Unique Name:** `ccg_screenlock_guard`
   - **Type:** `Control`
   - **Control Name:** `ccg_ContactCenter.ScreenLockPresenceGuard`
   - **Global:** `Yes` *(ensures the control loads automatically on the Home session and persists across all sessions)*
2. Go to **Workspaces** → **Experience profiles** → open your representative profile → **Productivity pane** → toggle **Screen-Lock Presence Guard** **On** and **Save**.
3. Ensure representatives have the standard **Productivity tools user** role.

#### Option B: Standalone HTML Web Resource (`ccg_screenlock_guard.html`)
Add the included `ccg_screenlock_guard.html` Web Resource to your representatives' default **Home Dashboard** (2 rows, no border) or **Copilot Service workspace** navigation in App Designer. It registers the same `window.top` singleton for the entire shift. *(Note: avoid publishing via "Publish all customizations" in large Omnichannel orgs; publish only the changed component to avoid gateway timeouts.)*

---

## Security, Privacy & Supportability Disclaimers

### Security & Employee-Privacy Governance
- **Least-Privilege Execution & Zero Egress:** Runs entirely inside the signed-in representative's existing Dataverse session cookie using standard **Omnichannel Agent** permissions. An agent can only read/update *their own* presence (no Supervisor privileges, Service Principals, or stored secrets are used), and PCF `external-service-usage` is disabled (`false`) with zero external network calls.
- **Scope Edge Policies to Your Exact Org Origin:** While `https://[*.]dynamics.com` is convenient for sandbox testing, production deployments should scope `IdleDetectionAllowedForUrls` and `SleepingTabsBlockedForUrls` to your exact Contact Center environment origin (for example, `https://contoso-cc.crm4.dynamics.com`). Cross-origin iframes remain blocked automatically by W3C `Permissions-Policy: 'self'`.
- **Works Council (*Betriebsrat*) / Employee Privacy Alignment:** Creating a dedicated `Away - Workstation Locked` custom presence surfaces workstation-lock duration as a distinct bucket in historical analytics. In jurisdictions where employee-monitoring policies or Works Councils restrict tracking workstation-lock time separately, set the `ccg_ScreenLockTargetPresence` Environment Variable to standard **`Appear away`** so routing still pauses on lock without creating a separate reporting category.

### Microsoft Supportability Boundaries
This project is an **independent, community-maintained open-source accelerator**—not an official Microsoft product or supported Dynamics 365 feature. Before deploying in production, review the platform boundaries below:

| Surface / API | Supportability Status | Operational Note |
|---|---|---|
| **Edge `IdleDetector` + GPOs** | **Supported in Chromium** (Edge ≥ 145, Chrome ≥ 94) | Not implemented in Firefox or Safari; standardize representatives on Microsoft Edge or Google Chrome. |
| **`Microsoft.CIFramework.getPresence` / `setPresence`** | **GA · Publicly Documented** | Documented on [Microsoft Learn (CIF v2 Presence APIs)](https://learn.microsoft.com/en-us/dynamics365/channel-integration-framework/v2/develop/reference/microsoft-ciframework-v2#presence-apis). |
| **`Microsoft.CCaaS.StandaloneSDK.presence`** | **Public Preview · Publicly Documented** | Documented in Microsoft's public [dynamics-365-contact-center SDK repo](https://github.com/microsoft/dynamics-365-contact-center/blob/main/documentation/CCaaS%20SDK%20APIs/classes/PresenceModule.md). Preview features carry standard preview terms—validate across release waves. |
| **`msdyn_presence`, `msdyn_agentstatus`, `msdyn_ocliveworkitem`** | **GA · Publicly Documented** | Standard Dataverse Omnichannel entities read via OData (`GET`) for catalog lookup and active voice-call guardrails. |
| **`window.top` Singleton & Unlock Toast** | **Client Extension Pattern** | Following the same `window.top` event-registration pattern shown in Microsoft's `StandaloneSDKExample`, the control binds one listener on `window.top` to survive multisession switches. Always disable custom extensions when isolating unrelated platform support cases. |
| **Virtual Desktops (Citrix / AVD / W365)** | **OS-Boundary Dependent** | `IdleDetector` observes the OS where `msedge.exe` runs. If Edge runs inside a remote VDI session, locking *only* the local thin client won't trigger `screenState = "locked"` unless VDI policy locks/disconnects the remote session on local lock. |

---

## Building from Source

```bash
cd src/pcf
npm install
npm run build
cd ../..
python scripts/pack-solutions.py
```

---

## License & Personal Disclaimer

Released under the [MIT License](./LICENSE) by [Adekola Adebayo](https://github.com/adekola).

This project is an independent, community-authored architectural accelerator shared in a personal capacity—it is **not** an official Microsoft product, is not affiliated with or endorsed by Microsoft Corporation, and carries no Microsoft Support warranty. Always validate in a non-production sandbox prior to production rollout, and disable custom extensions before raising Microsoft Support cases to isolate platform vs. customization behavior.
