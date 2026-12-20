# Voidfront

[Play Voidfront](https://andycross.github.io/voidfront/) · [Deployment history](https://github.com/AndyCross/voidfront/actions)

Voidfront is a mobile-first, single-player, turn-based strategy game. Capture all seven worlds in the Lyra Expanse while defending Aster. Losing Aster ends the campaign.

## Playing

- **Sector** shows the map, incoming threats and the latest battle. Tap a planet to open its controls.
- **Worlds** shows local defenses and infrastructure. Upgrade mines for income, radar for earlier warnings and shields to absorb damage.
- **Fleets** lists your flights and detected raids. Select a destination on the map, open **Send fleet**, choose the origin and adjust the ship counts. Each launch costs 35 fuel. Ships stay where they land.
- **News** records events. Open **Battles** for losses, surviving forces, captured fleets and scrap recovered.
- **Tech** unlocks empire-wide improvements. Research costs resources and may require both a minimum turn and earlier projects.

Vesper hunts weak defenses, Talos targets Aster and rebuilds shields, and Drake attacks productive mines. Raids launch every four turns. Travel time determines when they arrive. Rivals also skirmish every five turns while at least two remain.

### Combat and salvage

An assault must exceed the remaining defense. A tie favors the defender. Shield corvettes remove up to 12 shield power each before combat. They cannot hurt the garrison and are destroyed on failed assaults. Battleships and dreadnoughts become researchable on turns 8 and 16 respectively, subject to prerequisites.

Capturing a world converts its outbound raids into friendly fleets with the same power, destinations and arrival turns. Winning a defense instead recovers a random percentage of the destroyed attackers’ construction costs, rounded down per resource.

| Recovery technology | Earliest turn | Scrap recovered |
| --- | ---: | ---: |
| Standard | 1 | 22–28% |
| Salvage robots | 3 | 34–40% |
| Autonomous salvage | 10 | 47–53% |

## Run locally

The game is self-contained in `index.html`. There is no package install, compilation, backend or account setup. Open the file directly for a quick look. For consistent browser storage, serve the repository over HTTP with Python 3.

```sh
git clone https://github.com/AndyCross/voidfront.git
cd voidfront
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000/) on the same computer. Stop the server with Ctrl+C.

## Architecture

All markup, CSS, JavaScript and procedural artwork live in `index.html`. Search for these identifiers to find the relevant code.

| Area | Entry points | Responsibility |
| --- | --- | --- |
| Campaign | `fresh`, `init`, `state`, `render` | Create, restore, migrate and save a campaign |
| Economy | `income`, `yieldFor`, `costs`, `buy`, `shortage` | Calculate production, purchases and missing resources |
| Research | `tech`, `lock`, `research`, `lab` | Define projects, prerequisites, costs and the Tech view |
| Movement | `plan`, `dispatch`, `eta`, `scan` | Preview orders, deduct ships and fuel, schedule flights and detect raids |
| Rivals | `launchRaid`, `rivalry` | Choose raid targets and resolve rival skirmishes |
| Combat | `arrive`, `resolveArrival`, `losses`, `surrender`, `salvage` | Resolve battles and award ships or resources |
| Reports | `news`, `battleCard`, `showBattle` | Display saved outcomes without replaying combat |
| Interface | `texture`, `hud`, `tab`, `panel` | Generate Canvas artwork, draw SVG routes and manage mobile views |

### Turn order

Only **End turn** advances the simulation. The map animations are visual. In `advance()` the game performs these steps in order.

1. Collect production, increment the turn and separate flights due now from later arrivals.
2. Resolve friendly arrivals, including reinforcements and assaults.
3. Convert raids from captured worlds, including those due this turn. Land converted reinforcements before resolving hostile raids.
4. Check the campaign outcome. If play continues, reinforce hostile worlds, update Talos shields, process scheduled skirmishes and raids, and scan for threats.
5. Render the interface and persist the campaign.

### Save compatibility

The browser stores one JSON campaign under `localStorage.voidfront` per origin. Localhost and GitHub Pages have separate saves. Progress stays in that browser profile. Clearing site data or confirming **New campaign** removes the current campaign.

World IDs index parallel arrays such as `level`, `base`, `power` and `walls`. Research uses numeric project IDs. Preserve these positions when extending the game, or migrate old saves in `init()`. Use defaults for missing fields in old battle reports. The game retains up to 60 news entries and 60 battles.

## Manual smoke test

Use a fresh browser profile to avoid replacing an active campaign. The repository has no automated test runner.

1. Start a campaign and keep the starting fleet on Aster. End turns until turn 4. Confirm the incoming warning, successful defense and scrap breakdown in **News → Battles**.
2. Reload. Confirm the same turn, balances and scrap amounts persist without a second payout.
3. Launch a fleet at Cinder. Check the fuel deduction, arrival turn, map route and battle report.
4. Check the Tech prerequisites and spend resources until a purchase becomes unavailable. Confirm the shortfall matches the displayed balances.
5. At a narrow mobile width, check the bottom navigation, planet panels and report dialog for clipping.

## Publishing with GitHub Pages

The public site deploys from **`main` → `/ (root)`**. The entry point is `index.html` at the repository root. No custom workflow or build artifacts are required.

1. Run the local smoke test for gameplay changes. Review the diff and commit only the intended files. Keep credentials and private data out of this public repository.
2. Merge the reviewed changes into `main` or push a local commit from `main` with `git push origin main`.
3. Check [Actions](https://github.com/AndyCross/voidfront/actions) for the Pages deployment matching the commit. A successful push can precede publication by several minutes.
4. Open [the public game](https://andycross.github.io/voidfront/) in a private window and verify the change. If a stale copy appears, try a hard refresh or append `?v=<commit-sha>` to the URL.

For a fork or a fresh setup, open **Settings → Pages → Build and deployment**, select **Deploy from a branch**, choose **main** and **/ (root)**, then save. Use the URL shown in Pages settings. If it redirects unexpectedly, check both the project domain and the account-level Pages domain.

To roll back a bad release, revert the offending commit with `git revert <commit-sha>` and publish the revert through the same process. A code rollback does not restore browser saves.
