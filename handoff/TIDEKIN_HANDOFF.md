# Tidekin — Project Handoff

Written 18 Dec 2026 for Fahmi (AFAS), to carry the project into a 3D version.

This file holds everything decided, built, tested and learned about Tidekin from 9 Oct to 16 Oct 2026. A person or an AI coding assistant should be able to start the 3D build from this file alone. The source code and older documents sit next to it in the package (see the file list at the end).

---

## 1. Summary

**Tidekin** is a phone-first creature game for Fahmi and his friends. Each player founds a family of sea creatures in **one shared tidepool**, and the goal is to **keep your bloodline alive and growing longer than your friends'**. Creatures carry real heritable genes, rare variants appear by chance (the Pokémon "shiny" idea, done with real recessive genetics), and the pool runs live for everyone at once.

**Where it stands:**

| Part | Status |
|---|---|
| Ecosystem and genetics simulation | Built twice: a big single-player version (12 species, 144 genes) and a small multiplayer version (4 species, 6 genes + 1 rare) |
| Multiplayer | Working. Firebase Realtime Database + GitHub Pages, tested live with a friend. Friends join from a link with a nickname, no accounts |
| Game design spec | Written: "Tidekin — Game Spec v0.1" (a Claude doc; a converted copy is in this package) |
| Look and feel | **The weak point.** Emoji and code-drawn art felt flat; Fahmi wants real art. A microscope-style look test was built; no verdict recorded yet |
| Next | Rebuild the presentation in **3D**, keeping the simulation and multiplayer engine |

---

## 2. History: what was built and what each step taught

| # | Date (2026) | What | What it proved / taught |
|---|---|---|---|
| 1 | 9–13 Oct | **Tidepool Genes v1** (`tidepool-genes-v1.html`, one file, about 290 KB). 12 real species, 144 genes, real tides, live weather data, 15 events, IndexedDB saves, Web Worker fast-forward | The simulation and genetics work and stay stable for 200+ days. But: no clear goal, no ownership, 9 desktop-style tabs, unfamiliar species names. Fahmi didn't know how to play |
| 2 | 13 Oct | **Game Spec v0.1** written against Fahmi's Game Development Principles | Goal, central object (creature card), ownership, 2-species start, score, seasons, mobile layout, onboarding, feedback, accessibility |
| 3 | 13 Oct | **Sync test inside Claude** (`tidekin-sync.html`, Claude artifact database + live room) | The keeper / checkpoint / scheduled-tap design works. But Claude artifacts need email invites for friends to write (only view access via a public link) and slow viewers fall back to 30 s polling. Rejected as the host |
| 4 | 14 Oct | **Online test on Firebase + GitHub Pages** (`afas2004.github.io/tidekin`, data under `tk1/`) | Friends join with just a link and a nickname. Handover about 1–2 s. Works live |
| 5 | 14 Oct | **Slice 1** (same link, data under `tk2/`): egg cases, 3 zones, tide, bloom and oxygen, gull, rocks, litter, 7 always-on actions, taps + check codes network | Network: every check code matched, taps landed on their tick, about 0.7 s tap-to-land. Gameplay functions "fine" (Fahmi). **Visuals "underwhelming"** |
| 6 | 14 Oct | Visual diagnosis; Fahmi rejects code-drawn art: **"We need real images."** Considered AI-generated 2D art, free packs (no consistent set of crab, shrimp, snail and sculpin found) | Art is the blocker. Neither Claude nor Fahmi draws |
| 7 | 14 Oct | **Microscope look test** (`tidekin-microscope.html`): the pool as a drop of seawater, glowing cells whose genes are all visible (shape, colour, glow, tails, cilia, spines, nucleus pattern, size, shiny) | Built for Fahmi to try alone; verdict not recorded |
| 8 | 16 Oct | Discussion of how far GitHub Pages stretches (see section 8) | Pages can host heavy 3D and in-browser AI; the only hard wall is sharing between users without an outside service |

**Lessons to carry into 3D:**
1. **The art is the attraction.** Every mechanic worked; what failed was that the screen didn't show it. Genes must be visible on the creature, not only in a card.
2. **Ownership markers must not beat the creatures.** Big coloured discs under every animal drowned out the animals.
3. **Things must react.** Food sinking, creatures rushing, eggs cracking, the gull's shadow, the water turning green: the feel comes from motion, not from more panels.
4. **Pool first.** On a phone the pool should fill the screen; leaderboards and logs go behind tabs.
5. **Keep the engine.** The deterministic simulation plus the taps-and-check-codes network is the hard, proven part. A 3D version should draw it, not replace it.

---

## 3. The game (consolidated design)

### 3.1 Identity
- **Name:** Tidekin. "Tide" is the world, "kin" is what you protect.
- **Goal sentence:** Breed your sea creatures and keep your bloodline alive longer than your friends'.
- **Central object:** your founder's creature card: species art, rarity, your colour, living descendants, deepest generation. It doubles as logo, loading icon, share image and leaderboard row. It turns grey when your line dies out.
- **Motif:** the spiral (shell whorl, tide eddy).
- **Colour tokens:** surfaces #08141B / #0D1F29 / #16323F, brand #4FD1C5, accent gold #FFE36E (rare finds), good #5FD08A, bad #FF7A6B, 6 colour-blind-safe lineage colours each paired with the player's initial.
- **Type:** two embedded faces. The spec chose Fraunces + Inter; the builds used Baloo 2 + IBM Plex Mono. Pick one pair for 3D.
- **Sound palette:** pebble click (tap), bubble pop rising each generation (birth), low wave (death), 3-note shell chime (rare find), fog horn (storm/disaster), longer chime (record). Every sound has a visual twin.

### 3.2 Core loop
1. **Found:** pick 2 founder species.
2. **Release:** drop egg cases into the pool; each hatches 3 animals with rolled genes.
3. **Watch:** animals live, eat, breed and die by seeded dice. Descendants keep your colour.
4. **Act (always available):** feed, call, stir, flip rocks, clear litter, matchmake, scare gulls.
5. **Grow and find:** new generations, rare variants, shinies.
6. **Score:** every pool sunrise, 1 point per living animal you own.
- **Loss:** your last animal dies. The card greys, the cause is shown, and you get an egg case at the next low tide to refound.
- **Season (spec):** 14 real days; highest score wins. Not built yet.

