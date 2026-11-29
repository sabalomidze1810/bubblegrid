# BubbleGrid

**Why did the truck lose GPS?** — CASSINI Hackathon, Team Helix

When a truck's GPS disappears, its tracker can only say one thing: *signal lost*.
A dispatcher can't tell whether it is Kaliningrad interference (no action
needed), a broken tracker (send a mechanic) or a theft in progress with a
pocket jammer (call the police now). BubbleGrid doesn't detect jamming:
trackers already send a jamming flag (Teltonika AVL ID 318). BubbleGrid
explains **why** it is happening by measuring the size of the affected area,
the *bubble*, across anonymous reports from many fleets, and by checking a
few fixed reference **anchors** that verify Galileo **OSNMA** signatures.
A bubble tens of kilometres wide that also hits an anchor is regional
interference: keep driving. A bubble of a few hundred metres at a truck stop,
where one truck goes silent, its neighbours briefly flag jamming and the
anchor 2 km away stays clean, is likely theft: call the police. One truck
silent with nothing unusual around it is likely a fault.

> **All fleet and anchor data in this demo is simulated.**

![Dispatcher screen at 02:12: a parked truck has gone silent at the Kaunas A1 truck stop, the 200 m bubble, the clean anchor 2 km away and the "Likely theft. Call the police." card](docs/dispatcher.png)

*The dispatcher screen in the simulated night: BF-07 has gone silent at
the Kaunas A1 truck stop, two trucks parked beside it flag jamming, the bubble
is about 200 m, and the anchor 2 km away is clean.*

## Run it

Needs Python 3.10 or newer (standard library only) and an internet
connection for the map tiles and fonts.

```
python -m unittest -v          # 24 tests for the rules
python export.py               # classify every 30 s of the night -> web/data/night.json
cd web
python -m http.server          # then open http://localhost:8000
```

On the page, press **D** for the 20-second guided tour (press **Esc** to stop it),
or use **Play**, the timeline, the filter chips and the *Dispatcher / Network view*
toggle. Click a truck, an incident or an anchor (diamond) to see why.

To regenerate the simulated night first: `python generate_data.py`.

## The rules, in plain words

No machine learning: a few readable rules, applied every 30 seconds.
Confidence is only *high*, *medium* or *low*. Every verdict comes with one
action and a short "why we think so".

1. **Likely theft (a truck goes silent).** A truck misses its report while
   trucks within about 1 km of it flag jamming, and nothing farther out is
   jammed. Thieves jam GPS and mobile data together, so the truck itself goes
   quiet and only its neighbours tell us. The neighbours are evidence, not
   suspects. The bubble is the distance to the farthest truck that flagged
   noise. If the nearest anchor is clean, this is not regional interference.
   → *Call the police.*
2. **Regional interference.** Jammed trucks are chained together if they are
   within 60 km of each other. A group wider than 5 km is regional: the
   source is far away and powerful. It is surer when an anchor in the area is
   hit too. → *Keep driving.*
3. **Likely theft (other signs).** Trucks parked for 2+ minutes inside a small
   jammed area (under 5 km), or a truck that drives with the engine on
   (vehicle CAN-bus speed) while its GPS position stays frozen, outside a
   regional area. → *Call the police.*
4. **Never "normal" while jammed.** Any other jammed truck is treated as
   regional (medium if other jamming or a hit anchor is within 100 km,
   otherwise low, "unclear, call the driver"). Trucks that only drove past a
   jammer stay normal and are kept as evidence.
5. **Device fault.** No position fix and no jamming flag while trucks around
   it are fine: likely the tracker or its antenna. A silent truck with no
   jamming around it is also flagged as a possible fault (it may just be out
   of mobile coverage).
6. **Spoofing.** An anchor whose Galileo OSNMA signature check fails, or
   whose GPS and Galileo positions disagree, means signals there are faked.
   Trucks within 10 km that show no jamming flag get *positions untrusted*.

Anchor checks use 1 = passed, 0 = failed, −1 = could not be checked (for
example, the anchor itself is jammed; that is not counted as spoofing).

## The simulated night

One night over Lithuania, 3 Nov 2026, 02:00–02:30, a report every 30 seconds:
50 trucks (15 from "Baltic Freight", whose dispatcher we play, and 35 from
other fleets, shown anonymously) and 10 anchors along the A1, Via Baltica and
around Šiauliai.

| Time | Event |
|---|---|
| 02:05–02:20 | Regional interference in the west (Klaipėda–Šilutė–Tauragė); the Klaipėda anchor is jammed |
| 02:09 | Theft at the A1 truck stop near Kaunas: BF-07 goes silent; X-01 and X-02 beside it flag jamming, one truck passes ~200 m away, and a slow truck drives through the ring and flags jamming for about a minute; the anchor 2 km away stays clean |
| 02:10 | Device fault: BF-12 near Vievis loses its fix with no jamming |
| 02:15–02:25 | Spoofing at Klaipėda port: the anchor's Galileo signatures fail |
| 02:20 | BF-07 reappears, driven away with its GPS position frozen |

The dispatcher page and the tour show two cases only, regional interference
and theft, to make one point: **anchor jammed → regional; anchor clean → theft.**
Fault and spoofing are still classified and tested in Python, but `export.py`
leaves those trucks and the spoofed anchor out of `night.json`, so the page
shows 45 trucks and 9 anchors.

Tracker fields mimic Teltonika: `gnss_status` (AVL 69: 1 = fix, 2 = no fix),
`jamming` (AVL 318: 0 none, 1 warning, 2 critical), ignition, speed and
mobile-network status.

## Repository

```
generate_data.py      simulated night -> data/*.csv (fixed seed)
classifier.py         the rules (plain Python, no ML)
test_classifier.py    24 tests: regional, theft, fault, spoofing, edge cases
export.py             runs the rules for every moment -> web/data/night.json
data/                 night.csv (trucks), anchors.csv, anchor_night.csv
web/index.html        dispatcher screen (MapLibre GL JS); display only, no rules in JS
web/data/             night.json, highways.json, lithuania.json
docs/dispatcher.png   screenshot above
DESIGN-BRIEF.md       visual design brief
HANDOFF.md            team notes: status, next steps, facts to keep correct
```

Map data: NASA Black Marble (NASA GIBS), Esri World Imagery, OpenFreeMap /
OpenMapTiles, © OpenStreetMap contributors, Natural Earth.

> **All fleet and anchor data in this demo is simulated.**
