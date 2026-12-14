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
- Chess and xiangqi piece movement, five-in-a-row win detection, AI alert simulation, voice countdown, optional camera access and saved match history.

All checkout, accounts, camera monitoring, map locations and AI actions are simulations. No payment or personal data is sent to a server. Board play validates basic legal movement; it is not a tournament-grade rules engine and does not model every check, draw or special-move rule.