### 3.3 Time
- 1 tick = 100 ms real time. 1 pool day = 12,000 ticks = 20 real minutes. Low tide every 6,000 ticks = 10 real minutes.
- Night runs from about 20:24 to 05:17 pool time; scoring happens at sunrise (05:17).
- The pool runs only while someone is online. The next player to arrive fast-forwards up to 2 pool days (24,000 ticks, about 2 s on a laptop).

### 3.4 Species (Slice 1)

| Species | Role | Eats | Hunted by | Notes |
|---|---|---|---|---|
| 🐌 Snail | Grazer | Algae flakes | Crab | Slow, tough shell, long-lived, clutch of 2 |
| 🦐 Shrimp | Grazer and scavenger | Algae and meat bits | Sculpin | Fast, clutch of 3, needs oxygen |
| 🦀 Crab | Hunter | Meat bits, snails | — | Long-lived, clutch of 1 |
| 🐟 Sculpin | Hunter | Meat bits, shrimp | — | Fast, needs oxygen |

The full spec plans 12 real Pacific rocky-shore species, each with an everyday card name, a role badge and one rare variant. Appendix A lists them.

### 3.5 Genes (Slice 1)
Each animal has 7 genes, two copies (alleles) each. Values are 0–1 unless noted; a new random allele is the average of two random numbers, so values cluster near 0.5.

| Gene | Inheritance | Effect in the simulation | Should be visible in 3D as |
|---|---|---|---|
| Size | Additive | Body size 0.7–1.5×: bigger eats and survives waves better, moves slower, burns more | Model scale |
| Speed | Additive | Movement 0.7–1.3× | Animation speed, slimmer build |
| Shell | Additive | Less likely to be eaten, washed away or grabbed by gulls | Shell/carapace thickness or ridges |
| Heat tolerance | Additive | Less stress in the shallows at low tide; decides preferred zone | Colour warmth or a body marking |
| Appetite | Additive | Gains more per meal, burns more | Belly/body roundness |
| Pattern | Dominant (higher wins) | Plain, spotted, striped or banded; cosmetic | Texture or material variant |
| Rare variant | Recessive (needs both copies) | "Shiny". Each allele starts at 4.5%, so about 1 birth in 500 | Iridescent material, sparkles, distinct colour |

**Rarity tier** shown on hatching: shiny if the rare variant shows; **rare** if 2+ of the 5 number genes are above 0.8; **uncommon** if 1 is; **common** otherwise.

**Breeding:** each parent passes one random copy of each gene. Mutation: 10% chance per number allele of ±0.1, 2% for pattern, 0.2% to gain the rare allele.

### 3.6 The pool (Slice 1)
The pool is a 300 × 200 unit rectangle split into three zones from left to right:

| Zone | x range | Good | Bad |
|---|---|---|---|
| Rock crevice | 0–80 | 5 rocks; safe from gulls and waves; prey near rocks are harder to catch | Little algae |
| Sunny shallows | 80–220 | Most algae grows here | At low tide in daylight, heat stress raises energy burn unless heat tolerance is high |
| Surf edge | 220–300 | Meat bits wash in, especially at high tide | At high tide, waves can wash animals away (shell and size protect) |

12 rocks in total (5 crevice, 4 shallows, 3 surf), placed by the pool's seed.

### 3.7 Player actions (always available)
Limits sit on objects and the shared pool, never on the player.

| Action | How | Effect | Natural limit |
|---|---|---|---|
| Release egg case | Egg tool, tap a spot | Hatches 3 animals of your chosen founder species after 10 s, genes revealed | 3 cases, 1 back each low tide; extra cases cost 10, 20, 40… shells (reset each pool day, max 6 held) |
| Feed | Flakes or Bits tool, tap | 5 pellets where you tap | Too much food raises the **bloom**; at night the bloom drains **oxygen** for everyone |
| Call | Call tool, tap | Your animals within 70 units swim there for 8 s | None |
| Stir | Swipe anywhere | A 4 s current pushes animals and food along the swipe | Leaves murky water for 30 s: animals there move slower, see less, eat less |
| Flip a rock | Tap a rock | 50% food, 30% +3 shells, 15% a wild critter, 5% a spare egg case | That rock settles for 3 minutes |
| Clear litter | Tap litter | +1 shell; litter also feeds the bloom | Arrives every 15–35 s, at most 6 |
| Matchmake | Drag from one of your animals to another of the same species | The pair seeks each other; 25% chance per tick of breeding when close | Each animal rests 150 s after breeding |
| Scare the gull | Tap the gull together | Needs 4 + 2 × active players taps within 15 s; helpers get +1 score, +2 shells | Gull every 3–6 minutes; if not chased off it grabs up to 2 exposed animals |

### 3.8 Ecology rules (Slice 1, tuned values)
- **Food:** algae grows by day (4.5% chance per tick, 1.2% at night, while under 90 pellets); meat washes in (2.5% per tick at high tide, 0.8% otherwise). Pellets rot after 150 s.
- **Bloom** (0–2): rises when food + 3 × litter exceeds 110, and when food rots. **Oxygen** (0–1): recovers by day; at night drops by 0.00004 + 0.0004 × bloom per tick. Below 0.3, animals burn extra energy and can suffocate (shrimp and sculpins 1.5× more sensitive).
- **Hunting:** a hunter hunts only below 45% energy and only prey older than 30 s. Base catch chance 5% per tick when adjacent, scaled by size ratio and reduced by shell, prey speed, nearby rocks and murk.
- **Breeding:** adults above 65% energy, not resting, same species within 12 units: 0.8% chance per tick (25% if matchmade). No more than 35 of one species breeding. Pool cap 150 animals, 25 per player, 40 wild.
- **Ownership:** a baby takes a parent's owner; if the parents belong to different players, a seeded coin flip decides. Contested food between owners is also a coin flip.
- **Wild animals:** the pool keeps at least 3 wild animals of each species so there is always prey.

**Balance test (2 pool days, simulated players):** moderate feeding scored about 80, constant feeding about 40 (the bloom kills overnight), barely feeding about 15. That is why scoring moved from midnight to sunrise. Known issue: crabs tend to dominate and snails get scarce; tune after real sessions.

