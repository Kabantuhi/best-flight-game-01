# LANGIT MERAH — Ring Run over the Spice Coast

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![make.fun rank](https://make.fun/badge/best-flight-game-20261219-1200/Kabantuhi/best-flight-game-01/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![make.fun reward](https://make.fun/badge/best-flight-game-20261219-1200/Kabantuhi/best-flight-game-01/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

A complete flight game in the browser: pilot a red seaplane at golden hour
over a volcanic archipelago, thread 12 glowing sky rings, then land on the
lit island runway before fuel and daylight run out.

**12 sky rings · volcanic island with lava and smoke · lighthouse with a
sweeping beam · rice-terrace and harbour-town islands · sailboats, birds,
crosswind · full lit instrument panel**

## The game

- **Chase view** over recognisable terrain: jungle islands, rice terraces,
  harbour towns with red roofs, a smoking volcano, a striped lighthouse and
  the destination runway with threshold stripes and edge lights.
- **12 rings** on a winding course. Dead-centre hits score 300, edge hits
  180. A compass arrow and distance readout always point to the next ring.
- **Real flight feel**: bank, climb, throttle, stall sink at low speed,
  crosswind that pushes you off line, sea contact that damages the hull.
- **Lit instruments**: compass strip with heading, speed and altitude tapes,
  artificial horizon, RPM / fuel / hull gauges, throttle lever and a live
  coast chart minimap showing every ring and the runway.
- **Sound, all synthesised**: engine note follows the throttle, wind rush
  follows airspeed, chimes mark ring hits. No audio files, no network.
- Title screen, pause, win and crash screens with full flight statistics,
  persistent best score.

## Controls

- **Mouse or Arrow keys / A D** — bank and climb
- **Hold Shift or mouse button** — throttle up · **C** — throttle down
- **P** pause · **M** mute · **Enter** take off / fly again

## Play

Static files, no build step. Serve `game/` with any static server:

```
node serve.ts        # then open http://localhost:8080
```

Or open `game/index.html` directly in a desktop browser. It plays offline
with no network request: the whole game is one self-contained file.
