# Cờ Phê Xả Chess

A static, Vietnamese-language demo for the Cờ Phê Xả Chess coffee shop and board-game experience. It runs without a backend and stores demo state in the browser's `localStorage`.

## Run locally

Open `index.html` in a browser, or serve this folder with any static file server:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish on GitHub Pages

In the repository settings, open **Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save. The site is served directly from `index.html`.

## Demo features

- Switch between customer and café-admin dashboards; shared demo state persists locally.
- Member barcode, customer profile, mock account flows, café menu/POS, play credits, hourly table rental, venue map and favorites.
- Matchmaking, match monitoring, tournament setup, reward inventory and leaderboard.
- Chess and xiangqi piece movement, five-in-a-row win detection, AI alert simulation, voice countdown and saved match history.
- Client-only camera board scanning with an on-device, user-trainable image-template classifier. Camera permission requires HTTPS or localhost; align the board with the 8×8 frame, teach the piece types used by the set, then scan. The detected chess pieces update the on-screen board. Samples stay in local storage and recognition quality depends on camera angle, lighting and training examples.
- Distinct synthesized Web Audio chimes for matchmaking, warnings, general notices and rewards; configure and preview them with the music-note button.
- Café owners can add food or drink menu items with a price and play-credit reward, then remove menu items. Changes appear immediately in the customer menu and POS; table-rental packages are managed separately.
- Members can choose an emoji avatar or upload a cropped profile photo, select an avatar-frame color, and personalize their digital membership card with one of four color themes. Avatar and card styling are stored locally in the browser.

All checkout, accounts, camera monitoring, map locations and AI actions are simulations. No payment, camera frames or personal data are sent to a server. Camera recognition uses image templates taught by the user; it is not a pre-trained chess vision model and does not infer a full game state or validate real-world moves. Board play validates basic legal movement; it is not a tournament-grade rules engine and does not model every check, draw or special-move rule.
