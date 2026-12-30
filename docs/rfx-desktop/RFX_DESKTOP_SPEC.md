# RFX Desktop Specification

## Status

**PROPOSED — NOT IMPLEMENTED.** This document is a design draft for Rafael's review. It does not describe working RFX features. The LiberNT source tree has not been modified for RFX customizations.

Baseline reviewed: LiberNT commit `072b4734884dff7010da25c570c46b21bc759987`, AMD64 Debug Clang build.

## 1. Purpose

Define a custom RFX desktop that can be added to the LiberNT baseline without replacing the kernel or breaking Windows application compatibility.

The initial recommendation is to extend the existing Explorer shell in small, separately testable changes. A complete shell replacement is not part of the first implementation step.

## 2. Verified baseline integration points

The following observations come from the reviewed source:

- `base/shell/explorer/host/main.cpp` starts the shell, creates the tray window, registers shell windows, and calls `DesktopCreateWindow`.
- `base/shell/explorer/host/desktophost.cpp` runs the desktop on its own thread and calls `SHCreateDesktop` and `SHDesktopMessageLoop`.
- `base/shell/explorer/startmnu2.h` declares Start menu creation, popup, hiding, data refresh, search, and item-launch operations.
- `base/shell/explorer/plasmastyle.cpp` contains the shell theme-engine integration and dynamically resolved theme functions.
- `base/shell/explorer/host/taskbarprefs.cpp` loads and saves taskbar preferences.
- `base/shell/explorer/CMakeLists.txt` lists the Explorer sources and resources included in the build.

These are integration points, not proof that RFX behavior already exists.

## 3. Proposed components

| Component | Proposed responsibility | Initial integration approach |
|---|---|---|
| RFX Desktop Shell | Coordinate the RFX desktop experience | Extend the existing Explorer shell initially |
| RFX Start Menu | Application launcher, search, places, and power actions | Reuse the existing Start menu interfaces where practical |
| RFX Taskbar | Application buttons, tray, clock, and taskbar preferences | Reuse existing taskbar and tray components |
| RFX Theme Manager | Select and persist RFX colors, wallpaper, and visual style | Add a small theme-selection layer; do not replace the graphics kernel |
| RFX File Manager | Browsing files and folders | Retain the existing file-browser/explorer path initially |
| RFX Settings | Desktop and system preferences | Add RFX pages to the existing settings path when designed |
| Notification Center | Notifications and quick status | Reuse existing tray/notification components where practical |
| Window Manager | Window placement, composition, and visual effects | Use the existing Win32/DWM path; no kernel rewrite in the desktop phase |
| Application Launcher | Launch and search installed applications | Reuse Start menu search and launch operations |
| RFX AI | Optional assistant and diagnostics | Separate later phase; not part of the initial desktop implementation |

## 4. Proposed data flow

1. The existing shell process starts and creates the tray and desktop host.
2. The RFX theme selection supplies colors, wallpaper, and optional visual-style choices to the shell.
3. The Start menu and taskbar use the existing application enumeration, search, and launch paths.
4. Desktop preferences are persisted through an explicitly designed settings store; no registry location is assumed in this draft.
5. Notifications remain under the existing desktop/security boundaries.
6. RFX AI, if added later, must request permission for sensitive actions and must not receive unrestricted administrator access by default.

## 5. Visual and asset rules

- Preserve LiberNT and upstream attribution and license obligations.
- Do not copy proprietary Windows desktop assets.
- Follow the LiberNT shell rules for icons: use the required genuine icon assets unmodified unless a documented exception applies.
- RFX-specific text, layout, colors, and original assets must be identified as RFX proposals until implemented and tested.
- Exact RFX colors, fonts, wallpaper, icon set, and layout remain **TBD** until Rafael supplies or approves them.

## 6. Implementation phases

1. **Specification approval:** Rafael reviews and approves the component scope and visual direction.
2. **Minimal desktop theme:** Implement only the approved branding, colors, wallpaper, or layout change; build and boot it.
3. **Start menu and taskbar:** Implement approved layout or behavior changes with focused tests.
4. **Settings, file manager, and notifications:** Add only approved integration changes.
5. **Desktop effects and window behavior:** Use the existing graphics path and test for regressions.
6. **RFX AI:** Design and implement separately with permission boundaries and secure key handling.
7. **Kernel changes:** Require a separate, precise kernel proposal and test plan.

Each phase must leave the previous baseline recoverable and must not claim completion without build and runtime evidence.

## 7. Verification requirements

For each source change:

- Reuse the existing AMD64 Debug Clang output directory and build incrementally.
- Boot the resulting image in QEMU using disposable virtual storage.
- Record the build log, boot result, and screen or serial evidence.
- Test shell startup, Start menu opening and closing, application launch, taskbar behavior, theme selection and persistence, and notification behavior as applicable.
- Compare behavior with Windows 11 where the change mirrors Windows behavior; document why a comparison is not possible when it is not.
- Run the required source analyzers for changed C/C++ files and report any checks that could not be run.
- Keep changes uncommitted unless Rafael explicitly requests a commit.

## 8. Open decisions and gaps

- Exact RFX visual layout, colors, fonts, wallpaper, and icon assets: **INFO_NEEDED**.
- Whether to extend Explorer or replace it later: extend initially; replacement is not approved.
- Settings storage location and schema: **INFO_NEEDED**; must be designed before persistence code is written.
- RFX AI permissions and provider design: separate later specification.
- Kernel modifications: separate later specification with architecture and ABI evidence.

## 9. Approval required

Rafael must approve the component scope and visual direction before shell source is changed. Approval of this document does not approve commits, pushes, kernel changes, RFX AI access, or physical-device testing.
