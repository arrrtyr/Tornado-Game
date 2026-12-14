# Охотники за Торнадо 3D: developer handoff

This file is for any developer or AI agent who continues work on the game.
Read it fully before you change anything.

## What this is

«Охотники за Торнадо 3D» is an original 3D storm-chasing game that runs in the browser and supports multiplayer.
Players drive interceptor cars and radar trucks, deploy anchors and probes, scan tornadoes with radar, film them, earn coins, and play together with friends using a server code.

Keep it **original**. The genre and mechanics can feel similar to other storm-chasing games. Do not copy names, vehicles, maps, logos or art from any existing game.

## Files and hosting

- `index.html` is the **whole game** in one file. It has no build step.
- `manifest.json` and `icon.png` let people use "Add to Home Screen" (fullscreen PWA). These links are only added on `*.github.io`.
- `README.md` is the short public description.

The game is published in two places, and **every release goes to both**:

1. **GitHub Pages:** `https://arrrtyr.github.io/Tornado-Game/`, served from `main` / root. To release, push `index.html` to `main`.
2. **Claude artifact:** the owner's private claude.ai artifact, which holds a copy of the same `index.html`. This copy runs in "room" mode (see Multiplayer).

On every release:

- Bump `GAME_V` in `index.html` and the `версия X.Y` line in the menu.
- Clients with a different version are refused with a "refresh the page" message.

## Code structure

- Three.js **r128** loads from cdnjs. Use only APIs that exist in r128.
- The whole script sits inside one `{ ... }` block, so globals are not on `window`.
- `?debug` exposes `window.__dbg` with the objects you need for tests: `me`, `W2` (world), `Sv` (live save), `net`, `others`, `adm`, `exitGarage`, `toggleDeploy`, `worldPacket`, `runEvent` and more.
- `?mobile` forces the phone layout.
- `?ps=host:port` sets a custom PeerJS server, which is useful for local 2-player tests.
- Timing: the world sim and the network tick run on `setInterval`; rendering runs on `requestAnimationFrame`.
- Saves:
  - localStorage `shtorm-save-v1` holds the save.
  - localStorage `shtorm-accounts-v1` holds the accounts.
  - In the Claude artifact, accounts also sync to the private db doc `data/users/<uid>/acc`.

## Multiplayer

- **GitHub Pages / file mode:** PeerJS 1.5.4 on the public server `0.peerjs.com`, with a star topology.
  - The host is whoever presses «Создать сервер». Peer id is `shtormrubezh-v2-<code>`.
  - Up to 10 players. Each player gets a base slot (`W.slots`).
- **Claude artifact:** `claude.use('room')`. The room is `srv-<code>`, and state travels in presence. There is also a lobby room for the server browser and for admin events that go to all servers.
- Players on the GitHub site and on the Claude link are on **different networks** and cannot meet.
- Robustness (v7.8+):
  - The hello message carries `gv`, and the host refuses a mismatched version.
  - The client pings with `pg` every 3 s. After 7 s without world packets it auto-reconnects (up to 4 tries).
  - The host drops a connection after 12 s of silence.
  - A reconnect with the same nick and password hash replaces the stale connection.
- Other players:
  - 3D: a small coloured nick, shown only when very close.
  - Minimap: coloured dots, clamped to the edge when the player is far away.
  - «🚗 К нему» in the server panel teleports to a friend (45 s cooldown).

## Accounts and admin (security rules)

- An account is a nick plus a password. Only `pwHash(pw)` is stored. **Never** put a plaintext password in code, commits, docs, logs or chat.
- Owner accounts are hard-coded by **hash only** in `OWNERS`:
  - `tornado_official` is the creator.
  - `storm_official` is an admin owner and accepts two hashes.
  - An owner hash beats any local account record with the same nick.
- To change an owner password, the owner opens the admin panel → «Новый пароль админа». The game shows a hash, the owner sends only that hash, and you replace it in `OWNERS`.
- If an owner login fails, the login screen also shows the hash of the password that was typed.
- `/admin ник` and `/unadmin ник` can be run only by owners.
  - Granted admins are listed in `W.admN` and stored in the host's localStorage `shtorm-adm-v1`.
  - The owner's own list syncs to hosts in the hello message.
  - Granted admins cannot grant others and cannot broadcast to all servers.
- Admin panel: press `O`. Commands: `/give /kick /ban /unban /tornado 0-5 /ef /stop /day /risk /time /type /fly /god /speed /heal /unlock /car /tp /ann /ev <event> /del /resetstats [nick] /admin /unadmin`.
- The donate store is a **placeholder only**. Real payments would need an adult-owned merchant account and a server. Do not add card entry.

## Game systems (where to look)

- **Map:** `HALF=3200`, the state of Валери.
  - Qui City, with towers and service buildings (meteo, chase, rescue, cargo, realty).
  - Villages: Exa, Round Creek, Mill Hollow.
  - Lakes, roads `ROAD`, city streets `CST`, about 1150 houses that break and rebuild.
