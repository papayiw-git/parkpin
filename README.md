# ParkPin: Park Spot Memo

[English](README.md) | [ภาษาไทย](README.th.md)

ParkPin is a mobile-first parking memo prototype that helps you save where you parked: GPS location, floor, zone, bay, vehicle, a landmark photo placeholder, and a memory note. It is built for malls, airports, and large garages where it is easy to forget which floor or zone you left the car on.

Repository: https://github.com/papayiw-git/parkpin  
Release: https://github.com/papayiw-git/parkpin/releases/tag/v0.1.0

> Status: functional prototype plus design mockup. `ParkPin.dc.html` is the primary working app. GPS, camera, maps, notifications, and service worker behavior are simulated for prototype use.

## Screenshots

![ParkPin design overview](screenshots/parkpin-design-overview.png)

| Direction A: working app | Direction B: design mockup |
| --- | --- |
| ![ParkPin Direction A](screenshots/parkpin-direction-a.png) | ![ParkPin Direction B](screenshots/parkpin-direction-b.png) |

## Deliverables

| File | Purpose | Required to run |
| --- | --- | --- |
| `ParkPin.dc.html` | Direction A, the working single-flow prototype with bilingual UI, interactions, localStorage persistence, walk-back guidance, and save/edit/found flows. | Yes |
| `ParkPin Overview.dc.html` | Multi-screen overview board used to show the main ParkPin states together for design handoff and README screenshot generation. | Optional |
| `ParkPin Direction B.dc.html` | Direction B, a hi-fi alternative design mockup with a dark, map-first, bottom-sheet direction. | Optional |
| `support.js` | Runtime required by the `.dc.html` files. Keep it in the same folder. | Yes |
| `README.md` / `README.th.md` | English and Thai documentation. | No |

## Core Features

- Save a parking spot with floor, zone, bay, vehicle, coordinates, landmark placeholder, and memory note.
- See an active "Parked now" card with a mini-map, distance label, and recent spot history.
- Navigate back through step-by-step walk-back guidance.
- Mark a spot as found and keep previous spots in history.
- Switch between English and Thai, with the choice saved in `localStorage`.
- Use the prototype directly in a browser with no build step.

## How To Run

1. Keep `ParkPin.dc.html`, `ParkPin Overview.dc.html`, `ParkPin Direction B.dc.html`, and `support.js` in the same folder.
2. Open `ParkPin.dc.html` in a modern browser.
3. For the most reliable font/runtime loading, serve the folder with a static server.

## Data And Mock Contract

The prototype stores data in the browser under `parkpin.*` localStorage keys.

The following parts are simulated:

- GPS resolves to fixed sample coordinates.
- The map is a stylized schematic, not a live map provider.
- Camera/photo capture uses a labeled placeholder.
- Notifications are represented by an in-app reminder banner.
- Direction B is a design mockup, not a full wired app.

## License

MIT License. See [LICENSE](LICENSE).
