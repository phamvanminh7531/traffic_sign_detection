<div align="center">

# 🚦 Vietnamese Traffic Sign Detection & Voice Alert App

**PyQt5 Desktop App Detecting 12 Vietnamese Traffic Signs from YouTube Video Streams with YOLOv8 & Spoken Vietnamese Alerts**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![YOLOv8](https://img.shields.io/badge/Ultralytics-YOLOv8-111F68?style=for-the-badge&logo=yolo&logoColor=white)](https://docs.ultralytics.com/)
[![PyQt5](https://img.shields.io/badge/GUI-PyQt5-41CD52?style=for-the-badge&logo=qt&logoColor=white)](https://riverbankcomputing.com/software/pyqt/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Video_Processing-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![Roboflow](https://img.shields.io/badge/Dataset-Roboflow_12_Classes-6706CE?style=for-the-badge)](https://universe.roboflow.com/pbl5v/traffic-sign-12-label-3syey)

<p>
  <strong>🌐 Language / Ngôn ngữ:</strong>
  <a href="./README.md">Tiếng Việt</a> | <strong>English</strong>
</p>

</div>

---

## 📖 Overview

A **PyQt5** desktop application (`TSD_UI_APP.py`) powered by **Ultralytics YOLOv8** (`traffic_sign_detection_model_v2.pt`) that detects **12 Vietnamese traffic sign classes** from YouTube video URLs (`cap_from_youtube`) and plays **Vietnamese voice alerts (`.mp3`)** in real time.

### Key Features
- **Two-tab PyQt5 UI:**
  - **Detection (`Nhận Diện`):** Paste a YouTube video URL and start live inference.
  - **Settings (`Cài Đặt`):** Select custom `.pt` weights, adjust `CONFIDENCE_THRESHOLD` (default `0.3`), bounding box color `GREEN` (`0, 255, 0`), frame size `WIDTH × HEIGHT` (`650 × 470`), persisted to `seting.txt`.
- **Vietnamese Spoken Alerts (`playsound`):** Bundles all **12 `.mp3` voice clips** inside `voice/`.
- **Alert Debouncing:** Checks the previous **4 frame histories** (`d[0]+d[1]+d[2]+d[3]`) so the same sign does not repeatedly trigger audio while remaining on screen.

---

## 🪧 Supported Traffic Sign Classes (`data.yaml` & `voice/`)

Dataset source: [Roboflow — `traffic-sign-12-label-3syey`](https://universe.roboflow.com/pbl5v/traffic-sign-12-label-3syey)

| Sign Code | Voice Alert File | Meaning |
| :-: | --- | --- |
| `102` | `voice/Cam_di_nguoc_chieu.mp3` | No Entry (Wrong Way) |
| `106b` | `voice/Cam_xe_tai.mp3` | No Trucks |
| `123a` | `voice/Cam_re_trai.mp3` | No Left Turn |
| `123b` | `voice/Cam_re_phai.mp3` | No Right Turn |
| `127` | `voice/Toc_do_toi_da_cho_phep.mp3` | Maximum Speed Limit |
| `128` | `voice/Cam_su_dung_coi.mp3` | No Honking |
| `130` | `voice/Cam_dung_va_do_xe.mp3` | No Stopping & Parking |
| `131a` | `voice/Cam_do_xe.mp3` | No Parking |
| `207b` | `voice/Giao_nhau_voi_duong_khong_uu_tien.mp3` | Intersection with Minor Road |
| `225` | `voice/Canh_bao_nguy_hiem_co_Tre_em.mp3` | Children Crossing Warning |
| `245a` | `voice/Di_cham.mp3` | Slow Down |
| `407a` | `voice/Duong_mot_chieu.mp3` | One-Way Road |

---

## 📁 Project Structure

```text
traffic_sign_detection/
├── TSD_UI_APP.py                         # PyQt5 GUI + YOLOv8 + voice alert app
├── PPP.ui                                # Qt Designer UI definition
├── traffic_sign_detection_model_v2.pt    # Trained YOLOv8 weights (12 classes, ~52 MB)
├── data.yaml                             # Dataset paths & 12 class labels
├── dataset.txt                           # Roboflow dataset link
├── voice/                                # 12 Vietnamese MP3 alert clips
└── requirements.txt
```

---

## 🚀 Local Setup

```bash
git clone https://github.com/phamvanminh7531/traffic_sign_detection.git
cd traffic_sign_detection

python -m venv env
# Windows: env\Scripts\activate
# macOS / Linux: source env/bin/activate

pip install -r requirements.txt
pip install cap-from-youtube

python TSD_UI_APP.py
```

1. Optionally adjust model path, confidence threshold, or frame size in the **Settings** tab.
2. Paste a YouTube URL containing Vietnamese traffic signs in the **Detection** tab and click **Start**.
3. Press **`Space`** in the OpenCV window to exit.

---

## 🔭 Future Improvements
- Add local webcam and `.mp4` file inputs alongside YouTube URLs.
- Run audio playback (`playsound`) on a background thread so playback never stalls video rendering.
- Pass `conf=CONFIDENCE_THRESHOLD` into `model.predict(img, conf=CONFIDENCE_THRESHOLD)` so the Settings value actively filters detections.

---

<div align="center">
  Made with ❤️ by <strong>Pham Van Minh</strong>
</div>