- **Vehicles:** `VEH`, with body shapes in `CARDEF`; the model is built by `makeCar`.
  - Interceptors: Седан (starter, **no deploy**, `nodep:1`), Бизон, Буревестник, Таран-2/3, Панцирь, and a custom car.
  - Radar vehicles: Доплер-фургон, Радар-грузовик X, Тягач RX.
  - Upgrades live in `S.up`. Skins live in `SKINS_CAR`: gold, chrome, carbon, camo, neon, flame, zebra, storm, sunset, pixel, chaser, bolt, swirl, pearl.
- **Deploy (E):**
  - `me.depT` rises from 0 to 1 over the vehicle's deploy time, and the anchor legs extend gradually.
  - Wind resistance: `res * (.5 + (anc - .5) * depT² * .85)` while deploying.
  - Even when fully deployed, wind above 80% of the limit can rip the anchors.
- **Radar:**
  - The big radar (M) has sources «Мой радар», available only in a radar vehicle, and «Городской KQUI». It draws RadarScope-like dBZ blobs and a hook echo.
  - A radar scan pays only when deployed.
- **Probes (F to drop, R to pick up):** `PRB` lists lite, heavy and rocket probes.
  - Payouts come from the tornado core or edge.
  - Telemetry: current and peak wind float above each probe. Data pays on pickup as peak × 6 × mult.
  - `returnProbes()` refunds probes on wreck or exit.
- **Weather:**
  - The day forecast (`makeForecast`) has CAPE, risk MRGL–HIGH, and day 1 is random.
  - Storm stages go cu → ts → sc → rot. Tornado types are in `TTYPES`, extra tornadoes in `W.xt`.
  - Warnings, fog, and admin weather overrides `W.wx`.
- **Events:** `EVS` includes outbreak, bolt, money, grav, hail, night, x2, monster, spouts, meteor and parade. Seasons are winter, halloween, spring and summer.
- **Trading:** both players open «🤝 Обмен»; offers (coins, cars except the sedan, probes, items) travel in each player's state; a hash of both offers must be confirmed by both before each side applies the swap locally.
- **Daily tasks:** 3 per real day, picked from `DQ_POOL` by date + nick.
- **Other:** on-foot mode (Q), camera, photo, video, live stream (L), drone (3), phone (T), jobs, homes, NPCs, base interiors, garage, procedural music (N).
- **Mobile:** joystick, up to 5 context buttons plus «⋯», top icons ☰ 📡 💬 ⋯ (⋯ holds 📱 ⛶ 👥 🎤 🎵 🎥 🏠 📋). Auto-fullscreen on Android. iPhone users should use «На экран Домой».

## Testing

There are no unit tests. Use headless Chrome with Playwright.

- Use swiftshader with `--use-gl=swiftshader`. Headless runs at about 1/6 speed.
- For 2-player tests, run a local PeerJS server with `npx peerjs --port 9000 -H 127.0.0.1` and open the game with `?debug&ps=127.0.0.1:9000`.
- Before each release:
  1. Load with no page errors.
  2. Run the solo regression.
  3. Check the mobile layout at 750×340.
  4. Run the 2-player join and visibility test.
  5. Grep that no plaintext password is in the file.

## Working with the owner

- The owner writes informal Russian, often voice-dictated. Reply in short, plain **Russian**.
- He prefers big updates, but now also accepts quick fixes. After every release, give the link and the version number.
- Ask before anything that cannot be undone. Never ask him to paste a password in chat. He sends only hashes.

## Changelog (short)