### 3.9 Spec features not built yet
Seasons (14 days), creature cards with art, Creature Book (24 entries), unlocking a 3rd–5th species at generations 3/6/10, ⚡ help meter, gene tests (reveal carriers), daily summary, records board, rescue below 10 animals, calm mode (solo, no disasters), the 5-step tour, sound, vibration, accessibility options, 4-tab layout (Pool, Family, Lab, Friends). Full detail is in the spec copy in this package.

---

## 4. Simulation engine (the part to keep)

Source: `src/slice1-sim.js` (about 450 lines). It is pure logic with no drawing, so a 3D renderer can sit on top unchanged.

**The determinism rule.** Every phone runs the same simulation and must get bit-identical results. So the game logic uses only + − × ÷, `Math.sqrt`, `Math.floor`, `Math.min`, `Math.max`, `Math.abs`, integer operations, and the seeded **sfc32** random generator whose state is saved with the pool. **Never** `Math.random`, `Math.sin/cos/exp/pow/atan2` or `Date.now()` inside the simulation. Iterate arrays and spatial-grid cells in a fixed order. Drawing code may use anything.

**Main API:**

| Function | Purpose |
|---|---|
| `genesis(seed, epoch)` | New pool: 50 algae, 12 wild animals |
| `step(S, entries)` | Advances one tick; `entries` = the taps due this tick, as `{k: ownerKey, a: [actions]}`. Returns visual events (`hatch`, `born`, `kill`, `coin`, `flip`, `gull`, `lowtide`, `sunrise`…) for the renderer |
| `hashOf(S)` | 32-bit check code of the state |
| `pack(S)` / `unpack(d)` | Save format (plain JSON, about 5–15 KB; gzip on the network) |
| `rockLayout(seed)`, `tideLevel(t)`, `dayPhase(t)`, `isNight(t)`, `zoneOf(x)` | Helpers the renderer also needs |

**Tick order:** apply taps → calendar (low-tide refill, sunrise score) → food growth and rot → bloom and oxygen → litter and gull → eggs hatch → rebuild spatial grids (25-unit cells) → each animal decides, moves and burns energy → currents push food → eating (coin flip on contested food) → hunting → waves, oxygen, hunger, old age → breeding → remove dead, add born → wild top-up every 600 ticks.

**Action format** (what a tap sends): `{t:"join", f:[s1,s2]}`, `{t:"egg", x, y, s}`, `{t:"feed", x, y, k:0|1}`, `{t:"call", x, y}`, `{t:"stir", x1, y1, x2, y2}`, `{t:"flip", i}`, `{t:"clear", id}`, `{t:"mate", a, b}`, `{t:"shoo"}`, `{t:"buy"}`. The simulation validates every action itself, so all phones reject the same bad ones.

**Performance:** 2 pool days (24,000 ticks) with about 70 animals simulate in about 2–4 s on a laptop in Node. Live play is 10 ticks per second.

**Bigger brother:** `tidepool-genes-v1.html` holds the richer simulation (144 genes, real tidal heights, temperatures, desiccation, cues diffusing through water, 15 events, 12 species). It is **not** deterministic across devices, because it uses `Math.exp`, `Math.sin` and similar. Port its biology into the deterministic engine only with the same maths rule.

---

## 5. Multiplayer and hosting (working, keep)

**Hosting:** GitHub Pages, repo `afas2004/tidekin`, live at https://afas2004.github.io/tidekin/. The page is one `index.html` with the Firebase SDK (12.19.0, compat builds) inlined.

**Backend:** Firebase project `tidekin`, Realtime Database in Singapore, anonymous sign-in. This web config is public by design; the database rules protect it:

```js
const FIREBASE_CONFIG = {
  apiKey: "AIzaSyCa_di7zsySnKivCwCOm0XTfvSb6E6V8Fs",
  authDomain: "tidekin.firebaseapp.com",
  databaseURL: "https://tidekin-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "tidekin",
  storageBucket: "tidekin.firebasestorage.app",
  messagingSenderId: "935072531861",
  appId: "1:935072531861:web:e4dcd2327ed7cdfccfa29c"
};
```

**How it works (Slice 1, data under `tk2/`):**

| Path | What | Who writes |
|---|---|---|
| `keeper` | Lease `{tab, key, exp}` taken by transaction; removed automatically when the keeper disconnects | Any player |
| `inbox/{id}` | A player's batch of taps `{k, a:[…], at, n}`, sent every 250 ms | The player |
| `log/{seq}` | The keeper's ordered copy of each batch with its final tick (`at` ≥ keeper tick + 4, never decreasing) | Keeper |
| `beat` | Check code every 20 ticks `{tick, h, wall, kTab, kKey, epoch}`; also the clock for followers | Keeper |
| `save` | Gzip + base64 save every 600 ticks `{z, tick, seq, wall, epoch}`; read only on joining or after a mismatch | Keeper |
| `epoch` | Bumped by a reset; everyone reloads | Admin (`#admin` link) |
| `pres/{tab}` | Presence and finger position, removed on disconnect | Each tab |
| `players/{uid}` | `{name}` (nickname) | Only that player |

- **Followers** run 2 ticks behind the keeper's clock and apply log entries at their tick. If a check code differs, an entry arrives late or out of order, or the follower falls more than 600 ticks behind, it downloads the save and replays the log.
- **Handover:** about 1.8 s when the keeper's tab closes, about 0.5 s when the keeper's phone switches apps (it hands over on purpose). The new keeper loads the latest save, replays the log and catches up from the last check code.
- **Taps** land about 0.7 s after tapping, the same tick on every screen.
- **Database rules** (to paste in Firebase → Realtime Database → Rules once anonymous sign-in is on):

```json
{
  "rules": {
    "tk2": {
      ".read": "auth != null",
      "save":    { ".write": "auth != null", ".validate": "newData.child('z').isString() && newData.child('z').val().length < 400000" },
      "beat":    { ".write": "auth != null" },
      "keeper":  { ".write": "auth != null" },
      "epoch":   { ".write": "auth != null" },
      "log":     { ".write": "auth != null" },
      "inbox":   { ".write": "auth != null", "$id": { ".validate": "newData.child('k').val() === 'u:' + auth.uid" } },
      "pres":    { "$tab": { ".write": "auth != null" } },
      "players": { "$uid": { ".write": "auth != null && auth.uid === $uid", ".validate": "newData.child('name').isString() && newData.child('name').val().length <= 16" } }
    }
  }
}
```

