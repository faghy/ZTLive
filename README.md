<p align="center"><img src="docs/logo.png" width="128" alt="ZTLive logo"></p>

# ZTLive

**English** · [Italiano](README.it.md)

iOS app that warns you when you are approaching a restricted traffic zone in Milan (Area C, Area B, local ZTLs) or Rome (Centro Storico, Tridente, Trastevere, San Lorenzo, Testaccio, Monti) while navigating with Google Maps, by car or by motorcycle.

Alerts are shown as a **Live Activity**, visible on CarPlay, the Lock Screen and the Dynamic Island, with optional voice announcements.

<p align="center"><img src="docs/demo.gif" width="640" alt="ZTLive demo"></p>
<p align="center"><sub>Illustrative animation: approaching an Area C gate, the alert turns orange and then red; turning away before the gate clears it.</sub></p>

## Features

- **Area C and Area B gates** from the City of Milan open data: alert about 400 m before a gate in your direction of travel, "imminent" level below 120 m.
- **Local ZTLs and pedestrian areas** (Brera, Sarpi, Navigli, Ticinese…): alert when your direction of travel leads into the zone, up to 300 m ahead.
- **Rome ZTLs**: Centro Storico day and night, Monti, Tridente (A1), Trastevere day and night, San Lorenzo and Testaccio, from the boundaries published by Roma Servizi per la Mobilità. Official hours, including public holidays, night zones paused in August and extra days from May to October; motorcycles may enter everywhere except the Tridente. The Fascia Verde is not included: it only concerns the most polluting vehicles.
- **Schedules**: Area B and C on weekdays 7:30–19:30, public holidays excluded (national holidays and Sant'Ambrogio). Local ZTLs and pedestrian areas follow the hours listed in the dataset notes; where none are given, the zone is treated as always active.
- **Car or motorcycle**: on a motorcycle, Area C and zones whose exemptions allow motorcycles are ignored. The vehicle is recognised from the connected device (CarPlay, helmet intercom) after you pick it once.
- **Colour-coded Live Activity** (orange when approaching, red when imminent), shown on CarPlay on top of Google Maps; when the road is clear it shrinks to a small green shield.
- **Optional voice alerts** that briefly duck navigation or music.
- **Route check before you leave**: share a route from Google Maps to ZTLive (Share → ZTLive) or paste its link in the *Route* tab. ZTLive recomputes it with Apple Maps, lists the zones it crosses with the estimated time you will pass them, and if an Apple Maps alternative avoids them, opens Google Maps with waypoints that follow it.
- **Switch to another mode before the zone**: when the route enters a ZTL, ZTLive offers two Google Maps links: the same car route up to about 50 m before the entry, then walking, cycling or public transport to the destination.
- **Destination in a pedestrian area**: if the place you are looking for is inside a zone the car route does not enter (for example Piazza del Duomo), it says so, with the distance left to cover without the car and the same two links.
- **Area C switched off**: outside its hours the check says so, with when it starts again (for example "back on Monday at 7:30").
- **Always up-to-date data**: gates and zones update themselves without reinstalling the app (see [Data](#data)).
- **Simulation mode** to test the Live Activity and CarPlay while parked.

**[Get ZTLive on the App Store](https://apps.apple.com/it/app/ztlive/id6835826176)**: free for iPhone, available in Italy.

Website with the interactive ZTL map: [ztlive.it](https://ztlive.it).

Tested on an iPhone 15 Pro Max running iOS 27.0.1: background updates with Google Maps in the foreground, CarPlay in a car and on the TFT display of a Honda Africa Twin (audio in the helmet with the intercom connected).

## Project layout

| Path | Contents |
|---|---|
| `Packages/ZTLCore` | Pure logic (geometry, gates, schedules), also tested on Linux |
| `App` | SwiftUI app: background GPS, Live Activity, voice |
| `Widget` | Extension that renders the Live Activity |
| `RouteCheck` | Route check (Google Maps link → Apple Maps routes → crossed zones), shared by the app and the share extension |
| `ShareExtension` | "Share → ZTLive" extension that receives routes from Google Maps |
| `Shared` | Data model shared by the app and the extension |
| `Resources` | Gates (City of Milan GeoJSON) and local zones (`zone_locali.json`) |
| `tools/build_zone_data.py` | Downloads the gates and regenerates `zone_locali.json` from dataset ds51, with schedules and exclusions |
| `site/` | The [ztlive.it](https://ztlive.it) website: interactive ZTL map (`tools/build_site_map.py`, from OpenStreetMap and City of Milan data) and Cleitext pages (`site/build_site.py`) |
| `tools/make_artwork.py` | Regenerates the app icon, logo and demo GIF |
| `project.yml` | Project definition for XcodeGen |

## Build

No Mac required: every push to `main` builds the app on GitHub Actions. The unsigned IPA is published in the [`prototype`](../../releases/tag/prototype) release; when the version changes, the signed build goes to TestFlight and from there to the App Store (`testflight.yml`).

The logic tests run anywhere Swift is available:

```sh
swift test --package-path Packages/ZTLCore
```

## Installing

The easiest way is the [App Store](https://apps.apple.com/it/app/ztlive/id6835826176). To try a build you compiled yourself you can use SideStore:

1. Install [SideStore](https://sidestore.io) on your iPhone following the official guide. The initial setup needs a computer (Linux works too).
2. On the iPhone, download `ZTLive.ipa` from the `prototype` release.
3. In SideStore: **My Apps → +** and pick the downloaded file.
4. SideStore automatically renews the signature every 7 days.
5. On first launch, allow location access and make sure Live Activities are enabled in Settings → ZTLive.

## Data

Milan: [City of Milan Open Data portal](https://dati.comune.milano.it), CC BY 4.0 licence.

- [Area C gates](https://dati.comune.milano.it/dataset/ds82_infogeo_varchi_elettronici_localizzazione_) (ds82)
- [Area B gates](https://dati.comune.milano.it/dataset/ds959-varchi-areab) (ds959)
- [Pedestrian areas and ZTLs](https://dati.comune.milano.it/dataset/ds51_trafficotrasporti_aree_pedonali_ztl) (ds51)

Rome: [Roma Servizi per la Mobilità open data](https://data-rsm.opendata.arcgis.com), CC BY 4.0 licence: boundaries of the Centro Storico (day and night, with Monti), Tridente, Trastevere, San Lorenzo and Testaccio ZTLs, converted to `zone_roma.json`. The hours, which the dataset does not include, are transcribed from [romamobilita.it](https://romamobilita.it/muoversi-a-roma/ztl-in-centro/).

To refresh the data by hand: `python3 tools/build_zone_data.py`. GitHub Actions runs it every Monday (`update-data.yml`) and commits the files when they change; the app downloads them on launch (at most every 6 hours, or by pulling down the Alerts screen) and falls back to the bundled copy when offline.

This information is indicative only: road signs and the City's official acts always prevail. Gates, schedules and routes may change or contain errors, and the author accepts no liability for fines, wrong routes or changes not yet reflected in the data.

## License

ZTLive is free software: you can use, study, modify and redistribute it under the [GNU General Public License version 3](LICENSE) or, at your option, any later version (GPL-3.0-or-later).

An [additional permission](APP-STORE-EXCEPTION.md) (GPLv3 section 7) lets the app, modified or not, be distributed through the App Store and TestFlight, provided the source code stays available under the same license.

Copyright (C) 2026 Serafino Christian. The data have their own licenses: CC BY 4.0 for the City of Milan and Roma Servizi per la Mobilità open data, ODbL for the © OpenStreetMap data used in the website map.
