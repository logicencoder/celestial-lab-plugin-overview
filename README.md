# Celestial Lab

![Celestial Lab space overview: the main number of every module, the world now and the closest events](assets/celestial-lab-desktop.jpg)

Live: [logicencoder.com/celestial-lab](https://logicencoder.com/celestial-lab/)

This is mostly a fun project. I am an astronomy fan, and I wanted one place where I can look at space instead of many separate archives, so I put one together.

Celestial Lab is a space observatory in the browser. It has ten modules: Earth observation, Satellites, People in space, Moon, Space weather, Sun, Launches, Asteroids, Exoplanets and a 3D Gallery, and a Space overview page that joins them. The data come from public sources such as USGS, NASA, NOAA SWPC, CelesTrak, Launch Library 2, JPL and the NASA Exoplanet Archive, and each module tells you when its source was last updated. You pick what you want to look at in the sidebar. Almost everything on the screen can be clicked: a dot on a globe, a row in a table or a bar in a chart opens what is known about it.

## Tech stack

| Layer | Technologies |
|---|---|
| Delivery | WordPress plugin in PHP |
| Console | JavaScript |
| 3D | three.js 0.187 (globe, Moon, Sun, galaxy, stations, rockets, probes) |
| Orbits | satellite.js 5.0.0 (SGP4) on CelesTrak element sets |
| Maps and sky | Natural Earth 110 m land, NASA Blue Marble and Black Marble, NASA LROC/LOLA Moon textures, Yale Bright Star Catalogue (stars brighter than magnitude 5) |
| 3D models | NASA glTF models with the Draco decoder |
| Charts | Own SVG and canvas charts, no chart library |
| Astronomy | Own lunar code after Meeus (phases, distance, eclipses, libration), tested against NASA eclipse tables |
| Data | Python, public space data sources |

## Space overview

This is where you start. One line from every module is on one screen: how many people are in space, Kp now, the countdown to the next launch, the closest asteroid in lunar distances, the last solar flare and the number of confirmed exoplanets. The "World now" map shows the latest earthquakes, fires, the edge of the aurora oval, where the ISS is and the next launch pad, each with the age of its source. Then come the module cards, each with its main number and an Open link.

## Earth observation

### Live Earth

Live Earth is the globe with what is happening on the planet now: earthquakes, natural events, active fires and watched industrial sites. You can have it as a photo, a map or a schematic. The photo is the newest daily satellite picture, with the line between day and night where it really is. Natural events come from NASA EONET, and when you pick a category, the globe turns to it.

![Celestial Lab Earth observation Live Earth: the globe as it is today, with earthquakes, natural events, sea ice and fires](assets/earth-live-view.jpg)

### Quakes & events

A flat map of the whole world with the earthquakes that USGS reports from magnitude 4.5 up. The size of a dot is the magnitude, the colour is the depth, because a shallow quake shakes the ground far more than a deep one of the same strength. You can filter them to M4.5+, M5+ or M6+ in the last 24 hours, 7 days or 30 days. Below the map every quake stands at its time and magnitude, so you notice when several came one after another.

![Celestial Lab Earth observation Quakes & events: where the ground shook, how deep it was and when](assets/earth-quakes-view.jpg)

### Fires

Every spot where the VIIRS cameras on Suomi NPP, NOAA-20 and NOAA-21 saw something burning, from NASA FIRMS. You filter it by 6, 12 or 24 hours and by fire radiative power, which says how much heat the fire gives off. Rings mark the ten places in the world with the most heat. The same view sums up the areas burnt in the EU this season, from EFFIS.

![Celestial Lab Earth observation Fires: active fires of the last day and the burnt areas in the EU](assets/earth-fires-view.jpg)

### Day & night

In Day & night you pull a slider between two pictures of the same day, the VIIRS true-colour image (about 13:30 local time) and the Day/Night Band image (about 01:30), and you can go back through 30 days. Clouds, dust and smoke are on one side, city lights and sometimes the aurora on the other. A day without pictures is left grey.

![Celestial Lab Earth observation Day & night: one day of the Earth in daylight and in the dark, joined by a slider](assets/earth-daynight-view.jpg)

### Clouds & lightning

Weather satellites look at the clouds in infrared, so they see them at night too. The view joins five of them into one map of the world, one picture an hour, and plays the last 24 hours. The higher a cloud top is, the colder it is, and with "Cold tops" on you see the tall storms right away. Lightning from the GOES and Meteosat satellites is drawn over them. Click the map and you read the temperature at that point.

![Celestial Lab Earth observation Clouds & lightning: the clouds of the last day over the whole world, with storms and lightning](assets/earth-clouds-view.jpg)

### Earth from L1

NASA's EPIC camera stands about 1.5 million km from us towards the Sun and always looks at the sunlit side. It takes 10 to 22 photos a day, and here they are put on a globe that you can turn and play as one day. NASA publishes them one to four days late, and the date is always written there.

![Celestial Lab Earth observation Earth from L1: the whole sunlit Earth as the EPIC camera saw it during one day](assets/earth-l1-view.jpg)

### Industrial fires

Did a refinery really burn, or is it just the flare it burns every day? Industrial fires watches 2,416 refineries, oil depots, pipeline stations, gas plants and petrochemical plants in 109 countries. Each site is compared with itself, so the everyday flare is not reported and an unusual fire is. A close-up map then shows each 375 m detection square at that site.

Satellites are blind under clouds and pass only a few times a day, so there is a second signal, the news. When the news reports a strike, the site is marked even if no heat was seen, and you read how cloudy it was there. Heat alone never says what caused it, and the view says that too.

![Celestial Lab Earth observation Industrial fires: refineries and depots with abnormal heat or a reported strike](assets/earth-industrial-view.jpg)

### Sea ice

Sea ice draws the NSIDC Arctic and Antarctic extent against the 1981–2010 median and says how today ranks among the same day of all years since 1978. Around Antarctica you also find the big icebergs that the U.S. National Ice Center names and follows, each with the way it drifted in the last half year.

![Celestial Lab Earth observation Sea ice: ice around both poles compared with the usual edge, and the drifting icebergs](assets/earth-seaice-view.png)

## Satellites

### Live globe

The live globe draws the tracked objects from the CelesTrak catalogue and moves them live along their orbits. The whole active catalogue, about 17,000 objects, can be loaded on top. You can pause it or play it at ×10, ×100 and ×1000. Find an object by NORAD id, COSPAR id or name and its card shows the element set, catalogue data, altitude history, SatNOGS radio data and the orbit regime. On its orbit you see the part where it flies in the shadow of the Earth.

![Celestial Lab Satellites Live globe: satellites at their real altitude, with the orbit and the card of the selected one](assets/satellites-live-view.jpg)

### Passes & sky

Do you want to see one with your own eyes? Passes & sky takes your place, from the browser or typed in, and predicts what flies over you in the next 24 or 48 hours. You set the minimum elevation, 10°, 20° or 30°, and with "visible only" there stay the passes where the object is in sunlight and the Sun is at least 6° below your horizon. Each pass has the time of rise, culmination and set, when it can be seen and an estimate of the brightness. The sky dome draws its way over the stars, as a 3D dome that you turn or as a flat chart. Transits of a station across the Sun and the Moon are listed too.

![Celestial Lab Satellites Passes & sky: when and where to look up from your own place](assets/satellites-passes-view.jpg)

### Board

The catalogue as a table: NORAD id, group, altitude, inclination, eccentricity, revolutions per day and the age of the elements. Every column sorts. Satellites you star go to a watchlist, which stays in your browser and can be exported to CSV.

![Celestial Lab Satellites Board: the catalogue to sort, filter and export](assets/satellites-board-view.jpg)

### Constellations

Constellations puts the catalogue into named fleets (Starlink, OneWeb, Amazon Leo, Qianfan, Guowang, GPS, Galileo and others) with their size, growth, altitude bands and inclination. All of them fly around one globe at their real altitude, and when you click a fleet, only its satellites stay. That is when you see how much of low orbit belongs to one company.

![Celestial Lab Satellites Constellations: who owns the sky: fleets by size, growth and altitude](assets/satellites-constel-view.jpg)

### Decay watch

Even up there a little air is left, and it slowly brakes everything. Decay watch lists the 15 orbits that shrink fastest, by the mean-motion derivative in the latest element sets, and draws them on a map with the position now and the next orbit. Below are the newest arrivals and the objects that were raised or lowered most.

![Celestial Lab Satellites Decay watch: the orbits that shrink fastest and where those objects are now](assets/satellites-decay-view.jpg)

### Close approaches

Pairs of objects that CelesTrak SOCRATES predicts to pass within 5 km of each other in the next 7 days. Pick a pair and the globe shows both orbits at the closest moment. The distance is computed again here from newer elements, so it can differ from the published one. The probability is an upper bound, and the view is a forecast, not a warning service.

![Celestial Lab Satellites Close approaches: which two objects will pass close to each other this week](assets/satellites-close-view.jpg)

### Over Europe

What is above Europe right now, on a map made for Europe, so that countries keep their usual shape. You can keep only the low orbits, or only the ones above 2,000 km. A list says which objects come over the map in the next 15 minutes.

![Celestial Lab Satellites Over Europe: satellites above Europe now and those about to arrive](assets/satellites-europe-view.png)

## People in space

### Overview

Who is up there now? Everyone in orbit is listed by craft, with astronaut and expedition data from The Space Devs. In the middle the station flies over the ground it really passes at this moment: its place and the light of the Sun are computed from its orbital elements, and the clouds below come from the newest daily picture. You can turn it, zoom in, switch between the ISS and Tiangong, or take the NASA model apart into its separate source parts.

![Celestial Lab People in space Overview: the crews in orbit and their station above the ground it passes now](assets/people-overview-view.jpg)

### Orbit 3D

Both crewed stations around the Earth at their real positions. The bright part of the line is where the station goes, the faint one is where it was, and the violet one is where it flies in shadow, so you see when the crew has night. That happens about sixteen times a day.

![Celestial Lab People in space Orbit 3D: the way of the crewed stations around the Earth, in light and in shadow](assets/people-orbit-view.jpg)

### Ground track

The ground track draws where each crewed station flew in the past half orbit, the next one and a half orbits, and a 10° visibility circle around where it is now. If you are inside the circle, the station is above your horizon. Beside it you read whether it is in sunlight and when that changes.

![Celestial Lab People in space Ground track: over which countries the stations fly and from where they can be seen](assets/people-track-view.jpg)

### Roster

A plain table for a quick answer: who, on which craft, with which mission, on what rocket they left and how many whole days they have been away. A click on a name opens the profile.

![Celestial Lab People in space Roster: everyone in space with their craft, mission and days away](assets/people-roster-view.jpg)

### Provider profiles

The mission timeline shows how many days each person on the ISS and Tiangong has been in space, with one bar from the launch to today. Next to it is a card for each of them, grouped by agency, with the profile that The Space Devs publishes.

![Celestial Lab People in space Provider profiles: the mission timeline and who sent whom](assets/people-hud-view.jpg)

### Stats

The longest stay among those who are up there now, the average per craft and the days of all of them added together. It is all counted from launch dates. Planned returns are left out, because they tend to move.

![Celestial Lab People in space Stats: how long the current crews have been away](assets/people-stats-view.jpg)

## Moon

Phase, illumination, distance, libration and eclipses are not downloaded from anywhere. They are computed right in your browser after Meeus.

### Now

The Moon as it looks at this moment, with the phase, age, distance, apparent size and tilt, and with the altitude, rise and set for your place. The 3D Moon has NASA LROC/LOLA textures and you can turn it. Click a point and you get its latitude, longitude and how high the Sun stands there. Along the line between light and dark the Sun is low and the craters throw the longest shadows.

![Celestial Lab Moon Now: tonight's Moon with rise, set and the next phases](assets/moon-now-view.jpg)

### Phases

The phase calendar has the whole year day by day and marks supermoons, micromoons, blue and black Moons. You move by years, and a click on a day opens its phase, age and distance.

![Celestial Lab Moon Phases: every day of the year with its Moon](assets/moon-phases-view.png)

### Distance

The Moon does not circle us at a constant distance. The curve of the year shows every closest and farthest point together with the full and new Moons. Where a full Moon meets a close point, you get a supermoon.

![Celestial Lab Moon Distance: when the Moon is close and when it is far during the year](assets/moon-distance-view.png)

### Eclipses

Eclipses lists solar and lunar eclipses ten years at a time, by type. For a total, annular or hybrid solar eclipse the map draws the path from the NASA GSFC tables by Fred Espenak. Click one and you read its times and whether you can see it from your place.

![Celestial Lab Moon Eclipses: the eclipses of a decade and where the shadow goes](assets/moon-eclipses-view.png)

### Libration

We see a bit more than half of the Moon. It nods and turns a little, so over time about 59 % of its surface comes into view. Here you find which features near the edge tilt towards us in the next 30 days, and when.

![Celestial Lab Moon Libration: what appears at the edge of the Moon in the next month](assets/moon-libration-view.jpg)

### Landing sites

Landing sites puts every attempt at a soft landing since 1965 on the Moon. You can filter them by country, and the colour says which were crewed, damaged or failed. A click opens the mission.

![Celestial Lab Moon Landing sites: where people and machines landed on the Moon and how it ended](assets/moon-landing-view.jpg)

### Missions

Landings since 2019, spacecraft that orbit the Moon now, and the launches that should go there next, from Launch Library 2. A mission known only to the month stays drawn as a month.

![Celestial Lab Moon Missions: who flies to the Moon now and who is next](assets/moon-missions-view.jpg)

## Space weather

### Aurora outlook

What the Sun is doing to us, from NOAA SWPC data: Kp index, solar wind speed, Bz, X-ray flux, the R, S and G storm scales, NOAA alerts and the OVATION aurora model, plus coronal mass ejections from NASA DONKI. The Kp chart shows the last 48 hours as they were and the 3-day forecast. A score says how good tonight looks at 45–55° N. It is the site's own estimate from Kp, the reach of the aurora oval and observations, and the page says so.

![Celestial Lab Space weather Aurora outlook: whether it is worth going out for the aurora tonight](assets/weather-overview-view.jpg)

### Aurora 3D

Aurora 3D draws the aurora cells from OVATION on a turning globe, as a surface or as columns. The height of a column is the probability, not the height of the aurora. Both poles have their own flat map beside it, and a click on a cell gives its probability.

![Celestial Lab Space weather Aurora 3D: the aurora forecast on the globe and over both poles](assets/weather-aurora-view.jpg)

### Space environment

Six values on one 3D dial: Kp, solar wind, Bz, X-rays, the aurora score and the number of NOAA messages. Many lit blocks mean a restless day, and you know it from across the room. The levels are scaled for display, so they are not compared with each other.

![Celestial Lab Space weather Space environment: how restless the space around the Earth is, on one dial](assets/weather-grid-view.jpg)

### Solar wind

The Sun blows particles at us all the time. Here are their speed and magnetic field near the Earth now, and how speed and Kp changed over the last hour or up to 7 days. When Bz turns south and stays there, the magnetic shield of the Earth opens and Kp usually follows.

![Celestial Lab Space weather Solar wind: the speed and magnetic field of the solar wind and how they changed](assets/weather-wind-view.jpg)

### CMEs in 3D

A coronal mass ejection is a cloud of plasma thrown out by the Sun, and it takes one to several days to reach us. The view draws the eruptions of the last 5 days as cones between the Sun and the Earth, each one as far as it should be now. Move the slider to see when one gets here. A cone turns amber when the Earth is inside, and next to it stands what the NASA ENLIL model expects.

![Celestial Lab Space weather CMEs in 3D: clouds of plasma on the way from the Sun and whether they hit us](assets/weather-cme-view.jpg)

### Radiation & radio

A solar flare can silence shortwave radio on the whole daytime side of the Earth. This is the D-RAP map of radio absorption from NOAA: click a place and you see up to which frequency the signal is lost there. Around the poles it follows the protons from the Sun, which is why polar flights watch it.

![Celestial Lab Space weather Radiation & radio: where shortwave radio does not get through now](assets/weather-drap-view.jpg)

### Alerts

The alerts, warnings, watches and summaries that NOAA issued, newest first, with the full text of each. It is what was issued, not a list of what is active at this moment.

![Celestial Lab Space weather Alerts: the messages of NOAA forecasters with their full text](assets/weather-alerts-view.jpg)

## Sun

### Overview

The Sun today in one look: the latest picture from SDO, the X-ray class now, the active regions with the area of their spots and the highest chance of a strong flare in the next 24 hours.

![Celestial Lab Sun Overview: what the Sun looks like today and how active it is](assets/sun-overview-view.jpg)

### Solar disk

The same picture on a ball that you can turn. SDO sees one half only, so the other half stays dark instead of being made up. You can show the corona around the edge, a grid every 30° and how the brightness changes from the centre to the rim.

![Celestial Lab Sun Solar disk: the newest picture of the Sun on a ball you can turn](assets/sun-sun3d-view.jpg)

### Sun 360°

In Sun 360° you can turn the Sun all the way round, because the SDO view is joined with the STEREO-A image and an estimate of the far side. That estimate comes from sound waves that travel through the Sun, so that part is calculated. The rest is filled with the magnetic map from GONG. Lines of the magnetic field can be drawn over it. A big spot found on the far side turns towards us within two weeks.

![Celestial Lab Sun Sun 360°: the whole Sun including the side we cannot see](assets/sun-s360-view.jpg)

### Solar coordinates

Where exactly is region so-and-so? NOAA reports a position for each one, and here it stands on a glass Sun with its grid and in a chart, with the Carrington longitude, which turns with the Sun and stays the same for a spot.

![Celestial Lab Sun Solar coordinates: the exact places of active regions on the turning Sun](assets/sun-model3d-view.jpg)

### Schematic

Every reported region in its place on a glass Sun, coloured by its chance of a flare, and the threat board next to it: the probability of C, M and X flares, area, spots and how many days are left until the region turns out of view.

![Celestial Lab Sun Schematic: which region is the most dangerous and how long it will face us](assets/sun-schematic-view.jpg)

### Wavelengths

Wavelengths shows the latest SDO images in 12 channels (AIA 94 to 1700 Å and three HMI products), and every tile says how old it is. Each channel sees something else, one the hot corona, another the flares, another the magnetic field. Pick one and it is explained.

![Celestial Lab Sun Wavelengths: one Sun in twelve kinds of light and what each of them is for](assets/sun-wavelengths-view.jpg)

### Regions

NOAA active regions with their probability of C, M and X flares. Each arch on the Sun stands for one region: the bigger it is, the larger the area, and the colour is the risk. The table below ranks them, and from a region you can jump to its exact place in Solar coordinates.

![Celestial Lab Sun Regions: active regions ranked by their chance of a flare](assets/sun-regions-view.jpg)

### Flares

Flares lists the X-ray flares from GOES and puts those of the last 30 days on the Sun where they happened. When a flare threw out a cloud of plasma, it is linked to it.

![Celestial Lab Sun Flares: where the flares of the last month happened and how strong they were](assets/sun-flares-view.jpg)

### Stats

Up to 30 days of the Sun, one column a day: the number of regions, the sunspot total, the spotted area and the highest chance of an X flare. The Sun turns once in about 27 days, so you can catch a whole turn in it.

![Celestial Lab Sun Stats: how the activity changed over one turn of the Sun](assets/sun-stats-view.jpg)

## Launches

### Upcoming

The next 40 launches, from Launch Library 2, with the rocket, payload, pad, provider and status. The countdown is only as exact as the source: when only the day is known, it doesn't pretend to know the hour.

![Celestial Lab Launches Upcoming: what flies next, from where and with what](assets/launches-upcoming-view.jpg)

### Launch Watch

Launch Watch is the board for the next one: T-minus ticks every second, and beside it are the rocket, payload, pad, operator and status. The rocket is drawn to the size the maker publishes. Click a part and you fly to it. The engines burn only when the source says the launch is in flight. The queue behind it is there too, and you can pick another mission from it.

![Celestial Lab Launches Launch Watch: the countdown board of one launch and the queue behind it](assets/launches-watch-view.jpg)

### Timeline

Timeline has the launches by day in a calendar. Many launches have no exact date yet, and that stays visible: one known only to the month stands as a month.

![Celestial Lab Launches Timeline: which days have a launch and which dates are still open](assets/launches-timeline-view.jpg)

### Agencies

Who flies the most? Each provider has its launches, its share and a strip of weeks with the outcome of every one. You can look only at the past ones or only at the planned ones.

![Celestial Lab Launches Agencies: launches by provider and how they ended](assets/launches-agencies-view.png)

### Rockets & pads

The rockets and pads used most in the recorded launches. Click a rocket and you get its size, a model or a drawing of it, and all its launches here.

![Celestial Lab Launches Rockets & pads: the busiest rockets and launch pads](assets/launches-hardware-view.jpg)

### Pads map

The pads map shows every pad with launches in the window. The more launches, the bigger the point. You can filter it by provider, and the next launches from those pads are listed below. The pad of the next launch pulses.

![Celestial Lab Launches Pads map: from which places in the world rockets fly](assets/launches-pads-view.jpg)

### Recent

The flight log of the last 45 days with each outcome: success, failure, partial failure or not known yet. A click opens the mission.

![Celestial Lab Launches Recent: how the launches of the last weeks ended](assets/launches-recent-view.jpg)

### Intel

Launch dates slip all the time, and usually nobody keeps the old ones. Here they are kept, so you see how many times a launch was moved and by how much, how many fly per week and how they end, by agency.

![Celestial Lab Launches Intel: how often launches are postponed and who keeps their dates](assets/launches-intel-view.jpg)

## Asteroids

### Overview

What will fly close to us, and what already did. The data are JPL close approaches within 0.1 au. You see the countdown to the next one, the biggest object of the month, the closest pass on record and the 20 closest ones to come.

![Celestial Lab Asteroids Overview: the next close approach and the closest ones to come](assets/asteroids-overview-view.jpg)

### Approach timeline

The approach timeline puts each one by date and by miss distance in lunar distances, and you choose a window of ±7, ±30 or ±60 days. The line in the middle is now.

![Celestial Lab Asteroids Approach timeline: who passed, who comes and how far away](assets/asteroids-flyby-view.png)

### Distance comparison

The Earth is in the middle and around it are rings of distance, with the Moon on one of them. Every coming approach has its point. The tube around it says how far off the prediction can be: a fresh discovery has a long one, a well-known asteroid almost none. Flyby then shows the path of one asteroid past the Earth, with distances to scale.

![Celestial Lab Asteroids Distance comparison: how close the asteroids come compared with the Moon](assets/asteroids-approach-view.jpg)

### Board

All approaches from 60 days back to 120 days ahead in one table: date, distance, speed, brightness, size and the year of discovery. When nobody measured the diameter, it is estimated from the absolute magnitude with an albedo of 0.14.

![Celestial Lab Asteroids Board: every approach in a table you can sort](assets/asteroids-board-view.jpg)

### Risk & fireballs

Risk & fireballs lists the top 25 objects of the JPL Sentry list by cumulative Palermo scale, with impact probability, Torino scale and the range of years. One step on the Palermo scale is ten times the risk. Below zero it means that the object is less dangerous than everything unknown that could hit us in the same time.

![Celestial Lab Asteroids Risk & fireballs: objects with a non-zero chance of impact and what it means](assets/asteroids-risk-view.jpg)

### Fireballs map

The fireballs map shows every CNEOS fireball since 1988 that has a location, and you can filter it by impact energy. These are the ones that did arrive, mostly small stones that burnt high above the sea where nobody saw them. A click gives the date, energy and altitude.

![Celestial Lab Asteroids Fireballs map: where small asteroids burnt in the air](assets/asteroids-fireballs-view.jpg)

### Stats

How many approaches there are per day, how the miss distances are spread, which were the fastest and how the predicted distance of an object moved as JPL got more observations.

![Celestial Lab Asteroids Stats: how often asteroids come near and how predictions settle](assets/asteroids-stats-view.png)

## Exoplanets

### Overview

Planets of other stars, from the NASA Exoplanet Archive. How many are confirmed, how they were found, which system is the nearest and which planet has the best score. In Size inspection you choose a planet and see it next to the Earth, on a linear radius scale.

![Celestial Lab Exoplanets Overview: the known planets of other stars and the best candidates](assets/exoplanets-overview-view.png)

### Galaxy 3D

Galaxy 3D puts the 2,500 nearest systems with planets around the Sun in 3D, each by its direction and distance. The more planets it has, the bigger the point. Turn it and you notice a long beam to one side: the Kepler telescope looked at one patch of the sky for years, so we know a lot of planets just there.

![Celestial Lab Exoplanets Galaxy 3D: the neighbouring planet systems around the Sun](assets/exoplanets-galaxy-view.jpg)

### Sky Map

The sky map puts the host stars between the bright stars in J2000 coordinates, with names on the nearest systems. Colour says how the planet was found. Switch it to Sphere and you have the sky as a glass globe that you can turn, or stand inside.

![Celestial Lab Exoplanets Sky Map: where in the sky the stars with planets are](assets/exoplanets-sky-view.jpg)

### Habitable

Which of them are most like the Earth? The habitability score is the site's own: 60 % is how close the equilibrium temperature is to 288 K and 40 % how close the radius is to the Earth's, and the 40 best planets are listed. For the one you choose you see its whole system, with the orbits to scale and the zone where water could be liquid.

![Celestial Lab Exoplanets Habitable: planets most like the Earth and their systems](assets/exoplanets-habitable-view.jpg)

### Weird Worlds

Weird Worlds has the extremes, the hottest, biggest, closest and most eccentric, the heaviest and the one with the shortest year. Pick one and compare its size with the Earth.

![Celestial Lab Exoplanets Weird Worlds: the strangest planets found so far](assets/exoplanets-weird-view.png)

### Discoveries

Discoveries draws the discoveries by year, facility and method. A click on a year or a method lists its planets. It also says for how many of them the catalogue has a radius, a temperature or a distance, because for many planets part of that is still missing.

![Celestial Lab Exoplanets Discoveries: how and when the planets were found](assets/exoplanets-discoveries-view.png)

### Stats

The archive in numbers, planets, systems and candidates, and how it has grown since the counting started here.

![Celestial Lab Exoplanets Stats: how fast the list of known planets grows](assets/exoplanets-stats-view.png)

## 3D Gallery

### Models

32 things from the rest of the site to look at from all sides: stations, ships, rockets, telescopes, probes, rovers and worlds. Each stands on a grid of metres with a ruler and with a person 1.8 m tall, so you finally know how big it is. Beside it are the published size, first flight, status, source and licence of the model.

![Celestial Lab 3D Gallery Models: spacecraft from all sides, with a person beside them for scale](assets/gallery-models-view.png)

### Size comparison

Up to eight of them in one row, at one scale. Put a Dragon next to a Starship, or the ISS next to Tiangong. Planets and moons are compared only with each other.

![Celestial Lab 3D Gallery Size comparison: which rocket or ship is bigger, side by side](assets/gallery-compare-view.jpg)

## Shared controls

Every module has a Guide view, which explains it with a picture of each view, the terms and the sources, and a short tour that takes you through. Times are in local time or UTC, one click switches them everywhere. In Settings you choose the layout of the sidebar, the typeface, the quality of the 3D and your place on the Earth, which stays in your browser. Night vision turns the whole site red, so your eyes stay used to the dark when you go out to look at the sky. What you set holds in all modules.

Where a value has a note, hover or tap it and you read what the number means, where it comes from and what time it covers. Globes and maps are all controlled the same way: zoom, rotate, pan, reset and full screen, with the mouse, by touch or with the keyboard. It works on a phone too.

![Celestial Lab Guide: what each view shows, what to try and where the data come from](assets/moon-guide-view.jpg)

---

Private code: [celestial-lab-plugin](https://github.com/logicencoder/celestial-lab-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