**Free-tier budget** (checked Oct 2026): Firebase Spark gives 10 GB downloaded a month, 100 connections at once and 1 GB stored. It stops rather than bills when exceeded. Taps-only traffic is estimated at about 0.5–3 MB per player-hour; a session panel shows real usage. GitHub Pages allows 1 GB per site, 100 MB per file and about 100 GB of traffic a month (soft limit), for non-commercial use.

**For 3D:** none of this changes. 3D models add to the page's download size (one-time per visitor, cached), not to Firebase traffic.

---

## 6. Fahmi's standing preferences for this project
- HTML/JS in the browser, phone first (portrait), tablets second.
- Lots of randomness and probability; each trait unique and grounded in real research.
- Real multiplayer with friends: one shared world, joining by link and nickname, **no email invites**.
- **No paid services**: everything must fit free tiers.
- **Real art, not code-drawn shapes or emoji.**
- Pokémon-like feel: collecting, rarity, showing off finds.
- Friends are "fierce engagers": always give them something to do, with no player-wide cooldowns.
- Follow his Game Development Principles (in this package): one-sentence goal, one central object, 2 typefaces, colour tokens, a sound for every meaning, feedback on every tap within 16 ms, 48 px touch targets, testing at 5 screen sizes, research and a spec before code.

---

## 7. The 3D version: recommended plan

### 7.1 Architecture: keep the simulation flat, draw it in 3D
- Keep `slice1-sim.js` and the network code **as they are**. The simulation stays a 2D top-down world (x, y in a 300 × 200 pool). The 3D layer only **reads** the state each frame and **sends** taps.
- Map simulation x, y onto the pool floor. Height comes from the renderer: the pool floor heightfield, water level from `tideLevel(t)`, swimmers (shrimp, sculpin) floating above the floor, crawlers (snail, crab) on it.
- Interpolate positions between ticks (the 2D build already did this) so 10 ticks per second looks smooth at 60 fps.
- Use the `step()` events (`hatch`, `born`, `kill`, `flip`, `gull`, `coin`, `lowtide`, `sunrise`) to trigger 3D effects.
- Never let rendering, physics or animation feed back into the simulation. A physics engine may move decorative things (debris bobbing, sand), never animals.

### 7.2 Engine
- **Three.js** is the safe default for a GitHub Pages game: free (MIT), loads from a CDN or a bundle, handles glTF models, instancing and water shaders, and has a WebGPU renderer with a WebGL fallback. The latest release I found is r186 (Sept 2026).
- Alternatives: Babylon.js (more built-in game tooling) or a Godot web export (an editor, but a larger download and a heavier phone load).

### 7.3 Art: real models
The art problem changes shape in 3D: consistent **3D model packs** exist, which 2D sprites didn't. Options, checked Dec 2026:
- **Free (CC0):** Quaternius has a low-poly animated fish pack and a cute monster pack that includes a crab; Kenney has CC0 packs. CC0 coverage of snails and shrimp is thin, and styles may not match.
- **Paid, about USD 30:** several marketplaces sell low-poly animated sea-life packs with a crab, fish and more in one consistent style. This breaks the "no paid services" rule only as a one-time asset purchase, so it is Fahmi's call.
- **AI image-to-3D tools** can turn one concept image into a model. Quality varies; good for a style test.
- Whatever the source, models should be **glTF/GLB**, under about 3,000 triangles each for phones, with simple swim/walk loops.

**Showing genes on 3D models** (the key fix from lesson 1):

| Gene | 3D expression |
|---|---|
| Size | Scale the model |
| Speed | Animation playback speed and a slimmer body (morph target if available) |
| Shell | Shell thickness morph, ridges, a darker rim |
| Heat tolerance | Body colour from cool to warm |
| Appetite | Body roundness morph |
| Pattern | 4 texture variants: plain, spotted, striped, banded |
| Shiny | Iridescent material (shifting colour by view angle) plus sparkle particles |
| Owner | A small coloured tag or a thin outline glow, **not** a disc under the animal |

### 7.4 Scene and camera
- A rock pool seen from a tilted top-down camera (about 50–60°), pinch to zoom, drag to pan, tap an animal to focus.
- Water surface with refraction and moving light patterns on the floor; the waterline visibly falls at low tide and exposes the shallows' upper edge.
- Zones readable by look: dark rocky crevice, bright sandy shallows, foamy surf with waves rolling in.
- Day and night lighting from `dayPhase(t)`; at night, glowing plankton trails when animals move.
- Bloom: the water turns green and murky. Low oxygen: animals rise to the surface, with bubbles.
- Gull: a large shadow sweeps across the pool, then the bird dives. Tapping it shows hits.
- Egg case: drops with a splash, wobbles, cracks open, rarity-coloured burst; a shiny gets a full-screen banner.

### 7.5 Phone performance budget
- 150 animals at 60 fps on a mid-range phone: use **instanced meshes** per species and pattern, or at most about 100 draw calls.
- Shadows: one directional light at a small shadow-map size, or baked contact shadows.
- Cap the device pixel ratio at 2. Pause rendering when the tab is hidden (the simulation keeps its own timer).
- Total download under about 30 MB for the first visit, using compressed glTF and KTX2/Basis textures.

### 7.6 Hosting the 3D build
- GitHub Pages still works: 1 GB per site, 100 MB per file. 3D needs separate `.glb` and texture files, so the "single HTML file" principle gives way to a small folder. Note it as a deliberate exception.
- Keep Firebase as is.

### 7.7 Suggested 3D milestones
1. **Look test:** one pool, the 4 species with gene variations, water and tide, egg hatch, shiny. No network. Fahmi approves the look on his tablet before anything else.
2. **3D Slice 1:** connect the existing simulation and network; all 7 actions in 3D; same check-code proofs.
3. **Spec features:** creature cards (rendered from the 3D models), Creature Book, seasons, daily summary, sound.
4. **Polish:** accessibility, reduced motion, performance on a slowed phone, 5 screen sizes.

---

## 8. Platform notes (GitHub Pages, Oct 2026)
- Static files only. Everything runs on the visitor's device: WebGL/WebGPU, WebAssembly, Web Workers, camera, offline install (service worker).
- Limits: 1 GB per site, 100 MB per file, about 100 GB a month traffic (soft), about 10 builds an hour (unless deployed by your own Actions workflow), no server code, no custom headers (a service-worker shim can add the headers needed for multi-threaded WebAssembly), public repo on a free account.
- Shared state between players needs an outside service. Tidekin uses Firebase.

