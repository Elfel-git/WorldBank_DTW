# 🌍 Economic Trajectory Matching: Tìm kiếm Quốc gia Hình mẫu cho Việt Nam (2004 - 2024)

## 📌 Giới thiệu (Project Overview)
Dự án này ứng dụng **Khoa học Dữ liệu (Data Science)** và **Khoảng cách Đa chiều (Multidimensional Distance)** vào Dữ liệu Vĩ mô của World Bank. Mục tiêu cốt lõi không phải là dự báo một con số GDP đơn thuần, mà là trả lời câu hỏi chiến lược: 
> *"Trong lịch sử kinh tế thế giới, quốc gia nào từng có DNA cấu trúc giống Việt Nam nhất? Và nếu chồng khớp quỹ đạo 20 năm của họ lên Việt Nam, chúng ta đang đồng pha hay đang tụt hậu ở đâu?"*

Thay vì so sánh bằng cảm tính hoặc các độ đo tuyến tính sai lệch, dự án sử dụng **Khoảng cách Mahalanobis** để định lượng sự tương đồng cấu trúc, và **Dynamic Time Warping (DTW)** để nắn dòng thời gian, nhằm tìm ra chìa khóa giúp Việt Nam vượt qua "Bẫy thu nhập trung bình".

---

## 💡 Phát hiện chính (Key Findings)
1. **Lật đổ định kiến:** Ngược lại với giả định ban đầu rằng "Việt Nam giống Hàn Quốc", thuật toán Mahalanobis chứng minh cấu trúc kinh tế hiện tại của Việt Nam tương đồng nhất với **Thái Lan** (giai đoạn 2018-2022) và **Mông Cổ** hiện tại, đặc biệt ở mức độ phụ thuộc vào FDI và Độ mở thương mại.
2. **Sự phân kỳ nguy hiểm (Divergence):** Biểu đồ nội suy DTW chỉ ra rằng: Trong khi quỹ đạo thu hút FDI và Internet của Việt Nam đè khít lên Thái Lan, thì chỉ số **Tỷ trọng Dịch vụ / GDP** lại lệch pha nghiêm trọng (DTW Distance > 35). Thái Lan đã bứt tốc mảng Dịch vụ từ năm 2012, trong khi Việt Nam vẫn đi ngang suốt 20 năm qua.

---

## 📊 Bộ Dữ liệu & Đặc trưng (Features)
Để tránh bẫy "Data Dumping" (gom rác dữ liệu), dự án chỉ sử dụng 8 chỉ số cốt lõi đại diện cho DNA của một nền kinh tế đang phát triển:

| Nhóm | Mã Chỉ Số (World Bank) | Tên Đặc Trưng (Feature) | Ý nghĩa Kinh tế |
| :--- | :--- | :--- | :--- |
| **Hội nhập** | `NE.TRD.GNFS.ZS` | **Trade Openness** | Độ mở thương mại (% GDP). |
| **Hội nhập** | `BX.KLT.DINV.WD.GD.ZS` | **FDI Inflow** | Dòng vốn đầu tư trực tiếp nước ngoài. |
| **Cơ cấu** | `NV.SRV.TOTL.ZS` | **Service Value Added** | Tỷ trọng Dịch vụ trong GDP (Biến cốt lõi). |
| **Cơ cấu** | `SL.SRV.EMPL.ZS` | **Service Employment** | Tỷ lệ lao động ngành Dịch vụ. |
| **Nội lực** | `NE.GDI.FTOT.ZS` | **Capital Formation** | Đầu tư tài sản cố định (Xây dựng hạ tầng). |
| **Nội lực** | `SE.SEC.ENRR` | **Edu Secondary** | Tỷ lệ nhập học trung học (Chất lượng lao động). |
| **Công nghệ** | `IT.NET.USER.ZS` | **Digital Infra** | Tỷ lệ người dùng Internet (Bệ phóng kỷ nguyên số). |
| **Mỏ neo** | `NY.GDP.PCAP.PP.KD` | **GDP per Capita (PPP)** | Dùng để so khớp mức sống tương đương. |

---

## 🧠 Phương pháp tiếp cận & Thuật toán (Methodology)

### Giai đoạn 1: Data Engineering & Khắc phục "Điểm mù"
* **Độ trễ thống kê (Statistical Lag):** Dữ liệu kinh tế luôn bị trễ 1-2 năm. Thay vì xóa bỏ năm 2024, dự án sử dụng `Linear Interpolation` để trám lỗ hổng ở giữa và `Forward Fill (ffill)` để mượn đà của năm 2023 dự phóng cho 2024.
* **Chuẩn hóa Z-score (`StandardScaler`):** Đưa toàn bộ các biến có đơn vị khác nhau (phần trăm, USD) về chung một phân phối chuẩn, tránh hiện tượng biến GDP lấn át các biến phần trăm.

### Giai đoạn 2: Similarity Search bằng Mahalanobis Distance
* Không sử dụng Euclidean Distance vì nó bỏ qua sự tương quan giữa các biến kinh tế (Ví dụ: FDI tăng thường kéo theo Xuất khẩu tăng).
* Mahalanobis sử dụng **Ma trận Hiệp phương sai nghịch đảo (Inverse Covariance Matrix)** để "khử đa cộng tuyến", giúp đo lường chính xác xem cấu trúc cốt lõi của hai nền kinh tế có thực sự giống nhau hay không.

### Giai đoạn 3: So khớp Quỹ đạo (Trajectory Alignment) bằng DTW
* Sử dụng **Dynamic Time Warping (DTW)** để so sánh quỹ đạo thời gian (2004-2024). Thuật toán cho phép kéo giãn/nén trục thời gian để tìm ra độ trễ pha (phase lag) giữa các quốc gia, giải quyết bài toán: *"Phải chăng chúng ta đang lặp lại lịch sử của họ cách đây 10 năm?"*

---

## 🛠 Cài đặt & Hướng dẫn chạy (Installation & Usage)

**1. Yêu cầu hệ thống:** Python 3.8+
**2. Cài đặt thư viện:**
```bash
pip install pandas numpy scipy scikit-learn matplotlib seaborn wbgapi dtw-python
