# Ride Journal

A simple journal for horseback rides that runs in your phone's browser. Time a ride, note how it went, and keep a history for each horse. There is no account, and your journal stays on your device.

**Open the app: https://bkerster.github.io/Ride-journal/**

## Features

- **Ride timer**, or add a past ride by hand
- **Ride details**: horses, setting (indoor, outdoor, field, clinic, lesson and so on), type of ride, how it went, notes and photos
- **Weather** filled in from the ride's time and location, in °F/mph or °C/km/h
- **Horses**: notes, ride count and total time for each one
- **Stats**: days ridden, overall and by horse, with filters, a calendar, and a look at how rides went
- **Backup and restore** to a file you keep
- **Works offline** after the first visit; weather and town names fill in later, when you have signal

## Install on your phone

Open the link above, then:

- **iPhone (Safari):** tap Share, then **Add to Home Screen**.
- **Android (Chrome):** open the menu, then tap **Add to Home screen** or **Install app**.

Allow location access if you want weather to fill in automatically. Otherwise, you can search for a town.

## Your data

Rides, horses and photos are stored only in your browser on your device. They don't sync between devices, and clearing the browser's site data deletes them. **Use the Backup tab regularly** and keep the file somewhere safe.

The app contacts two outside services:

| Service | What is sent | Used for |
|---|---|---|
| [Open-Meteo](https://open-meteo.com/) | Approximate location (within about a kilometer) and ride date; the text of town searches | Weather and town search |
| [OpenStreetMap Nominatim](https://nominatim.org/) | Approximate location | Naming the town you rode in |

## Development

The app is plain HTML, CSS and JavaScript, with no dependencies or build step.

| File | Purpose |
|---|---|
| `index.html` | The whole app: styles, storage and screens |
| `sw.js` | Service worker that saves the app for offline use |
| `manifest.webmanifest` | Name, colors and icon for the installed app |
| `icon.png` | App icon |

To run it locally, serve the folder with any static web server, for example:

```sh
npx http-server
```

Then open the `localhost` address it prints. Rides are stored in IndexedDB; the active timer and settings are in localStorage.

GitHub Pages publishes the `main` branch. The app opens from its saved copy and updates that copy in the background, so a new version appears the second time you open it.

## Credits

Weather data by [Open-Meteo](https://open-meteo.com/). Town names [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

## License

[Apache License 2.0](LICENSE)