---

## 9. Open questions
1. **Setting:** rockpool (as built) or microscope drop (look test)? 3D model packs favour the rockpool; the microscope look needs no art at all but was code-drawn, which Fahmi distrusted. Decide before the 3D look test.
2. **Art source:** free CC0 mix, a one-time paid pack, or AI-generated models.
3. **Species count for 3D Slice 1:** keep the 4, or start with more of the 12.
4. **Seasons:** keep running when nobody visits for days, or stay paused (paused is the current default)?
5. **Score rule:** sunrise (current build) versus midnight (spec decisions table, older).
6. **Balance:** crabs dominate, snails get scarce; re-tune after a real group session.
7. Spec decisions still marked Proposed: name, species names, start, loss, season, pool clock, rare odds (spec says 1 in 1,000; Slice 1 uses about 1 in 500), screens, online features, species release.

---

## 10. Files in this package

| File | What it is |
|---|---|
| `TIDEKIN_HANDOFF.md` | This file |
| `spec/Tidekin-Game-Spec-v0.1.md` | The full game spec (converted from the Claude doc, rev 24) |
| `docs/Game_Development_Principles.md` | Fahmi's principles: the standard every game is held to |
| `builds/tidekin-slice1-index.html` | **Latest live build** (Slice 1, as uploaded to GitHub Pages) |
| `src/slice1-sim.js` | Slice 1 simulation, extracted from that build (deterministic; keep) |
| `src/slice1-app.js` | Slice 1 network + 2D interface, extracted from that build |
| `src/slice1-template.html` | Slice 1 page shell (CSS + markup) without the Firebase SDK |
| `src/online-test-net.js`, `src/online-test-template.html` | First Firebase test (`tk1/`): simpler protocol that sends full saves every 5 s. Its simulation is the one inside `builds/tidekin-sync-artifact.html` |
| `builds/tidekin-sync-artifact.html` | The earlier test built on Claude's artifact database |
| `builds/tidekin-microscope.html` | Microscope look test (single file; open in any browser) |
| `builds/tidepool-genes-v1.html` | The original big single-player game: 12 species, 144 genes, events, live data |
| `src/slice1-sim-early.js`, `src/slice1-app-early.js` | Earlier Slice 1 drafts (before balance tuning); kept for reference only |
| `screenshots/` | Phone and tablet screenshots from testing (14 Oct 2026) |

Appendices A–C at the end are extracted from `tidepool-genes-v1.html`: the 12 species, all 144 genes and the 15 events.

---

## Sources
- Firebase pricing: https://firebase.google.com/pricing
- GitHub Pages limits: https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
- Three.js r186 release (Sept 2026): https://cgworld.jp/flashnews/01-202610-Threejs-r186.html
- Quaternius low-poly animated fish (CC0): https://quaternius.itch.io/lowpoly-animated-fish
- Quaternius textured cute monster pack, includes a crab (CC0): https://opengameart.org/node/126987
- Example paid sea-life pack with crab, about USD 30: https://www.cgtrader.com/3d-models/animal/fish/low-poly-and-realistic-sea-life-animated
- Kenney Fish Pack (CC0, 2D): https://kenney.nl/assets/fish-pack


---

## Appendix A — The 12 species of v1

Zone is the shore height band each species lives in (0 = lowest, 1 = highest). Numbers after prey are preference weights.

| Code | Card name | Species | Scientific name | Zone (0 low–1 high shore) | Eats | Blurb |
|---|---|---|---|---|---|---|
| star | Star | Ochre Sea Star | *Pisaster ochraceus* | 0.04, 0.42 | mussel 1.0, barnacle 0.45, tegula 0.6, limpet 0.4, whelk 0.3, urchin 0.12 | The original keystone predator. Remove it and mussels monopolise the rock. |
| mussel | Mussel | California Mussel | *Mytilus californianus* | 0.26, 0.6 | — | The competitive dominant for space — held in check by stars and storms. |
| barnacle | Barnacle | Acorn Barnacle | *Balanus glandula* | 0.4, 0.78 | — | Glued head-down to the rock, kicking food into its mouth with its legs. |
| whelk | Whelk | Dogwhelk | *Nucella* | 0.3, 0.75 | barnacle 1.0, mussel 0.8, limpet 0.1 | A drilling predator that learns: experience changes how and what it hunts. |
| limpet | Limpet | Owl Limpet | *Lottia gigantea* | 0.4, 0.8 | — | A territorial gardener that farms its own algal lawn and returns to the same scar. |
| tegula | Turban | Black Turban Snail | *Tegula funebralis* | 0.28, 0.68 | — | The snail that runs from sea stars — detaching and rolling downhill if it has to. |
| anemone | Anemone | Aggregating Anemone | *Anthopleura elegantissima* | 0.12, 0.56 | — | Clone armies with warriors, scouts and reproductives fighting border wars. |
| nudi | Nudibranch | Shag-rug Nudibranch | *Aeolidia papillosa* | 0.08, 0.55 | anemone 1.0 | A sea slug that eats anemones and steals their stinging cells for its own armour. |
| hermit | Hermit | Blueband Hermit Crab | *Pagurus samuelis* | 0.12, 0.6 | — | Lives in dead snails\' shells and forms orderly queues to trade up. |
| urchin | Urchin | Purple Sea Urchin | *Strongylocentrotus purpuratus* | 0.0, 0.34 | — | A grazer that can bore into rock and, unchecked, strip the pool bare. |
| sculpin | Sculpin | Tidepool Sculpin | *Oligocottus maculosus* | 0.0, 0.9 | barnacle 0.15, tegula 0.2, limpet 0.15, nudi 0.3, hermit 0.2 | A colour-changing fish that homes to its own pool and can breathe air. |
| crab | Rock crab | Red Rock Crab | *Cancer productus* | 0.0, 0.48 | mussel 0.9, tegula 0.8, whelk 0.6, hermit 0.5, barnacle 0.25, limpet 0.25, urchin 0.3, nudi 0.15, sculpin 0.1 | A shell-crushing predator in an evolutionary arms race with snails and mussels. |

## Appendix B — All 144 genes of v1

Inheritance: add = additive, codom = co-dominant, dom = dominant, rec = recessive, over = overdominant (heterozygote advantage; some homozygotes lethal).

