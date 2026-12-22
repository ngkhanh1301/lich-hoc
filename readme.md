&lt;div align=&quot;center&quot;&gt;
  &lt;img src=&quot;./icon-192.png&quot; width=&quot;96&quot; height=&quot;96&quot; alt=&quot;Lịch Ôn Thi Chuyên icon&quot; /&gt;
  &lt;h1&gt;Lịch Ôn Thi Chuyên&lt;/h1&gt;
  &lt;p&gt;Ứng dụng PWA tối giản quản lý lịch học, tính số giờ ôn tập, đếm ngược ngày thi, theo dõi điểm thi thử và sổ tay lỗi sai — hoạt động mượt cả khi offline.&lt;/p&gt;
  &lt;p&gt;
    &lt;img src=&quot;https://img.shields.io/badge/PWA-Ready-1d4ed8?style=flat-square&quot; alt=&quot;PWA Ready&quot; /&gt;
    &lt;img src=&quot;https://img.shields.io/badge/Offline-First-16a34a?style=flat-square&quot; alt=&quot;Offline First&quot; /&gt;
    &lt;img src=&quot;https://img.shields.io/badge/Dark%20Mode-Supported-0f172a?style=flat-square&quot; alt=&quot;Dark Mode&quot; /&gt;
    &lt;img src=&quot;https://img.shields.io/badge/Dependencies-Zero-6b7280?style=flat-square&quot; alt=&quot;Zero Dependencies&quot; /&gt;
  &lt;/p&gt;
&lt;/div&gt;

---

## Tính năng nổi bật

- **Lịch học hôm nay (`Hôm nay`)**: Xem toàn bộ buổi học trong ngày, tick hoàn thành, theo dõi tiến độ theo `%` và tổng số giờ học trong ngày. Hỗ trợ ghi chú riêng từng ngày (tự nhận diện link tài liệu bấm mở ngay).
- **Lịch tuần linh hoạt (`Tuần`)**: Chuyển nhanh giữa chế độ **Theo ngày** và **Theo môn**. Một môn thêm được nhiều khung giờ lặp lại khác nhau trong tuần.
- **Tự động tính số giờ học**: Hiển thị thời lượng chi tiết ở từng buổi, từng môn, từng mục (**Môn chuyên**, **Cơ bản**, **Tự học**) và tổng thời lượng cả tuần — không giới hạn số phút/giờ.
- **Xuất ảnh thời khóa biểu (PNG)**: Tạo ảnh ngang độ nét cao (`1920px`) kèm đếm ngược kỳ thi chính và tổng số giờ/tuần, lưu ngay offline bằng HTML5 Canvas.
- **Sổ tay lỗi sai (`Lỗi sai`)**: Lưu lỗi sai kèm cách khắc phục, lọc theo môn học và trạng thái (*Cần ôn lại* / *Đã khắc phục*).
- **Kỳ thi & điểm thi thử (`Kỳ thi`)**: Đếm ngược nhiều mốc thi/deadline, ghi log điểm thi thử kèm biểu đồ xu hướng SVG (tự quy đổi về thang `10` khi trộn nhiều thang điểm).
- **Chế độ Sáng / Tối**: Nút chuyển nhanh ngay trên thanh tiêu đề, tự lưu lựa chọn.
- **Sao lưu & đồng bộ**:
  - Xuất / nhập file `.json` để sao lưu hoặc chuyển máy.
  - Tùy chọn kết nối **Firebase Realtime Database** bằng URL & mã đồng bộ riêng để tự động đồng bộ đa thiết bị.

---

## Cài đặt thành App trên điện thoại (Chrome Android)

1. Mở link GitHub Pages của trang web trên **Chrome Android**.
2. Chạm biểu tượng **⋮** ở góc trên bên phải → chọn **Cài đặt ứng dụng** *(Install app)* hoặc **Thêm vào màn hình chính**.
3. Xác nhận cài đặt — ứng dụng sẽ mở toàn màn hình với icon riêng và dùng được cả khi mất mạng.

---

## Bạn bè có dùng chung link được không?

**Có.** Ai mở link cũng dùng được bình thường và cài được thành app riêng.

- Mặc định toàn bộ lịch học, ghi chú, điểm số và sổ tay lỗi sai đều lưu **cục bộ (`localStorage`) ngay trên thiết bị của từng người** — dữ liệu hoàn toàn tách biệt, không ai nhìn thấy lịch của ai.
- **Lưu ý bảo mật:** Không chia sẻ URL Firebase và **mã đồng bộ** cá nhân cho người khác. Ai muốn đồng bộ nhiều máy hãy tự tạo URL Firebase hoặc mã đồng bộ riêng để tránh ghi đè dữ liệu.

---

## Mẹo nhỏ khi sử dụng

- **Học xuyên đêm (qua `00:00`)**: Vì app tính thời lượng trong từng ngày (`00:00` – `23:59`), hãy tách thành 2 buổi ở 2 ngày liên tiếp để vừa cộng giờ chính xác vừa dễ tick hoàn thành.
- **Cập nhật phiên bản mới**: Sau khi repo cập nhật file mới trên GitHub Pages, nếu trình duyệt còn giữ bản cũ hãy nhấn **`Ctrl + Shift + R`** (trên máy tính) để tải lại mà không bị ảnh hưởng dữ liệu đã lưu.

---

## Cấu trúc thư mục

```text
.
├── index.html      # Toàn bộ giao diện & logic ứng dụng (không dùng CDN ngoài)
├── manifest.json   # Cấu hình PWA (tên app, chế độ toàn màn hình, icon)
├── sw.js           # Service Worker cache vỏ ứng dụng theo cơ chế network-first
├── icon-192.png    # Icon ứng dụng 192×192 (phong cách One UI 9)
├── icon-512.png    # Icon ứng dụng 512×512 (phong cách One UI 9)
└── README.md       # Hướng dẫn & giới thiệu dự án
```

---

## Công nghệ sử dụng

- **HTML / CSS / Vanilla JavaScript** thuần (1 file `index.html`, nhẹ và chạy nhanh).
- **LocalStorage** + **Service Worker** (offline-first).
- **Canvas API** để xuất ảnh thời khóa biểu PNG & **Inline SVG** để vẽ biểu đồ điểm thi thử.
- **Firebase Realtime Database REST API** (tùy chọn, người dùng tự cấu hình).

---

&lt;p align=&quot;center&quot;&gt;Chúc bạn ôn tập bền bỉ, ngủ đủ giấc và đạt kết quả thật cao trong kỳ thi sắp tới!&lt;/p&gt;
