# 🛰️ Satellite Orbit Explorer

A from-scratch Python orbit propagator that takes real satellite orbital elements from CelesTrak, propagates them with a **Keplerian two-body model** over 24 hours, and compares four navigation-related satellites in very different orbits: LEO, MEO, GEO and inclined geosynchronous.

Built for the hands-on Session 3 workshop (Challenge 3) of **GNSS Academy's Space Career Week — Fall 2026 (SCW26)**.

![24-hour ground tracks](images/ground_tracks.png)

---

## Satellites compared

| Satellite | Orbit type | Role |
|---|---|---|
| **PULSAR-0** | LEO, sun-synchronous | Xona Space Systems LEO-PNT demonstrator |
| **GSAT0225 (GALILEO 29)** | MEO | Galileo navigation satellite |
| **SES-5** | GEO | Telecom satellite hosting an EGNOS payload |
| **QZS-2 (MICHIBIKI-2)** | Inclined geosynchronous (IGSO), elliptical | Japan's Quasi-Zenith Satellite System |

## How it works

No orbit library: every step is implemented directly with NumPy. The pipeline has eight stages:

1. **Configuration**: physical constants (μ, R⊕, ω⊕), a 24 h window and a 5 s time step.
2. **Load orbital elements** in CelesTrak OMM/JSON format, from the embedded snapshot, a live download or the workshop's JSON files.
3. **Extract Keplerian parameters**: semi-major axis from mean motion via Kepler's third law, $a = (\mu / n^2)^{1/3}$.
4. **Common time window**: 17,281 samples per satellite, from 00:00 UTC on the day of the newest element set.
5. **Propagation** (the core):
   - mean anomaly $M(t) = M_0 + n \Delta t$
   - Kepler's equation $M = E - e\sin E$, solved with **Newton–Raphson**
   - true anomaly and radius $r = a(1 - e\cos E)$
   - perifocal → **ECI** using RAAN, inclination and argument of perigee
   - ECI → **ECEF** using Greenwich Mean Sidereal Time, then geocentric latitude and longitude
   - orbital speed from the **vis-viva** equation $v = \sqrt{\mu (2/r - 1/a)}$
6. **Orbit summary**: perigee and apogee, altitude, period, revolutions per day, speed range and latitude/longitude coverage.
7. **Plots**: ground tracks, speed and radius over time, and 3-D orbits in the inertial frame.
8. **KML export**: ground tracks with altitude for viewing in Google Earth.

## Results

Propagation window: **30 Nov 2026 00:00 UTC → 1 Dec 2026 00:00 UTC** (CelesTrak elements downloaded 1 Dec 2026).

| | PULSAR-0 | GALILEO 29 | SES-5 | QZS-2 |
|---|---|---|---|---|
| Inclination [deg] | 97.484 | 55.234 | 0.047 | 39.179 |
| Eccentricity | 0.000242 | 0.000165 | 0.000219 | 0.075878 |
| Mean altitude [km] | 502.5 | 23,222.1 | 35,786.5 | 35,780.6 |
| Perigee / apogee radius [km] | 6,879.0 / 6,882.3 | 29,595.4 / 29,605.2 | 42,155.4 / 42,173.9 | 38,959.8 / 45,357.6 |
| Period [h] | 1.578 | 14.078 | 23.935 | 23.930 |
| Revolutions / 24 h | 15.211 | 1.705 | 1.003 | 1.003 |
| Speed range [km/s] | 7.609 – 7.613 | 3.669 – 3.670 | 3.074 – 3.075 | 2.850 – 3.318 |
| Latitude coverage [deg] | ±82.52 | ±55.23 | ±0.05 | ±39.18 |

| Question | Answer |
|---|---|
| Closest to a polar orbit | PULSAR-0 |
| Closest to an equatorial orbit | SES-5 |
| Most circular orbit | GSAT0225 (GALILEO 29) |
| Greatest distance from Earth | QZS-2 (MICHIBIKI-2) |
| Most revolutions in 24 h | PULSAR-0 |
| Largest change in orbital speed | QZS-2 (MICHIBIKI-2) |

### Findings

- **PULSAR-0** (LEO, i ≈ 97.5°) is in a near-polar, sun-synchronous orbit. At about 15.2 revolutions per day, its ground track sweeps the whole globe and reaches both polar regions.
- **GALILEO 29** (MEO, about 23,200 km altitude, i ≈ 55°) completes about 1.7 revolutions per day. Its orbit is very nearly circular, which navigation needs for stable geometry.
- **SES-5** (GEO, i ≈ 0°) turns with the Earth, so its ground track stays almost at one point on the equator (about 5°E). That makes it ideal for EGNOS and telecom coverage of a fixed region.
- **QZS-2** (IGSO, e ≈ 0.076, i ≈ 39°) traces the asymmetric figure-8 over Japan and Australia. Its eccentricity gives it the greatest distance from Earth (apogee ≈ 45,400 km) and the largest speed variation of the four.

### Orbital speed and radius over the day

![Orbital speed and radius](images/speed_and_radius.png)

QZS-2's eccentric orbit shows up clearly: its distance swings by about 6,400 km while its speed varies by about 0.47 km/s, fastest at perigee and slowest at apogee, just as the vis-viva equation predicts. The three near-circular orbits stay flat.

### Orbits in the inertial (ECI) frame

<p align="center"><img src="images/orbits_3d_eci.png" width="560" alt="3-D orbits in ECI"></p>

## Run it yourself

```bash
git clone https://github.com/iredia115/satellite-orbit-explorer.git
cd satellite-orbit-explorer
pip install -r requirements.txt
jupyter notebook notebooks/Satellite_Orbit_Explorer.ipynb
```

Data source options, set in Stage 1 of the notebook:

| Setting | Data used |
|---|---|
| default | CelesTrak elements embedded in the notebook (downloaded 1 Dec 2026) |
| `LIVE_DATA = True` | Fresh elements downloaded from CelesTrak |
| `INPUT_DIR = "orbit_inputs/"` | The workshop ZIP's JSON files (10 Nov 2026 snapshot) |

To view the tracks in 3-D, open [`outputs/ground_tracks_ecef.kml`](outputs/ground_tracks_ecef.kml) in Google Earth. Running the notebook writes a fresh copy next to it.

## Model limitations

A pure two-body Keplerian propagation of mean (SGP4-fitted) elements ignores J2 oblateness, atmospheric drag, third-body gravity and solar radiation pressure. Positions therefore drift by kilometres over a day. That's fine for exploring orbit geometry, but not for precise navigation, which needs SGP4 or Precise Orbit Determination.

## Project structure

```
satellite-orbit-explorer/
├── notebooks/
│   └── Satellite_Orbit_Explorer.ipynb   # full pipeline, with outputs
├── images/                              # figures generated by the notebook
│   ├── ground_tracks.png
│   ├── speed_and_radius.png
│   └── orbits_3d_eci.png
├── outputs/
│   └── ground_tracks_ecef.kml           # Google Earth export
├── requirements.txt
├── LICENSE
└── README.md
```

## Acknowledgements

- GNSS Academy for the Space Career Week Fall 2026 workshop and challenge
- [CelesTrak](https://celestrak.org) for the orbital element data

## Author

**Erhabor Iredia**, Mechanical Engineering, University of Lagos