| Group | Gene | Name | Inheritance | Range | What it does |
|---|---|---|---|---|---|
| Shared (all species) | size | Adult size | add | 0.65–1.55 | Bigger bodies resist crushing, drying and waves, but cost more to run. |
| Shared (all species) | growth | Growth rate | add | 0.5–1.7 | Fast growers mature sooner and age faster (shorter life). |
| Shared (all species) | longevity | Longevity | add | 0.6–1.5 | Maximum lifespan. Somatic maintenance is a small energy tax. |
| Shared (all species) | metab | Metabolic thrift | add | 0.75–1.3 | Lower resting burn — but thrifty bodies move and feed slower. |
| Shared (all species) | thermal | Heat tolerance | add | -4–6 | Shifts the upper thermal limit (°C). Decides who survives midday low tides. |
| Shared (all species) | desic | Desiccation tolerance | add | 0–1 | Resistance to drying out while emersed at low tide. |
| Shared (all species) | hsp | Heat-shock response | add | 0–1 | Plastic: heat exposure induces heat-shock proteins, temporarily raising heat tolerance. |
| Shared (all species) | fecund | Fecundity vs egg size | add | 0.5–2.0 | More, smaller offspring (higher count, lower survival per larva) or fewer, bigger ones. |
| Shared (all species) | maturity | Age at maturity | add | 0.6–1.5 | Breeding early vs growing first. |
| Shared (all species) | mutator | Mutation rate | add | 0.25–3.0 | DNA-repair investment. Sloppy repair saves energy and raises mutation rate (evolvability). |
| Shared (all species) | immune | Immunity | add | 0–1 | General resistance to infection. |
| Shared (all species) | salinity | Salinity tolerance | add | 0–1 | Survives rain-freshened or evaporating high pools. |
| Shared (all species) | acid | Acidification tolerance | add | 0–1 | Keeps shell-building and behaviour working when pH drops. |
| Shared (all species) | hue | Pigment hue | add | 0–1 | Body hue. Matters for camouflage against algae, rock or coralline crust. |
| Shared (all species) | melanin | Pigment darkness | codom | 0–1 | Dark bodies block UV but absorb heat in the sun. |
| Shared (all species) | bold | Boldness | add | 0–1 | Bold animals forage in the open; shy ones lose food but avoid predators. |
| Shared (all species) | senses | Perception range | add | 0.6–1.6 | How far food, mates and danger can be sensed. |
| Shared (all species) | speed | Locomotion | add | 0.6–1.6 | Crawling/swimming speed (neutral in fully sessile species). |
| star | ef1a | EF1A insertion | over | 0–1 | Real Pisaster polymorphism: homozygous insertion is lethal, but heterozygotes resist sea star wasting disease. |
| star | arms6 | Six-arm mutation | rec | 0–1 | Recessive extra ray: more pull force and speed, more upkeep. |
| star | orange | Orange morph | rec | 0–1 | Recessive orange colour morph (purple is dominant). Orange carotenoids add a little UV protection. |
| star | stomach | Stomach eversion | add | 0.6–1.6 | Digests prey outside the body — faster eversion = shorter handling time. |
| star | tubefeet | Tube-foot pull force | add | 0.6–1.6 | Prying force to open large mussels (big mussels have a size refuge). |
| star | preypref | Prey preference | add | 0–1 | 0 = mussel specialist, 1 = turban-snail & limpet hunter. |
| star | stealth | Cue masking | add | 0–1 | Emits less chemical cue, so snails and limpets detect it later. |
| star | regen | Arm regeneration | add | 0–1 | Regrows lost arms after crab attacks or storms. |
| star | emersion | Air-exposure tolerance | add | 0–1 | Stars rarely leave water; this lets them keep foraging as the tide drops. |
| star | spawnsync | Spawning synchrony | add | 0–1 | Spawning in sync with neighbours raises fertilisation odds. |
| star | appetite | Aggregation feeding | add | 0–1 | Joins feeding aggregations on mussel beds. |
| mussel | byssus | Byssal thread strength | add | 0.4–1.6 | Anchors against storm waves. Weak threads = washed away. |
| mussel | shell | Shell thickness | add | 0.5–1.6 | Baseline armour against drilling whelks and crushing crabs. |
| mussel | plastic | Predator-induced plasticity | add | 0–1 | Real: whelk scent makes mussels thicken shells (55% longer drilling) at the cost of length growth. |
| mussel | gape | Gaping behaviour | add | 0–1 | Gaping keeps tissues moist at low tide — but oystercatchers stab gaping mussels. |
| mussel | filter | Filtration rate | add | 0.6–1.5 | Water pumped per hour while submerged. |
| mussel | gregar | Gregarious settlement | add | 0–1 | Larvae prefer to settle among adult mussels. |
| mussel | detox | Toxin depuration | add | 0–1 | Clears red-tide toxins (which also poison predators that eat it). |
| mussel | overgrow | Overgrowth | add | 0–1 | Smothers neighbouring barnacles — the space-monopoly trait Paine documented. |
| mussel | spawnmonth | Spawn timing | add | 0–1 | Phase of the spawning season. |
| mussel | darkshell | Blue-black shell | codom | 0–1 | Dark shells heat up faster in the sun. |
| mussel | glycogen | Glycogen reserves | add | 0–1 | Stored energy for starvation during red tides and long emersion. |
| barnacle | plates | Wall-plate thickness | add | 0.5–1.6 | Resists drilling whelks. |
| barnacle | operc | Operculum seal | add | 0–1 | Seals moisture in at low tide. |
| barnacle | reach | Mating reach | add | 0.5–1.8 | Barnacles cross-fertilise only neighbours within reach — an Allee effect. |
| barnacle | cirri | Cirral feeding rate | add | 0.6–1.5 | Plankton caught per beat. |
| barnacle | picky | Cyprid pickiness | add | 0–1 | Real: cyprid larvae settle near adults or old barnacle scars. |
| barnacle | crevice | Crevice preference | add | 0–1 | Real: larvae settle preferentially in cracks and depressions. |
| barnacle | hummock | Crowding growth form | add | 0–1 | Tall hummocks feed better when crowded but snap off in storms. |
| barnacle | brood | Brood size | add | 0.5–1.6 | Larvae per brood. |
| barnacle | white | White reflective shell | dom | 0–1 | Reflects sunlight — cooler at low tide. |
| barnacle | fluor | Shell autofluorescence | add | 0–1 | Real: cyprids may use adult fluorescence as a visual settlement cue. |
| whelk | radula | Drilling radula | add | 0.6–1.6 | Rasping power — drilling speed. |
| whelk | abo | Acid-gland potency | add | 0.6–1.4 | Chemical softening of shell during drilling. |
| whelk | gapetech | Valve-gape technique | rec | 0–1 | Real: some whelks enter mussels between the valves (much faster) — seems genetically constrained. |
| whelk | learn | Learning rate | add | 0–1 | Real: experience cuts drilling time ~27% and shifts diet. |
| whelk | prefsize | Preferred prey size | add | 0.3–1.4 | Small prey are fast; big prey are profitable. |
| whelk | switchy | Diet switching | add | 0–1 | How readily it swaps barnacles for mussels when abundance changes. |
| whelk | klepto | Kleptoparasitism | add | 0–1 | Real: interloper whelks muscle in on prey others are drilling. |
| whelk | lip | Thick shell lip | add | 0.5–1.6 | Armour against crab crushing. |
| whelk | aperture | Narrow aperture | add | 0–1 | Holds water at low tide but means a smaller, weaker foot. |
| whelk | capsule | Egg-capsule investment | add | 0.5–1.6 | Direct developers: juveniles crawl out locally. More yolk = fewer, tougher hatchlings. |
| whelk | nose | Prey-odour sensitivity | add | 0.6–1.6 | Tracks prey by scent in the water. |
| limpet | homing | Homing accuracy | add | 0–1 | Real: returns to its personal home scar before the tide drops. |
| limpet | scarfit | Scar fit | add | 0–1 | Shell margin grown to the rock — a tight seal against drying and pecking. |
| limpet | garden | Territorial gardening | add | 0–1 | Real: owl limpets defend an algal garden (~1000 cm²) around the scar. |
| limpet | ram | Ram force | add | 0.5–1.6 | Bulldozes intruding grazers and settling barnacles. |
| limpet | goethite | Goethite radula | add | 0.6–1.6 | Real: iron-hardened teeth — grazes tougher crusts. |
| limpet | clamp | Foot clamp force | add | 0.6–1.6 | Resists oystercatcher bills and waves. |
| limpet | sexchg | Sex-change size | add | 0.3–1.2 | Real: protandrous — males become female once large and holding a territory. |
| limpet | height | Shell height | add | 0–1 | Tall shells hold water (high zone) but catch waves. |
| limpet | mucus | Mucus trail marking | add | 0–1 | Pheromone trails for homing and territory marking. |
| limpet | predsense | Predator recognition | add | 0–1 | Detects sea-star scent and clamps down or flees. |
| tegula | cuesense | Sea-star cue sensitivity | add | 0–1 | Real: flees waterborne Pisaster cue. Over-sensitive snails waste feeding time on false alarms. |
| tegula | roll | Detach-and-roll escape | dom | 0–1 | Real: lets go and rolls down slopes away from a star. |
| tegula | turn | Foot-raise turn reflex | add | 0–1 | Real: on contact, raises its foot and turns 90° away. |
| tegula | photo | Light avoidance | add | 0–1 | Real: shelters from light — fewer birds and less heat. |
| tegula | cluster | Crevice clustering | add | 0–1 | Clusters in cracks at low tide. |
| tegula | operc | Operculum seal | add | 0–1 | Trapdoor holding water in at low tide. |
| tegula | shell | Shell thickness | add | 0.5–1.6 | Crab-crush and whelk-drill resistance. |
| tegula | kelppref | Drift-kelp preference | add | 0–1 | Real: prefers kelp drift; else grazes turf. |
| tegula | phrobust | Behavioural pH robustness | add | 0–1 | Real: low pH disrupts Tegula escape behaviour — this keeps it working. |
| tegula | zoneshift | Size-shore migration | add | 0–1 | Real: larger snails migrate down-shore. |
| tegula | shellres | Shell durability | add | 0–1 | How intact the shell remains after death — future hermit-crab housing. |
| anemone | acroswitch | Acrorhagi switch | dom | 0–1 | Master gene: without it, no fighting tentacles develop (epistasis). |
| anemone | acro | Acrorhagi density | add | 0.3–1.6 | Stinging battle tentacles used in clone wars. |
| anemone | warrior | Warrior propensity | add | 0–1 | Real: border polyps differentiate into warriors after enemy stings + genetics. |
| anemone | fission | Fission rate | add | 0.4–1.6 | Clonal splitting — builds genetically identical armies. |
| anemone | symb | Zooxanthellae density | add | 0–1 | Photosynthetic symbionts pay rent in sugar — but bleach in heat. |
| anemone | bleachres | Bleaching resistance | add | 0–1 | Keeps symbionts through heat stress. |
| anemone | decor | Shell-fragment decoration | add | 0–1 | Real: collects gravel and shell bits to stay moist at low tide. |
| anemone | tentacle | Tentacle length | add | 0.6–1.5 | Plankton and drifting prey capture. |
| anemone | scout | Scouting mobility | add | 0–1 | Real: small scouts creep into empty space as the tide comes in. |
| anemone | sexual | Sexual spawning | add | 0–1 | Spawning starts brand-new clones (gonochoric: a whole clone is one sex). |
| anemone | nemato | Nematocyst potency | add | 0.5–1.5 | Stinging power. Deters nudibranchs — but potent cells are what they steal. |
| nudi | cnidosac | Cnidosac capacity | add | 0.5–1.6 | Real: stolen stinging cells are stored in cerata tips (kleptocnidae). |
| nudi | selective | Selective storage | add | 0–1 | Real: keeps only the most potent stolen nematocysts. |
| nudi | stingimm | Sting immunity | add | 0–1 | Mucus that stops anemone stings firing while feeding. |
| nudi | apos | Aposematic colour | rec | 0–1 | Bright warning colours. Honest if armed — a deadly bluff if not. |
| nudi | cerata | Cerata autotomy | add | 0–1 | Drops cerata to distract an attacker. |
| nudi | track | Prey tracking | add | 0.6–1.6 | Follows anemone scent. |
| nudi | appetite | Feeding rate | add | 0.6–1.5 | Bites per hour. |
| nudi | ribbon | Egg-ribbon size | add | 0.5–1.6 | Eggs per spawning. |
| nudi | offense | Offensive stinging | add | 0–1 | Real (Glaucus): uses stolen nematocysts to subdue prey faster. |
| hermit | fitpick | Shell-fit pickiness | add | 0–1 | How perfect a shell must be before moving in. |
| hermit | patience | Waiting patience | add | 0–1 | Real: waits by too-big shells for a vacancy chain to start. |
| hermit | queue | Queue orderliness | add | 0–1 | Lines up by size for synchronous vacancy chains. |
| hermit | fight | Shell-fight aggression | add | 0–1 | Evicts smaller crabs from better shells. |
| hermit | claw | Major claw size | add | 0.6–1.5 | Defence and shell fighting. |
| hermit | scavenge | Scavenging nose | add | 0.6–1.5 | Finds carcasses and detritus. |
| hermit | band | Blue antenna bands | codom | 0–1 | Colour polymorphism (visual). |
| hermit | molt | Molt growth | add | 0.6–1.5 | Growth per molt — outgrows shells faster. |
| hermit | naked | Naked tolerance | add | 0–1 | Survival time without a shell. |
| hermit | social | Aggregation | add | 0–1 | Gathers in groups — where vacancy chains happen. |
| urchin | bore | Rock boring | add | 0–1 | Real: Aristotle's lantern drills a pit that shelters it from waves and otters. |
| urchin | cover | Covering behaviour | add | 0–1 | Real: decorates with shell and algae against UV. |
| urchin | lantern | Lantern plasticity | add | 0–1 | Real: starved urchins grow bigger jaws at the expense of gonads. |
| urchin | spine | Spine length | add | 0.5–1.6 | Defence against crabs and otters. |
| urchin | appetite | Grazing appetite | add | 0.6–1.6 | Voracious grazers create barrens. |
| urchin | drift | Drift-kelp trapping | add | 0–1 | Catches drifting kelp with spines and tube feet. |
| urchin | aggreg | Feeding-front aggregation | add | 0–1 | Moves in grazing fronts. |
| urchin | gonad | Gonad allocation | add | 0.4–1.6 | Energy to eggs vs body. |
| urchin | grip | Tube-foot grip | add | 0.6–1.5 | Holds on in surf. |
| urchin | green | Green morph | rec | 0–1 | Recessive green colouration (visual, camouflage on algae). |
| sculpin | homing | Pool homing | add | 0–1 | Real: returns to its own pool every time the tide falls. |
| sculpin | chroma | Colour-change speed | add | 0–1 | Real: rapid camouflage colour change. |
| sculpin | chromarange | Colour range | add | 0–1 | How far colour can shift from its base. |
| sculpin | airbreath | Aerial respiration | add | 0–1 | Real: breathes air when stranded under rocks. |
| sculpin | freeze | Freeze vs flee | add | 0–1 | Real: first instinct is to freeze; if camouflage fails, freezing is fatal. |
| sculpin | smell | Predator odour detection | add | 0.5–1.5 | Real: smells predatory greenlings and crabs. |
| sculpin | dart | Burst speed | add | 0.6–1.6 | Flash-dart to the next hiding place. |
| sculpin | cirri | Head cirri | rec | 0–1 | Recessive fleshy tufts that break up the outline. |
| sculpin | guard | Egg guarding | add | 0–1 | Stays with eggs: better hatching, less feeding. |
| sculpin | diet | Diet breadth | add | 0–1 | Eats juvenile snails/limpets too, not just amphipods. |
| sculpin | warm | Warm-pool tolerance | add | 0–1 | Real: tolerates warmer high-shore pools than other sculpins. |
| crab | crusher | Crusher claw force | add | 0.6–1.6 | Cracks shells. The arms race against mussels and snails. |
| crab | molar | Claw molar teeth | add | 0.5–1.5 | Focuses force — shorter handling. |
| crab | nocturnal | Nocturnality | add | 0–1 | Forages at night when gulls are asleep. |
| crab | hide | Rock hiding | add | 0–1 | Wedges under boulders at low tide. |
| crab | moltfreq | Molt frequency | add | 0.5–1.5 | Grows faster but spends more time soft and vulnerable. |
| crab | scavenge | Scavenging | add | 0–1 | Eats carcasses. |
| crab | persist | Handling persistence | add | 0–1 | Keeps working on a tough shell instead of giving up. |
| crab | carapace | Carapace thickness | add | 0.5–1.5 | Armour against otters and gulls. |
| crab | hermitpref | Hermit-crab specialist | add | 0–1 | Learns to pull hermits from shells. |
| crab | autotomy | Limb autotomy | add | 0–1 | Drops a leg to escape. |
| crab | aggro | Aggression | add | 0–1 | Fights and cannibalises molting crabs. |

