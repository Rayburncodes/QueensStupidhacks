# ClashMoji — Brainrot Mirror

A web app that uses your camera to detect your face and hands, then shows Clash Royale–style goblin emotes and captions based on your mood. Strike a pose, get a vibe.

## What it does

- **Face detection** — [face-api.js](https://github.com/justadudewhohacks/face-api.js) detects your expression (happy, sad, angry, surprised, neutral, disgusted, fearful) and picks a matching goblin image and caption.
- **Hand detection** — [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) tracks your hands; show **both hands** to unlock the **6 7 Special** emote.
- **Emote collection** — Discover emotes by using the mirror; the collection page shows which ones you’ve unlocked (Goblins + 6 7 Special).
- **Manual override** — Dropdown to force a mood for demos when the camera isn’t available.
- **Sound** — Goblin laugh/cry and optional 6-7 track when the corresponding emotes are shown.

## Tech stack

- **HTML / CSS / JavaScript** (no build step)
- **face-api.js** — face detection, landmarks, expressions
- **MediaPipe Hands** — hand landmarks
- Assets: images in `brainrot/`, audio in `music/`, face-api models in `models/`

## Setup

1. **Clone the repo**
   ```bash
   git clone https://github.com/Rayburncodes/ClashMoji.git
   cd ClashMoji
   ```

2. **Face-api models**  
   Place the face-api model files in a `models/` folder at the project root. You need:
   - `tiny_face_detector_model-weights_manifest.json` + shard
   - `face_landmark_68_tiny_model-weights_manifest.json` + shard
   - `face_expression_model-weights_manifest.json` + shard  
   Download from the [face-api.js models repo](https://github.com/justadudewhohacks/face-api.js-models).

3. **Assets**
   - **brainrot/** — Add your goblin/meme images (e.g. `goblin-laugh.jpg`, `goblin-cry.jpg`, `goblin-tongue.png`, `goblin-greed.jpg`, `cr-67.jpg`). Paths are configured in `brainrotMap.json`.
   - **music/** — Optional: `background.mp3`, `crying-goblin-clash-royale.mp3`, `goblin-laugh-clash-royale-made-with-Voicemod.mp3`, `6-7-full.mp3`.

4. **Run**  
   Serve the folder over HTTP (e.g. `npx serve .`, or any static server). Open `index.html`. Allow camera access when prompted.

## Project structure

| Path | Description |
|------|-------------|
| `index.html` | Main mirror page (video + overlay + meme + controls) |
| `collection.html` | Emote collection (Goblins + 6 7 Special) |
| `script.js` | Face/hand detection, brainrot map loading, meme/sound logic |
| `style.css` | Layout and styles for mirror and collection |
| `brainrotMap.json` | Maps emotions (and `bothhands`) to image paths and captions |
| `brainrot/` | Goblin/meme images |
| `models/` | face-api.js model files (not included in repo) |
| `music/` | Audio files (optional) |

## Contributing

Contributors: [@Rayburncodes](https://github.com/Rayburncodes), [@kevinvalenciaa](https://github.com/kevinvalenciaa), [@Andrew126111](https://github.com/Andrew126111).

Feel free to open issues or pull requests.

## License

Use and modify as you like. No formal license specified.
