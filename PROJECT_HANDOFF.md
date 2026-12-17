# PHXR Parking Plan Project Handoff

## Project

- Repository: `H:\AI\PHXR-parking-plan`
- Branch: `main`
- Live site: `https://bigdiazenergy.github.io/PHXR-parking-plan/`
- Primary application: `index.html`
- Publication: GitHub Pages through `scripts\meka-publish.ps1`
- Meka/OpenClaw is authorized to edit, commit, push, and publish this repository.

This static parking-plan site is separate from the PHXR Yard Board / SmartOps Power Apps and SharePoint workflow. Do not mix their records or deployment steps.

## Operating Rule

Before final commit or publication, stop and ask for clarification whenever a supplied asset number, trailer number, door, route, status, or date cannot be read confidently. Show the user the uncertain field and its visible context. Never guess or silently omit it.

## Update Contract

1. Treat the newest dated source as authoritative for its domain.
2. Replace the previous OOS set with the latest official report. Assets absent from the newest report are returned to service unless the user says otherwise.
3. Synchronize every OOS change across the visible OOS table, dock/route assignments, transition views, Heavyweight records, driver records, and Find My Spot.
4. Apply each trailer audit to AM, PM, Transition AM, and Transition PM. Increment `TA_STORE` when replacing defaults so browsers do not retain stale local data.
5. Synchronize parking-lot and inbound-truck updates across the shared Current Yard Snapshot, AM-to-PM transition display, PM audit inbound panel, and Find My Spot.
6. Omit vessel-consignment numbers unless the user explicitly requests them.
7. Preserve unrelated route, driver, rental, drop-lot, and historical setup data.
8. Do not stage or delete backup files such as `*.bak*`.

## Current Release Baseline

- Operational source date: `12/17/2026`
- OOS source: official Location Daily OOS Report dated `12/17/2026`
- Trailer audit source: Trailer Audit Worksheet dated `12/8/2026`
- Yard snapshot source: parking-lot and inbound-truck check dated `12/14/2026`.
- Current inbound truck: `MC699`, carrier `TOTAL`, trailer `832093`.
- Heavyweight PM-to-AM setup dated `12/10/2026`: `20N 403640`, `20S 403641` (now OOS), `21N 402721` with spare `403285`, `21S drybed`, and `26 306375 / 710342`.
- AM and PM-to-AM lower-dock plan effective Tuesday `12/15/2026`, confirmed by Mike on `12/14/2026`: `24N MSCA trucks`, `24S Postal truck`, `25N FLGA tractor truck`, and `25S Yuma truck`. Replacement staging doors for displaced HWT equipment and the Chandler drybed are pending. The PM-operations map covers the earlier shift.
- Current OOS assets: `709471`, `707154`, `704710`, `709553`, `705220`, `305752`, `403283`, `711980`, `305201`, `303771`, `305861`, `403641`, and `305209`.
- `305861` is OOS for a coolant leak, `403641` is OOS for no lights/no start, and `305209` is OOS for an internal air-compressor failure with oil in the system.
- `305973` and `306226` returned to service because they are absent from the `12/17/2026` official OOS report. Restore Samantha Robertson's Wikiup/Vegas truck `305973` at Dr `19N`; RT 937 uses `306226 / 710341`.
- `303771` is newly OOS on `12/16/2026` for accident/driveshaft damage and must not appear as an available spare.
- `305200`, `704790`, `304012`, and `306375` returned to service because they are absent from the `12/15/2026` official OOS report. RT 936 remains assigned to `306375 / 710342` at Dr `26`.
- `302633` returned to service because it is absent from the `12/14/2026` official OOS report.
- `403286`, `304923`, `403285`, and `304926` returned to service because they are absent from the `12/10/2026` official OOS report.
- The incomplete newer trailer-audit image and its partial clarifications are stale and must be ignored. The published shared audit remains the confirmed `12/8/2026` audit until Mike supplies a wholly new trailer audit.
- The separate inbound-route alert is intentionally deferred because its source screenshot was unreadable.
- The `12/8/2026` trailer audit assigns the first four straight trucks to Front Parking, has no `23N` entry, and places `557553` at `24N`.
- Samantha Robertson's Wikiup/Vegas truck `305973` returned to service on the `12/17/2026` report. The route remains at Dr `19N` with the FedEx hardside rollerbed; the temporary `306375 / 305988` setup instruction is cleared.
- Work-order values are not required when the asset number is legible and authoritative.

## Source Locations in `index.html`

- Shared trailer audit: `TA_LATEST_AUDIT_ROWS`, `TA_LATEST_AUDIT_META`, and the PM inbound panel inside `taRender()`.
- Shared yard snapshot: `#yard-snapshot`.
- Official OOS table: the `Out of Service (OOS) - PHXRT` section.
- Find My Spot: the `DB` array.
- Static AM, PM, and Transition assignments: their respective HTML panels above `DB`.

## Verification and Publish

Before publishing:

```powershell
git diff --check
rg -n "Source 11/29|official daily report 12/2|CURRENT OOS.*12/2" index.html
```

Confirm the newest OOS asset set appears in both the visible table and `DB`, and search for contradictory `OOS`, `returned to service`, and replacement messages.

Publish from the repository root:

```powershell
.\scripts\meka-publish.ps1 -Message "Activate PHXR December 15 AM door plan" -ExpectedText "AM Door Plan · Effective Tuesday 12/15/2026"
```

The script fetches `origin/main`, enforces an allowlist, commits approved files, pushes, and polls the live Pages site for the expected text.

## Next Session Prompt

Open `PROJECT_HANDOFF.md`, inspect `git status` and the latest commits, then continue the PHXR parking-plan project. Follow the clarification gate before publication, synchronize every source across all related views and Find My Spot, verify the live GitHub Pages result, and preserve unrelated data and backup files.
