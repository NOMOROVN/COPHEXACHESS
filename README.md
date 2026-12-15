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
- On-device chess Object Detection using a 12-class ONNX model, draggable four-corner perspective calibration, 8×8 square mapping, automatic scanning and a café-owner monitoring panel. Camera permission requires HTTPS or localhost; frames stay in the browser and are not uploaded.
- Distinct synthesized Web Audio chimes for matchmaking, warnings, general notices and rewards; configure and preview them with the music-note button.
- Café owners can add food or drink menu items with a price and play-credit reward, then remove menu items. Changes appear immediately in the customer menu and POS; table-rental packages are managed separately.
- Members can choose an emoji avatar or upload a cropped profile photo, select an avatar-frame color, and personalize their digital membership card with one of four color themes. Avatar and card styling are stored locally in the browser.

All checkout, accounts, map locations and AI actions are demos. No payment, camera frames or personal data are sent to an application server. The browser downloads ONNX Runtime Web from jsDelivr when the detector is first used; recognition runs locally after that. The model weights are not included in this repository. Add a trained model at `models/chess_low_angle.onnx` or choose an `.onnx` file in the monitor. The supported model contract is a 640×640 RGB YOLOv8-style detector with 12 class scores and output shaped `[1, 16, N]` or `[1, N, 16]`. Camera detections map piece centers to squares; they do not track moves or verify chess legality. Board play validates basic legal movement; it is not a tournament-grade rules engine and does not model every check, draw or special-move rule.

## Huấn luyện Object Detection 12 lớp

Prepare a YOLO detection dataset with low-angle camera views similar to the café setup. Include varied boards, piece colors, lighting, glare, occlusion and camera distances; label each visible piece with a bounding box in YOLO format. Split independent games/recording sessions into train and validation sets to avoid nearly identical frames leaking between them.

Use the following class IDs in both the dataset YAML and annotations:

| ID | Class |
| ---: | --- |
| 0 | `black_bishop` |
| 1 | `black_king` |
| 2 | `black_knight` |
| 3 | `black_pawn` |
| 4 | `black_queen` |
| 5 | `black_rook` |
| 6 | `white_bishop` |
| 7 | `white_king` |
| 8 | `white_knight` |
| 9 | `white_pawn` |
| 10 | `white_queen` |
| 11 | `white_rook` |

Create `dataset/chess/data.yaml` (adjust paths to your dataset):

```yaml
path: dataset/chess
train: images/train
val: images/val
names:
  0: black_bishop
  1: black_king
  2: black_knight
  3: black_pawn
  4: black_queen
  5: black_rook
  6: white_bishop
  7: white_king
  8: white_knight
  9: white_pawn
  10: white_queen
  11: white_rook
```

Install Ultralytics in a Python environment, then train and export a 640×640 ONNX model:

```sh
python -m pip install ultralytics
yolo detect train model=yolo11n.pt data=dataset/chess/data.yaml imgsz=640 epochs=100 batch=16 project=runs/chess name=low_angle
yolo export model=runs/chess/low_angle/weights/best.pt format=onnx imgsz=640
mkdir -p models
cp runs/chess/low_angle/weights/best.onnx models/chess_low_angle.onnx
```

Keep the class order unchanged. Export the standard YOLO detection output (4 box values followed by 12 class scores); do not use end-to-end/NMS export options. Start the site over HTTPS or `localhost`, switch to **Chủ quán** or open the player monitor, enable the camera, load the model, and drag the four orange handles to the board corners. The model file is generated locally and is intentionally not committed; the monitor also supports loading it directly from disk.
