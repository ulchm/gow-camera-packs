# GOW Camera Packs

Free camera sets for iRacing, built for the [Global Open Wheel](https://globalopenwheel.com)
league's race broadcasts and shared for anyone to use: on your own streams, your
league's broadcasts, your replays. Licensed [CC BY 4.0](LICENSE): use them, change
them, put them on air; just credit GOW.

| | | |
|---|---|---|
| ![GOW TV](previews/mexicocity/gow-tv.jpg) GOW TV | ![Gopher cam](previews/mexicocity/gopher-2695.jpg) Gopher cam | ![Gopher cam, overhead](previews/mexicocity/gopher-1338-overhead.jpg) ...and the car goes over it |
| ![Wall cam](previews/mexicocity/wall-cam.jpg) Wall cam | ![Face cam](previews/mexicocity/face-cam.jpg) Face cam | ![Front low](previews/mexicocity/front-low.jpg) Front low |
| ![Drone](previews/mexicocity/drone.jpg) Drone | ![Low chase](previews/mexicocity/low-chase.jpg) Low chase | ![Shoulder cam](previews/mexicocity/shoulder-cam.jpg) Shoulder cam |

## What's in a pack

**Track files** (`cameras/tracks/<track>/<config>/gow.cam`, or `cameras/tracks/<track>/gow.cam`
for a track with one layout) hold iRacing's own cameras, untouched, plus our groups:

- **GOW TV**: our own trackside set. Tracking cameras placed from a driver's real laps,
  every position checked from replays so no tree, fence or grandstand gets between the
  lens and the car, and handed from one to the next all the way round the lap. Where a
  track has the spots for them it also has **gopher cams** (a lens in the road on the
  racing line, the car drives straight over it) and **wall cams** (low on a wall the
  cars run close to).
- **GOW Pit** (where a track has it): tracking cameras down the pit lane, placed where the
  pit wall and its fence don't hide the cars as they come in close to the wall, and where
  every stop is seen from the front.
- **GOW Low Chase**: low behind the car.
- **GOW Front Low**: low in front, looking back as the car charges at the lens.
- **GOW Drone**: high behind, following.

**Car files** (`cameras/cars/<car>/gow.cam`) are optional and per car, for every track.
The sim gives a car nine fixed camera slots, so ours re-mount two of them and leave the
rest stock.

## Tracks

| Track | Config | Folder | What's ours | Updated |
|---|---|---|---|---|
| Autódromo Hermanos Rodríguez (Mexico City) | Grand Prix Historic | `mexicocity/gphistoric` | GOW TV (18 cameras, with gophers at 1338, 2040 and 2695 m and a wall cam at the Peraltada turn-in), GOW Low Chase, GOW Front Low, GOW Drone | 2026-10-08 |
| Autódromo José Carlos Pace (Interlagos) | Grand Prix | `interlagos/gp` | GOW TV (18 cameras, with gophers at 495 m, at the bottom of the drop from turn 1, and 3045 m, at the bottom of Mergulho, and wall cams at Descida do Lago and the Bico de Pato approach), GOW Low Chase, GOW Front Low, GOW Drone | 2026-10-12 |
| Miami International Autodrome | Grand Prix | `miami/gp` | GOW TV (25 cameras: 21 trackside, gophers at 1000 m, on the run to the esses, and in the turn 11 braking zone, and wall cams on the turn 1 and turn 17 approaches, where the cars brake within a metre or two of the barrier), GOW Low Chase, GOW Front Low, GOW Drone | 2026-10-22 |
| Autodromo Enzo e Dino Ferrari (Imola) | Grand Prix | `imola/gp` | GOW TV (22 cameras: 18 trackside and four gophers: in the Tamburello inside kerb, at the bottom of the drop into Acque Minerali, in the Acque Minerali exit kerb and in the Rivazza braking zone at the foot of the hill; no wall cam, as Imola's run-off keeps every barrier well away from the cars), GOW Low Chase, GOW Front Low, GOW Drone | 2026-10-26 |
| Circuit of the Americas | Grand Prix | `cota/gp` | GOW TV (30 cameras: 26 trackside and four gophers: in the turn 1 inside kerb at the top of the hill, in the turn 9 exit kerb, and in the turn 12 and turn 20 braking zones; no wall cam, as COTA's run-off keeps every barrier well away from the cars), GOW Low Chase, GOW Front Low, GOW Drone | 2026-11-02 |
| Mount Panorama Circuit (Bathurst) | One layout | `bathurst` | GOW TV (32 cameras, all trackside for now, handing the car round from Hell Corner up the Mountain, over Skyline and back down Conrod), GOW Low Chase, GOW Front Low, GOW Drone | 2026-11-10 |
| Nürburgring | Grand Prix | `nurburgring/gp` | GOW TV (26 cameras: 22 trackside and four gophers: in the YOKOHAMA-Kurve and AMG Arena kerbs, at the Goodyear-Kehre hairpin apex and in the Veedol-Schikane kerb; no wall cam), GOW Pit (three cameras: high on the pit wall at the entry, at the end of the lane looking back up it, and on the exit road), GOW Low Chase, GOW Front Low, GOW Drone | 2026-11-16 |
| Autodromo Internazionale del Mugello | Grand Prix | `mugello/gp` | GOW TV (27 cameras: 25 trackside and two gophers, one in each kerb of the Biondetti chicane, where the cars hop the kerbs; no wall cam), GOW Pit (three cameras: high on the pit wall at the entry, at the end of the lane looking back up it, and on the exit road), GOW Low Chase, GOW Front Low, GOW Drone | 2026-11-29 |
| Hockenheimring Baden-Württemberg | Grand Prix | `hockenheim/gp` | GOW TV (25 cameras: 23 trackside and two gophers: in the Nordkurve inside kerb at turn 1, and in the inside apex kerb of the fast right-hander before the Sachs Kurve, where the cars cut the kerb hard; no wall cam), GOW Pit (three cameras: high on the pit wall at the entry, at the end of the lane looking back up it, and on the exit road), GOW Low Chase, GOW Front Low, GOW Drone | 2026-12-01 |
| Circuit de Barcelona-Catalunya | Historic (circa '95) | `barcelona/historic` | GOW TV (20 cameras: 19 trackside and a gopher in the apex kerb at turn 2, where the left front wheel runs right past the lens; no wall cam), GOW Pit (three cameras: high on the pit wall at the entry, at the end of the lane looking back up it, and on the exit road; the entry camera has not yet been checked on a car driving into the pits), GOW Low Chase, GOW Front Low, GOW Drone | 2026-12-14 |
| Autódromo Internacional do Algarve (Portimão) | Grand Prix | `algarve/gp` | GOW TV (24 cameras: 22 trackside, with low ones at the foot of the drops looking back up at the crests, and two gophers: in the turn 3 apex kerb and in the turn 6 kerb; no wall cam), GOW Pit (three cameras: high on the pit wall at the entry, at the end of the lane looking back up it, and on the exit road), GOW Low Chase, GOW Front Low, GOW Drone | 2026-12-21 |
| Circuit des 24 Heures du Mans | Bugatti | `lemans/bugatti` | GOW TV (25 cameras: 23 trackside and two gophers: at La Chapelle and on the Blue Esses kerb; no wall cam), GOW Pit (four cameras: the way in from the pit hairpin, the first half of the lane from the pit wall, the stops seen from the end of the lane looking back up it, and the way out under the gantry; the first two have not yet been checked on a car driving into the pits), GOW Low Chase, GOW Front Low, GOW Drone | 2026-12-28 |

Interlagos:

| | | |
|---|---|---|
| ![GOW TV](previews/interlagos/gow-tv.jpg) GOW TV | ![Gopher cam, turn 2](previews/interlagos/gopher-turn2.jpg) Gopher cam at the bottom of the turn 1 drop | ![Gopher cam, turn 2](previews/interlagos/gopher-turn2-over.jpg) ...and the car goes over it |
| ![Gopher cam, Mergulho](previews/interlagos/gopher-mergulho.jpg) Gopher cam at the bottom of Mergulho | ![Wall cam, Bico de Pato](previews/interlagos/wall-cam-bico-de-pato.jpg) Wall cam on the Bico de Pato approach | ![Wall cam, Descida do Lago](previews/interlagos/wall-cam-descida-do-lago.jpg) Wall cam at the Descida do Lago apex |

Miami:

| | | |
|---|---|---|
| ![GOW TV](previews/miami/gow-tv.jpg) GOW TV | ![Gopher cam, 1000 m](previews/miami/gopher-1000.jpg) Gopher cam on the run to the esses | ![Gopher cam, turn 11](previews/miami/gopher-turn11.jpg) Gopher cam in the turn 11 braking zone |
| ![Wall cam, turn 1](previews/miami/wall-cam-turn1.jpg) Wall cam on the turn 1 approach | ![Wall cam, turn 17](previews/miami/wall-cam-turn17.jpg) Wall cam on the turn 17 approach | |

Imola:

| | | |
|---|---|---|
| ![GOW TV](previews/imola/gow-tv.jpg) GOW TV | ![Gopher cam, Tamburello](previews/imola/gopher-tamburello.jpg) Gopher cam in the Tamburello inside kerb | ![Gopher cam, Acque Minerali](previews/imola/gopher-acque-minerali.jpg) Gopher cam at the bottom of the drop into Acque Minerali |
| ![Gopher cam, Acque Minerali exit](previews/imola/gopher-acque-minerali-exit.jpg) Gopher cam in the Acque Minerali exit kerb | ![Gopher cam, Acque Minerali exit](previews/imola/gopher-acque-minerali-exit-over.jpg) ...and the car goes over it | ![Gopher cam, Rivazza](previews/imola/gopher-rivazza.jpg) Gopher cam in the Rivazza braking zone |

COTA:

| | | |
|---|---|---|
| ![GOW TV](previews/cota/gow-tv.jpg) GOW TV | ![Gopher cam, turn 1](previews/cota/gopher-turn1.jpg) Gopher cam in the turn 1 inside kerb | ![Gopher cam, turn 1](previews/cota/gopher-turn1-past.jpg) ...as the car sweeps past it |
| ![Gopher cam, turn 9](previews/cota/gopher-turn9.jpg) Gopher cam in the turn 9 exit kerb | ![Gopher cam, turn 12](previews/cota/gopher-turn12.jpg) Gopher cam in the turn 12 braking zone | ![Gopher cam, turn 20](previews/cota/gopher-turn20.jpg) Gopher cam in the turn 20 braking zone |

Bathurst:

| | | |
|---|---|---|
| ![GOW TV](previews/bathurst/gow-tv.jpg) GOW TV over Skyline, into the Esses | | |

Nürburgring:

| | | |
|---|---|---|
| ![GOW TV](previews/nurburgring/gow-tv.jpg) GOW TV | ![Gopher cam, YOKOHAMA-Kurve](previews/nurburgring/gopher-yokohama-kurve.jpg) Gopher cam in the YOKOHAMA-Kurve kerb | ![Gopher cam, AMG Arena](previews/nurburgring/gopher-amg-arena.jpg) Gopher cam in the AMG Arena exit kerb |
| ![Gopher cam, Goodyear-Kehre](previews/nurburgring/gopher-goodyear-kehre.jpg) Gopher cam at the Goodyear-Kehre apex | ![Gopher cam, Veedol-Schikane](previews/nurburgring/gopher-veedol-schikane.jpg) Gopher cam in the Veedol-Schikane kerb | ![GOW Pit, entry](previews/nurburgring/pit-entry.jpg) GOW Pit: the pit entry, from high on the pit wall |
| ![GOW Pit, stop](previews/nurburgring/pit-stop.jpg) GOW Pit: every stop seen from the end of the lane | | |

Mugello:

| | | |
|---|---|---|
| ![GOW TV](previews/mugello/gow-tv.jpg) GOW TV | ![Gopher cam, Biondetti 1](previews/mugello/gopher-biondetti-1.jpg) Gopher cam at the first Biondetti kerb | ![Gopher cam, Biondetti 2](previews/mugello/gopher-biondetti-2.jpg) Gopher cam in the second Biondetti kerb |
| ![GOW Pit, entry](previews/mugello/pit-entry.jpg) GOW Pit: the pit entry, from high on the pit wall | ![GOW Pit, stop](previews/mugello/pit-stop.jpg) GOW Pit: every stop seen from the end of the lane | |

Hockenheim:

| | | |
|---|---|---|
| ![GOW TV](previews/hockenheim/gow-tv.jpg) GOW TV | ![Gopher cam, Nordkurve](previews/hockenheim/gopher-nordkurve.jpg) Gopher cam in the Nordkurve kerb at turn 1 | ![Gopher cam, fast right](previews/hockenheim/gopher-fast-right.jpg) Gopher cam in the apex kerb of the fast right before the Sachs Kurve |
| ![GOW Pit, entry](previews/hockenheim/pit-entry.jpg) GOW Pit: the pit entry, from high on the pit wall | ![GOW Pit, stop](previews/hockenheim/pit-stop.jpg) GOW Pit: every stop seen from the end of the lane | |

Barcelona:

| | | |
|---|---|---|
| ![GOW TV](previews/barcelona/gow-tv.jpg) GOW TV | ![Gopher cam, turn 2](previews/barcelona/gopher-turn-2.jpg) Gopher cam in the turn 2 apex kerb | ![GOW Pit, stop](previews/barcelona/pit-stop.jpg) GOW Pit: every stop seen from the end of the lane |
| ![GOW Pit, exit](previews/barcelona/pit-exit.jpg) GOW Pit: down the exit road | | |

Algarve:

| | | |
|---|---|---|
| ![GOW TV](previews/algarve/gow-tv.jpg) GOW TV: over the crest into the last corner | ![Gopher cam, turn 3](previews/algarve/gopher-turn-3.jpg) Gopher cam in the turn 3 apex kerb | ![Gopher cam, turn 6](previews/algarve/gopher-turn-6.jpg) Gopher cam in the turn 6 kerb |
| ![GOW Pit, entry](previews/algarve/pit-entry.jpg) GOW Pit: the pit entry, from high on the pit wall | ![GOW Pit, stop](previews/algarve/pit-stop.jpg) GOW Pit: every stop seen from the end of the lane | |

Le Mans Bugatti:

| | | |
|---|---|---|
| ![GOW TV](previews/lemans-bugatti/gow-tv.jpg) GOW TV: out of the Dunlop chicane and up to the bridge | ![Gopher cam, La Chapelle](previews/lemans-bugatti/gopher-la-chapelle.jpg) Gopher cam at La Chapelle | ![Gopher cam, Blue Esses](previews/lemans-bugatti/gopher-blue-esses.jpg) Gopher cam on the Blue Esses kerb |
| ![GOW Pit, stop](previews/lemans-bugatti/pit-stop.jpg) GOW Pit: every stop seen from the end of the lane | ![GOW Pit, exit](previews/lemans-bugatti/pit-exit.jpg) GOW Pit: the way out under the gantry | |

## Cars

| Car | Folder | What's changed |
|---|---|---|
| Super Formula Lights | `superformulalights324` | **Nose** is a face cam (on the nose, looking back at the driver); **Gyro** is high over the driver's shoulder. Every other slot is stock. |

## Install

1. Download this repo (**Code > Download ZIP**) or clone it.
2. Copy its `cameras` folder into `Documents\iRacing\`, merging with what's there. Every
   file is called `gow.cam`, so nothing of yours is overwritten unless you already have a
   `gow.cam` in the same folder.
3. In the sim (a replay, or spectating), open the camera tool with **Ctrl+F12**, click
   **Load Track** (or **Load Car** for a car file), pick `gow.cam` and click **Open**.
4. Pick the GOW groups from the camera list. The sim remembers the last set you loaded
   for each track, so you only do this once.

The files are exported from the 2026 sim (track file version 18, car file version 15).
If an iRacing update changes the format, we'll re-export them here.

## Using them on air

For a director or automation: the group names are `GOW TV`, `GOW Low Chase`,
`GOW Front Low` and `GOW Drone` (plus `GOW Pit` where a track has it: switch to it while
a car is on pit road), and on the car `Nose` (face cam) and `Gyro` (shoulder).
Group numbers change when a set is loaded, so look groups up by name in the session's
`CameraInfo`, never by number. GOW TV hands the car from camera to camera by itself;
switch to it and leave it.

## Credit and licence

Our cameras are [CC BY 4.0](LICENSE). A credit line like this is plenty:

> Cameras: GOW Camera Packs by Global Open Wheel (github.com/ulchm/gow-camera-packs)

Each track file also carries iRacing's own stock cameras, which are iRacing.com's; the
licence covers what we added.

## About GOW

[Global Open Wheel](https://globalopenwheel.com) is an iRacing league racing Super
Formula Lights, with every round broadcast live. We're recruiting:
[globalopenwheel.com](https://globalopenwheel.com).

## Changelog

- **2026-12-28**: Le Mans Bugatti, with gophers at La Chapelle and the Blue Esses and a four-camera GOW Pit group.
- **2026-12-21**: Algarve (Grand Prix), with gophers in the turn 3 and turn 6 kerbs and a GOW Pit group.
- **2026-12-14**: Barcelona-Catalunya (Historic circa '95), with a gopher in the turn 2 apex kerb and a GOW Pit group.
- **2026-12-01**: Hockenheim (Grand Prix), with gophers at the Nordkurve and in the kerb of the fast right before the Sachs Kurve, and a GOW Pit group.
- **2026-11-29**: Mugello (Grand Prix), with a double gopher through the Biondetti chicane and a GOW Pit group.
- **2026-11-16**: Nürburgring (Grand Prix), with the first GOW Pit group.
- **2026-11-10**: Mount Panorama (Bathurst).
- **2026-11-02**: Circuit of the Americas (Grand Prix).
- **2026-10-26**: Imola (Grand Prix).
- **2026-10-22**: Miami (Grand Prix).
- **2026-10-12**: Interlagos (Grand Prix).
- **2026-10-08**: Mexico City (Grand Prix Historic) and the Super Formula Lights car file.
