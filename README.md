<div align="center">

# 🚦 Vietnamese Traffic Sign Detection & Voice Alert App

**Ứng dụng Desktop nhận diện 12 loại biển báo giao thông Việt Nam từ video YouTube bằng YOLOv8 + PyQt5 kèm cảnh báo giọng nói tiếng Việt**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![YOLOv8](https://img.shields.io/badge/Ultralytics-YOLOv8-111F68?style=for-the-badge&logo=yolo&logoColor=white)](https://docs.ultralytics.com/)
[![PyQt5](https://img.shields.io/badge/GUI-PyQt5-41CD52?style=for-the-badge&logo=qt&logoColor=white)](https://riverbankcomputing.com/software/pyqt/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Video_Processing-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![Roboflow](https://img.shields.io/badge/Dataset-Roboflow_12_Classes-6706CE?style=for-the-badge)](https://universe.roboflow.com/pbl5v/traffic-sign-12-label-3syey)

<p>
  <strong>🌐 Ngôn ngữ / Language:</strong>
  <strong>Tiếng Việt</strong> | <a href="./README.en.md">English</a>
</p>

</div>

---

## 📖 Giới thiệu

Ứng dụng **PyQt5** (`TSD_UI_APP.py`) tích hợp mô hình **Ultralytics YOLOv8** (`traffic_sign_detection_model_v2.pt`) để nhận dạng **12 loại biển báo giao thông Việt Nam** trực tiếp từ liên kết video YouTube (`cap_from_youtube`) và phát **cảnh báo giọng nói tiếng Việt (`.mp3`)** ngay khi phát hiện biển báo mới.

### Tính năng chính
- **Giao diện 2 tab trực quan (PyQt5):**
  - **Nhận Diện:** Nhập URL video YouTube và bấm *Bắt Đầu Nhận Diện*.
  - **Cài Đặt:** Chọn file trọng số `.pt`, chỉnh `CONFIDENCE_THRESHOLD` (mặc định `0.3`), màu khung `GREEN` (`0, 255, 0`), kích thước frame `WIDTH × HEIGHT` (`650 × 470`) và lưu cấu hình ra file `seting.txt`.
- **Phát cảnh báo âm thanh tiếng Việt (`playsound`):** Có sẵn đủ **12 file `.mp3`** trong `voice/`.
- **Chống lặp âm thanh:** Kiểm tra lịch sử **4 frame liên tiếp** gần nhất (`d[0]+d[1]+d[2]+d[3]`) để tránh phát lặp cảnh báo khi một biển báo còn nằm trong khung hình.

---

## 🪧 12 lớp biển báo hỗ trợ (`data.yaml` & `voice/`)

Nguồn dataset: [Roboflow — `traffic-sign-12-label-3syey`](https://universe.roboflow.com/pbl5v/traffic-sign-12-label-3syey)

| Mã biển báo | File âm thanh cảnh báo | Ý nghĩa |
| :-: | --- | --- |
| `102` | `voice/Cam_di_nguoc_chieu.mp3` | Cấm đi ngược chiều |
| `106b` | `voice/Cam_xe_tai.mp3` | Cấm xe tải |
| `123a` | `voice/Cam_re_trai.mp3` | Cấm rẽ trái |
| `123b` | `voice/Cam_re_phai.mp3` | Cấm rẽ phải |
| `127` | `voice/Toc_do_toi_da_cho_phep.mp3` | Tốc độ tối đa cho phép |
| `128` | `voice/Cam_su_dung_coi.mp3` | Cấm sử dụng còi |
| `130` | `voice/Cam_dung_va_do_xe.mp3` | Cấm dừng và đỗ xe |
| `131a` | `voice/Cam_do_xe.mp3` | Cấm đỗ xe |
| `207b` | `voice/Giao_nhau_voi_duong_khong_uu_tien.mp3` | Giao nhau với đường không ưu tiên |
| `225` | `voice/Canh_bao_nguy_hiem_co_Tre_em.mp3` | Cảnh báo nguy hiểm có trẻ em |
| `245a` | `voice/Di_cham.mp3` | Đi chậm |
| `407a` | `voice/Duong_mot_chieu.mp3` | Đường một chiều |

---

## 📁 Cấu trúc thư mục

```text
traffic_sign_detection/
├── TSD_UI_APP.py                         # Ứng dụng GUI PyQt5 + YOLOv8 + phát âm thanh
├── PPP.ui                                # File thiết kế giao diện Qt Designer
├── traffic_sign_detection_model_v2.pt    # Trọng số YOLOv8 đã huấn luyện (12 lớp, ~52 MB)
├── data.yaml                             # Khai báo đường dẫn & nhãn 12 lớp
├── dataset.txt                           # Liên kết dataset Roboflow
├── voice/                                # 12 file MP3 cảnh báo giọng nói tiếng Việt
└── requirements.txt
```

---

## 🚀 Hướng dẫn cài đặt & chạy Local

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

1. Chuyển sang tab **Cài Đặt** nếu cần đổi file `.pt`, ngưỡng tin cậy hoặc kích thước cửa sổ.
2. Ở tab **Nhận Diện**, dán URL video YouTube có biển báo giao thông Việt Nam → bấm **Bắt Đầu Nhận Diện**.
3. Nhấn phím **`Space`** trên cửa sổ video để dừng.

---

## 🔭 Hướng cải thiện
- Hỗ trợ thêm nguồn video trực tiếp từ **webcam / file `.mp4` local** ngoài URL YouTube.
- Đưa việc phát âm thanh (`playsound`) sang luồng riêng (thread) để không làm khựng khung hình OpenCV khi đang đọc cảnh báo.
- Truyền `conf=CONFIDENCE_THRESHOLD` trực tiếp vào `model.predict(img, conf=CONFIDENCE_THRESHOLD)` để ngưỡng ở tab Cài Đặt có hiệu lực.

---

<div align="center">
  Made with ❤️ by <strong>Phạm Văn Minh</strong>
</div>
