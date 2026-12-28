# Percepta web app

This is the companion web app for [Percepta](../../README.md), a clip-on camera that warns blind and low-vision users about hazards on the path ahead. The app is a prototype built during the BuildingBloCS 2025 hackathon.

> **ELI5:** The camera is the eyes. This app is the voice and the memory. It speaks the warning out loud and keeps a map of where hazards were found, so everyone using Percepta gets a heads-up.

## Pages

```mermaid
flowchart LR
    H["Home<br/>/"] --> D["Demo<br/>/percepta"]
    H --> M["Hazard map<br/>/map"]
    D --> T["Text-to-speech route<br/>/api/text-to-speech"]
```

| Page | What it does |
|---|---|
| **Home** (`/`) | Explains Percepta and shows a 3D model of the clip-on camera that you can spin around. |
| **Demo** (`/percepta`) | Lets you upload a picture. **Run Demo** shows a sample hazard warning, and **Test Notification** reads it out loud. |
| **Hazard map** (`/map`) | Shows your location and about 50 sample hazards on a map, with a legend and pop-ups. |

The demo always reads the same sample warning. The hazard model from [`model.ipynb`](../../model.ipynb) isn't connected to the app yet.

## How the voice works

```mermaid
flowchart LR
    B["Press 'Test Notification'"] --> R["/api/text-to-speech"]
    R -- "ElevenLabs key set" --> E["Natural ElevenLabs voice"]
    R -- "No key, or the call fails" --> W["Browser's built-in voice"]
```

The app first asks ElevenLabs, a text-to-speech service, for a natural-sounding voice. If there's no API key or the request fails, it falls back to the voice built into the browser, so the demo always speaks.

## Built with

- **Next.js 15** and **React 19**: the web framework
- **Tailwind CSS**: styling
- **React Three Fiber**: the 3D camera model
- **React Leaflet**: the hazard map
- **Motion** (Framer Motion): animations
- **ElevenLabs**: text-to-speech

## Run it locally

You need **Node.js 18 or newer**.

```bash
cd website/buildingblocs
npm install
npm run dev
```

Then open http://localhost:3000.

To use the ElevenLabs voice, create `.env.local` in this folder:

```
ELEVENLABS_API_KEY=your_key_here
```

### Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Starts the app with live reload |
| `npm run build` | Builds the app for production |
| `npm run start` | Runs the production build |
| `npm run lint` | Checks the code with ESLint |

## Team

Built by Team b25 (Kendrick, Wei Chong, Tony and Mahek) for BuildingBloCS 2025.

## License

MIT. See [LICENSE](../../LICENSE).
