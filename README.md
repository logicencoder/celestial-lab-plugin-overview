# Celestial Lab

![Celestial Lab space overview with the station model, world map, instruments and space data panels](assets/celestial-lab-desktop.jpg)

[Celestial Lab](https://logicencoder.com/celestial-lab/) is a space observatory in the browser with nine modules: Earth observation, Satellites, People in space, Moon, Space weather, Sun, Launches, Asteroids and Exoplanets, plus a Space overview page that links them. Each module reads its own public source (USGS, NASA, NOAA SWPC, CelesTrak, Launch Library 2, JPL, NASA Exoplanet Archive and others), shows when that source was last updated, and opens on a view chosen from the sidebar.

## Tech stack

| Layer | Technologies |
|---|---|
| Delivery | WordPress plugin in PHP, one shortcode for the whole console |
| Console | JavaScript shell; each view runs in its own frame and the address keeps the module and view, so every view has a link |
| 3D | three.js (globe, Moon, Sun, galaxy, ISS model), loaded from the plugin itself, no CDN |
| Orbits | satellite.js 5.0.0 (SGP4) on CelesTrak element sets |
| Maps and sky | Natural Earth 110 m land, NASA Blue Marble and Black Marble, NASA LROC/LOLA Moon textures, Yale Bright Star Catalogue (stars brighter than magnitude 5) |
| ISS model | NASA glTF model with the Draco decoder |
| Charts | Own SVG and canvas charts, no chart library |
| Astronomy | Own lunar code after Meeus (phases, distance, eclipses, libration), tested against NASA eclipse tables |
| Data | Python collectors fetch the public sources on a schedule, keep a history and publish snapshots to the plugin; the browser reads only the plugin |

## Space overview

The overview page puts one line from every module on one screen: people in space, Kp now, next launch countdown, closest asteroid in lunar distances, last solar flare and the number of confirmed exoplanets. A "World now" map below it shows the latest earthquakes, fires, the aurora oval edge, the ISS position and the next launch pad, each with the age of its source. Nine module cards follow, each with its own headline number and an Open link.

## Earth observation

Live Earth shows earthquakes, natural events, active fires and watched industrial sites on one globe, drawn as photo, map or schematic. Earthquakes come from USGS (magnitude 4.5 and above, filter chips M4.5+, M5+ and M6+, windows 24 h, 7 days and 30 days) and natural events from NASA EONET. Fires come from NASA FIRMS (Suomi NPP, NOAA-20 and NOAA-21), filtered by 6, 12 or 24 hours and by fire radiative power.

![Celestial Lab Live Earth: the globe by day and night with earthquakes, natural events, sea ice and daily fire detections](assets/earth-live.jpg)

Industrial fires watches 2,330 refineries, oil and gas depots, petrochemical plants and power stations. An event opens when a site's 24-hour fire radiative power is more than three times its own 30-day 95th percentile and closes after 48 hours without abnormal heat. A close-up map then shows each 375 m detection square at that site.

![Celestial Lab Industrial fires: watched refineries and gas sites on the world map with active events and events per country](assets/earth-industrial-fires-view.png)

Day & night compares the VIIRS true-colour image (about 13:30 local time) with the Day/Night Band image of the same day (about 01:30), with a slider between them and a 30-day archive. Sea ice plots the NSIDC Arctic and Antarctic extent against the 1981–2010 median and ranks the current calendar day among all years. A Fires panel also lists EU burnt areas from EFFIS for the season.

![Celestial Lab Day and night: the same day as a daytime photo and a night image, split by a slider, with the archive of days](assets/earth-day-night-view.jpg)

![Celestial Lab Sea ice: Arctic and Antarctic maps with the median edge, extent against the median and today's rank](assets/earth-sea-ice-view.png)

## Satellites

![Celestial Lab Live globe: every tracked object at its real altitude, the ISS selected with its orbit, radio frequencies and altitude history](assets/satellites-live-globe.jpg)

The live globe draws every tracked object from the CelesTrak catalogue and recomputes positions with SGP4 every 2 seconds, with pause and playback at ×10, ×100 and ×1000. Objects can be found by NORAD id, COSPAR id or name; the object card shows the element set, catalogue data, altitude history, SatNOGS radio data and the orbit regime.

Passes & sky predicts passes over the visitor's location (browser location or typed coordinates) for the next 24 or 48 hours, with a minimum elevation of 10°, 20° or 30° and a "visible only" filter for passes where the object is sunlit and the Sun is at least 6° below the observer's horizon. Each pass has rise, culmination and set times, its visible window and a brightness estimate; the sky dome draws the tracks over the stars.

![Celestial Lab Passes and sky: the sky dome of the observer, the list of visible passes and the transits of the Sun and the Moon](assets/satellites-passes-sky.png)

Constellations groups the catalogue into named fleets (Starlink, OneWeb, Kuiper, Qianfan, GPS, Galileo and others) with their size, growth, altitude bands and inclination. Decay watch lists the 15 orbits shrinking fastest, drawn on a map with their current position and next orbit, ranked by the mean-motion derivative in the latest element sets. Over Europe lists the objects passing over Europe right now, Board is a sortable table of tracked objects and orbits, and a watchlist of starred satellites stays in the browser and exports to CSV.

![Celestial Lab Constellations: the fleets around the Earth with group sizes, growth, altitude bands and the newest launches](assets/satellites-constellations-view.png)

![Celestial Lab Decay watch: ground tracks of the fifteen fastest decaying orbits with altitude and decay rate](assets/satellites-decay-watch-view.jpg)

## People in space

People in space lists everyone now in orbit by station, using astronaut and expedition data from The Space Devs. The mission timeline shows days in space for each person on the ISS and Tiangong, and provider profiles group crews by agency. Orbit 3D shows the ISS model from NASA, with a switch to the separate source parts.

![Celestial Lab Provider profiles: mission timeline and a card for each astronaut on the ISS and Tiangong](assets/people-provider-profiles.png)

The ground track draws each crewed station's past half orbit, the next one and a half orbits and a 10° visibility circle around its current position.

![Celestial Lab Ground track: the ISS and Tiangong over the world map with their visibility rings and orbit data](assets/people-ground-track-view.png)

## Moon

The Moon module fetches nothing: phase, illumination, distance, libration and eclipses are computed in the browser after Meeus and refresh every minute. The 3D Moon uses NASA LROC/LOLA textures and can be rotated.

![Celestial Lab The Moon now: the disk as it looks today with phase, distance, rise and set, next phases and next eclipses](assets/moon-now-view.png)

The phase calendar shows a whole year day by day and marks supermoons, micromoons, blue and black Moons. Eclipses lists solar and lunar eclipses ten years at a time, by type. Landing sites places the soft landings from 1965 to 2025 on the near side, filtered by country and coloured as crewed, damaged or failed. Missions lists missions from 2019 to 2027 and the upcoming ones from Launch Library 2.

![Celestial Lab Phases: one Moon per day for the whole year with supermoons, micromoons and lunation lengths](assets/moon-phases-view.png)

![Celestial Lab Eclipses: ten years of solar and lunar eclipses with the path of the next solar eclipse and counts by type](assets/moon-eclipses-view.png)

![Celestial Lab Landing sites: soft landings, impacts and failures on the near side with counts by country and year](assets/moon-landing-sites-view.png)

## Space weather

Space weather collects NOAA SWPC data: Kp index, solar wind speed, Bz, X-ray flux, the R, S and G storm scales, NOAA alerts and the OVATION aurora model, plus coronal mass ejections from NASA DONKI. The Kp chart shows the last 48 hours observed and the 3-day forecast.

![Celestial Lab Aurora outlook: the aurora oval on the night side with Kp, solar wind, X-rays, CMEs and NOAA messages](assets/weather-aurora-outlook.jpg)

Aurora 3D draws the OVATION aurora cells on a rotating globe, as a surface or as columns. Aurora outlook adds an aurora-tonight score for 45–55° N, which the page labels as its own estimate from Kp, the reach of the aurora oval and observations. Radiation & radio shows the D-RAP radio absorption map.

![Celestial Lab Aurora 3D: the forecast on the globe and over both poles with the Kp forecast](assets/weather-aurora-3d-view.png)

## Sun

Solar disk shows the latest SDO images in 12 channels (AIA 94 to 1700 Å and three HMI products), each tile with its age. Sun 360° joins the SDO view with the STEREO-A image and a far-side estimate, so the Sun can be turned all the way round. Regions and the threat board list NOAA active regions with their C, M and X flare probabilities; Flares lists GOES X-ray flares.

![Celestial Lab Wavelengths: twelve SDO images of the Sun with the selected one enlarged and the age of each](assets/sun-wavelengths-view.jpg)

![Celestial Lab Sun 360: the Earth side from SDO, the far side from STEREO-A and the far-side seismic map](assets/sun-360-view.png)

![Celestial Lab Regions: active regions on the disk with their C, M and X flare probability](assets/sun-regions-view.png)

## Launches

Launches uses Launch Library 2: the next 40 and the last 40 launches. Launch Watch is a T-minus board for the next launch that ticks every second, with rocket, payload, pad, operator and status. Timeline groups the launches by day, Agencies by provider, and Rockets & pads by vehicle and launch site.

![Celestial Lab Launch Watch: the next launch, countdowns of the following ones and the queue of later launches](assets/launch-watch-view.png)

The pads map shows every pad with launches in the window, sized by count and filterable by provider, with the next launches from those pads below it.

![Celestial Lab Launch pads: pads on the world map sized by launches, with the next launches and pads by country](assets/launch-pads-view.jpg)

![Celestial Lab Agencies: one row per launch provider and one dot per launch, coloured by outcome](assets/launch-agencies-view.png)

## Asteroids

Asteroids reads JPL close approaches within 0.1 au from 60 days back to 120 days ahead. The approach timeline plots each encounter by date and miss distance in lunar distances, with ±7, ±30 and ±60 day windows. Diameters without a measurement are estimated from the absolute magnitude with an albedo of 0.14.

<img src="assets/asteroids-encounter-timeline.png" width="420" alt="Encounter timeline with past and future close approaches plotted by date and miss distance">

Risk & fireballs ranks the top 25 objects of the JPL Sentry list by cumulative Palermo scale, with impact probability, Torino scale and year range. The fireballs map shows every located CNEOS fireball since 1988, filtered by impact energy.

![Celestial Lab Risk and fireballs: the Sentry list ranked by the Palermo scale above the latest recorded fireballs](assets/asteroids-risk-view.png)

![Celestial Lab Fireballs: located events on the world map with impact energy by date and against altitude](assets/asteroids-fireballs-view.png)

## Exoplanets

Exoplanets reads the NASA Exoplanet Archive. The habitability score is the site's own: 60 % how close the equilibrium temperature is to 288 K and 40 % how close the radius is to the Earth's; the 40 best planets are listed. Size inspection draws a chosen planet next to the Earth on a linear radius scale.

![Celestial Lab Exoplanets overview: habitability leaders, discovery methods and systems by distance](assets/exoplanets-overview-view.png)

<img src="assets/exoplanets-size-inspection.png" width="420" alt="Size comparison of the Earth and a selected exoplanet as two spheres, with radius, host star, temperature and distance">

Galaxy 3D places the 2,500 nearest planet-hosting systems in 3D around the Sun. The sky map plots host stars on the bright-star sky in J2000 coordinates, with the nearest systems labelled. Weird Worlds lists the extremes (hottest, biggest, closest, most eccentric) and Discoveries charts discoveries by year, facility and method.

![Celestial Lab Sky map: 2,500 exoplanet hosts over bright stars, with the nearest hosts and hosts by distance](assets/exoplanets-sky-map-view.png)

## Shared controls

Every module has a Guide view and a Settings view; settings such as local or UTC time and the sidebar layout apply to all modules. Values with a note explain on hover or tap what the number means, its source and its time window. Globes and maps share the same zoom, rotate, pan, reset and full-screen controls.

---

Private code: [celestial-lab-plugin](https://github.com/logicencoder/celestial-lab-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