- v3–v5: multiplayer by code, accounts, admin, mobile, interiors, music, character editor.
- v6: big map (state, Qui City, villages, lakes), storm lifecycle, warnings, drone, jobs, homes, NPCs, server browser.
- v7: admin events on all servers, radar income, seasons, camera modes, city streets, breaking poles and trees.
- v7.4–7.6: compact phone HUD, fullscreen and PWA, random day 1, admin password-change flow, creator account, `/admin`, account deletion.
- v7.7–7.9: friend markers, teleport to friend, city radar marker fix.
- v7.8: version check, auto-reconnect, ping.
- v8.0–8.1: gradual deploy, anchor rip, radar button only with radar, probe telemetry, small close-range nick tags.
- v8.2–8.4: car details (exhausts, mudflaps, arch trims, wipers, roof strobes, smoke), radar-truck details, lug nuts, interior screens and driver, 5 new liveries.
- v8.5: houses get window frames, glass, porches and fences (instanced, only the nearest 260 houses via `placeHouseDetails`), windows glow at night (`hGlowIM`, `H_LIT`), more wall and roof colours.
- v8.6: trading between players (`TR`, state field `tr`, `tradeTick`, modal `trademod`, «🤝 Обмен» in the server panel, `/trade ник`); admin give/admin/reset now work when the target is the host (`selfP`); season tint baked into ground vertex colours (overlay plane z-fought); client-side movement prediction `pred()` for tornadoes and other cars; keys released on blur; mobile hold buttons can't stick (`MHELD`); contextual «Забрать»/«Ремонт»; kits not wasted at full HP.
- v8.7: floating mobile joystick (`#joyz`, the stick appears under the finger in the lower-left area), softer steering curve, throttle without accidental reverse; `/risk` keeps the clock. All admin commands checked as owner-host, owner-client and granted admin (test admall.js / admgr.js).
- v8.8: daily tasks (`DQ_POOL`, save `S.dq`, progress via `dqProg` hooked into `addCoins` and tagged `addSilent(n,tag)`; button «🎯 Задания» / mobile 🎯; +10 000 for all three); auto quality `autoQ` (drops quality when fps < 22, manual choice sets `S.qLock`); trade buttons on top for phones.
- v8.9: engine smoke when the car is below 40% HP (state field `dm` so others see it too); probe network bonus ×1.5 when 3+ deployed probes have data; compact modals on short (phone landscape) screens.
- v9.0 (second global update): headlights lie flat on the nose, windshield on every car, nothing sticks out; 2-stage deploy (`depT` <.6 legs, then stakes `userData.stakes`); per-car condition `S.cond[id]` via `cnd()`: fuel `f`, dirt `d`, part wear `pe/pw/ps`, scratches `sc` (paint shader `dirtify`, `buildScratches`, state fields `di`/`sc`); empty tank or engine 100% = no throttle; wreck sets engine 100%; garage tab «🔧 Сервис» (repairs only inside own garage); 13 gas stations `GAS` (`makeGas`, modal `gasmod`, wash + fuel); debris hits (`debrisHit`, flying items with `d:1`) scratch and damage; job building interiors (`buildOffice`, `OFFICE`, `enterInside('svc',i)`); staged destruction `stageDamage` (house `dmg` 1 roof gone, 2 walls broken; trees `lf` leafless before uprooting); wind-bent grass shader (`GRU`).
- v9.1: achievements `ACH` (save `S.ac` = {c: counters, g: earned tier keys}, `acAdd(key,n)`, shown under daily tasks), player level `plLevel()` from lifetime earnings (state field `pl`, Tab list sorted by level), weekend bonus +25% (`isWeekend()` in `addCoins`), gas stations hidden beyond 750 m (`gasVis`).
- v9.2: much more visible mud in `dirtify` (brown coat + clumps + splatter, dirt builds ~2× faster); map icons for gas+wash (⛽🧽) and cargo points (📦, labels on the big map); active cargo destination `cargoTarget()` shown as a yellow light column, a distance label, a dashed line on the map and the HUD hint `#cghint` with a direction arrow; tall «⛽ АЗС · 🧽 Мойка» sign over each station.
- v9.3: rain (storm past cu within 1300 m, or hail event) slowly washes dirt; premium interior `PREMIUM_INT` (ram, ram3, shell, tiv, rtruck2): bucket seats + harness, roll cage, wide digital dash `dashTex`, ambient LEDs in the stripe colour, carbon console, overhead switches, wheel spokes; windshield meshes in `userData.ws` are hidden in the cockpit view; dash planes now face the driver.
- v9.4: cracked windshield overlay (`userData.crack`, shown when state `dm`≥1, i.e. HP < 40%); wet paint shine near the storm rain; per-car tyre material (`userData.tyre`) turns muddy with dirt.
- v9.5: heavy damage look at HP < 20% (state `dm`=2): front bumper hangs (`userData.fbump`), left headlight broken (`lampMs[0]`, its glow and beam off), soot decals; mud now mostly on sides and bottom; 4 new skins chaser, bolt, swirl, pearl (also added to the `fixSave` skin list).
- v9.6: records and clans: personal records `S.rec` {pw probe peak wind, ph best photo reward, ic intercepted EF+1} via `setRec`, sent as state `rc`; clan tag `S.clan` (`/clan ТЕГ`, `cleanClan`, ≤4 letters/digits, state `cl`, shown before the nick in Tab and on 3D name tags); Tab list adds «🏅 Рекорды игроков» (best among players online) and «🛡 Кланы» (members + level sum); personal records shown in «🎯 Задания».
- v9.7: clan bonus: +10% coins while a clanmate (same `cl`) is within 600 m (`clanNear()` in `addCoins`, suffix «клан +10%»); clan tag before nicks in chat (`clanOf`); Tab footer shows the bonus state.
- v9.8: daily storm hour 20:00–21:00 local time (`isStormHour()`): rewards +50% in `addCoins` (suffix «штормовой час +50%»), banner at start, menu line `#shour`.
- v9.9: smoother wheels with visible fixed brake hardware on every vehicle; clearer metallic paint and clearcoat; quality-aware texture detail and a dynamic sunlit sky.

## Roadmap ideas

- More car work: per-vehicle interiors, damage visuals (dents, broken glass), dirt build-up, more liveries.
- Better textures for terrain, roads and buildings. More multiplayer features such as team chase and shared radar.
- Probe upgrades (a sounding balloon, a probe-network bonus).
- Cross-device accounts for the GitHub version, which would need a cloud DB.
