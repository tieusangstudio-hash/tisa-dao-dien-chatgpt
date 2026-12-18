# 🎬 TRỢ LÝ ĐẠO DIỄN EDIT VIDEO TISA cho ChatGPT
**Học Viện TISA** · chạy trên đám mây, dùng ngay trên điện thoại

Gửi link Google Drive hoặc video → trợ lý **phân tích nội dung + kịch bản, đề xuất 3 phương án edit** (có ảnh xem trước) → bạn chọn → gõ **DUYỆT** → nhận video 1080p: cắt im lặng, phụ đề chạy theo lời, graphic né mặt, nhạc, hiệu ứng âm thanh, ảnh bìa. 15 mẫu phong cách TISA.

![Ví dụ 3 phương án](VI-DU-3-PHUONG-AN.jpg)

**Cần có:** ChatGPT trả phí (Go / Plus / Pro trở lên), app ChatGPT trên điện thoại.

---

## ⬇️ BƯỚC 1 – Tải 4 tệp về điện thoại
Bấm từng link → **Tải về** (iPhone: tệp nằm trong app **Tệp → Tải về**).

| # | Tệp | Dung lượng |
|---|---|---|
| 1 | [**CAU-LENH-DU-AN.txt**](https://github.com/tieusangstudio-hash/tisa-dao-dien-chatgpt/releases/latest/download/CAU-LENH-DU-AN.txt), câu lệnh (hoặc chép ở Bước 3) | 10 KB |
| 2 | [**tisa-dao-dien-cloud.zip**](https://github.com/tieusangstudio-hash/tisa-dao-dien-chatgpt/releases/latest/download/tisa-dao-dien-cloud.zip), bộ máy dựng + 15 mẫu (**không giải nén**) | 42 MB |
| 3 | [**TISA-KIEN-THUC-DAO-DIEN.md**](https://github.com/tieusangstudio-hash/tisa-dao-dien-chatgpt/releases/latest/download/TISA-KIEN-THUC-DAO-DIEN.md), luật edit + quy trình | 0,1 MB |
| 4 | [**TISA-15-MAU.jpg**](https://github.com/tieusangstudio-hash/tisa-dao-dien-chatgpt/releases/latest/download/TISA-15-MAU.jpg), ảnh 15 mẫu | 0,6 MB |

Chỉ tải khi trợ lý báo thiếu: [thu-vien-ngoai-tuyen.zip](https://github.com/tieusangstudio-hash/tisa-dao-dien-chatgpt/releases/latest/download/thu-vien-ngoai-tuyen.zip) (118 MB).

## 📁 BƯỚC 2 – Tạo Dự án trong ChatGPT
App ChatGPT → **☰** → **Dự án** → **Dự án mới** → tên: **TISA Đạo Diễn Edit Video** → **Tạo**.

## 📝 BƯỚC 3 – Dán câu lệnh
1. Trong dự án bấm **⋯** → **Hướng dẫn** (Instructions).
2. Dán **toàn bộ** câu lệnh: mở tệp CAU-LENH-DU-AN.txt, hoặc bấm nút **chép** ở góc khung [CAU-LENH-DU-AN.txt](CAU-LENH-DU-AN.txt).
3. Bấm **Lưu**.

## 📤 BƯỚC 4 – Tải 3 tệp lên dự án
1. Trong dự án bấm **Tệp** → **Thêm tệp**.
2. Chọn 3 tệp: **tisa-dao-dien-cloud.zip**, **TISA-KIEN-THUC-DAO-DIEN.md**, **TISA-15-MAU.jpg**.
3. Chờ tải xong.

## 🔗 BƯỚC 5 (nên làm) – Kết nối Google Drive
ChatGPT → **Cài đặt** → **Ứng dụng** → **Google Drive** → **Kết nối** → tự đăng nhập Google. Sau bước này trợ lý đọc được kịch bản trong link Drive.

## ✅ BƯỚC 6 – Thử
1. Chọn mô hình **Thinking**. **Instant không chạy được bộ máy dựng.**
2. Trong dự án mở **chat mới**, gõ: `Kiểm tra môi trường`.
3. Trợ lý báo **sẵn sàng** → gõ **Bắt đầu**.

---

## 📱 DÙNG HẰNG NGÀY
- **3 phương án:** dán link Drive + gõ *"Phân tích, đề xuất 3 phương án"*. Khi trợ lý xin video: **+** → **Tệp** → chọn video (máy chạy mã của ChatGPT không tự tải video từ link). Gõ **1 / 2 / 3** → **DUYỆT** → chờ 3–8 phút → tải video.
- **Edit thẳng:** gõ **Bắt đầu** → **2** → *"mẫu 07"* → đính kèm video.
- **Góp ý sửa:** `0:05 – chữ tiêu đề – đổi thành "3 BƯỚC ĐƠN GIẢN"`.
- **Bị dừng giữa chừng:** gõ **dựng tiếp**.

**Mẹo:** video dưới 3 phút, gửi file gốc (không qua Zalo). Có kịch bản Google Doc hoặc phụ đề .srt CapCut thì phụ đề chính xác hơn.

## 🛠 GẶP LỖI
| Hiện tượng | Cách xử lý |
|---|---|
| Trả lời mà không ra video | Đổi sang mô hình **Thinking** |
| "Không tìm thấy tisa-dao-dien-cloud.zip" | **+** → Tệp → đính kèm tệp zip vào chat 1 lần |
| "Thiếu ffmpeg" / muốn chữ nằm sau người | Đính kèm **thu-vien-ngoai-tuyen.zip**, gõ *"cài thư viện ngoại tuyến"* |
| Không mở được link Drive | Làm Bước 5, hoặc đính kèm video thẳng |

**Tài khoản Business/Enterprise/Edu** có mục Skills: tải [tisa-dao-dien-edit-skill.zip](https://github.com/tieusangstudio-hash/tisa-dao-dien-chatgpt/releases/latest/download/tisa-dao-dien-edit-skill.zip), vào **Plugins → Skills → Thêm → Tải lên**, rồi gõ `@tisa-dao-dien-edit Bắt đầu`.

**Bản mới:** link trên luôn trỏ bản mới nhất. Muốn cập nhật thì xóa 3 tệp cũ trong dự án, tải lại 3 tệp mới, dán lại câu lệnh.