## Appendix C — The 15 events of v1

| Event | What happens |
|---|---|
| 🌊 Winter storm | Huge surf rips sessile animals off the rock and throws in shells and drift kelp. |
| 🔥 Atmospheric heatwave | Air temperature +9°C. Deadly when low tide falls at midday. |
| ♨️ Marine heatwave | Sea surface temperature climbs +3.5°C for days — wasting disease accelerates. |
| 🟥 Red tide | A harmful algal bloom: filter feeders accumulate toxins — and poison whatever eats them. |
| 🦠 Wasting outbreak | Sea star wasting disease enters the pool. Warm water speeds it; EF1A heterozygotes resist. |
| 🌧 Downpour | Freshwater floods isolated high pools — salinity crashes. |
| 🐦 Oystercatcher visit | Hunts limpets and mussels at low tide (limpets ~half its diet). |
| 🕊 Gull flock | Gulls pick off stranded sculpins, exposed crabs and shell-less hermits. |
| 🦦 Sea otter | Dives at high tide for urchins and crabs. Deep burrows help. |
| 🐙 Octopus raid | A night hunter that loves crabs and hermits. |
| 🌀 Upwelling pulse | Cold nutrient-rich water: plankton blooms and a wave of larvae arrives. |
| 🧪 Low-pH upwelling | Corrosive water: shell-building costs more and turban snails lose their escape reflex. |
| 🪵 Drift log | A storm-tossed log batters a swath of rock bare — fresh space for settlers. |
| 🌕 King tide | Extreme spring tides expose the low zone and flood the splash zone. |
| ❄️ Cold snap | Freezing nights. High-shore animals risk freezing at low tide. |
