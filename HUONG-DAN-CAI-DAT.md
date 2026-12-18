# CÀI TRỢ LÝ "ĐẠO DIỄN EDIT VIDEO TISA" LÊN CHATGPT
### Chạy trên đám mây, dùng được ngay trên điện thoại

Trợ lý nhận **link Google Drive** hoặc video gửi kèm. Có 2 cách làm việc:
- **Phân tích + đề xuất 3 phương án edit**, mỗi phương án có ảnh xem trước dựng từ chính video của bạn.
- **Dựng thẳng** video 1080p theo 1 trong 15 mẫu TISA.

Dựng gồm cắt im lặng, phụ đề, graphic né mặt, nhạc, hiệu ứng âm thanh và ảnh bìa. Bản đề xuất luôn gửi trước, bạn gõ **DUYỆT** thì trợ lý mới dựng.

> **Lưu ý tháng 12/2026:** OpenAI đã ngừng "GPT tùy chỉnh" (Custom GPT) từ 11/12/2026. Vì vậy bộ này cài theo **Dự án (Project)**, cách chạy được trên mọi gói trả phí và trên điện thoại. Tài khoản công ty (Business/Enterprise/Edu) có thêm **Cách B: Skill**.

---

## Trong thư mục này có gì

| Tệp | Dùng để |
|---|---|
| `1-CAU-LENH-DU-AN.txt` | Câu lệnh, dán vào ô **Hướng dẫn** của Dự án |
| `2-TAI-LEN-DU-AN/tisa-dao-dien-cloud.zip` | Bộ máy dựng + 15 mẫu + nhạc, SFX, font (42 MB). **Không giải nén**, tải lên nguyên tệp |
| `2-TAI-LEN-DU-AN/TISA-KIEN-THUC-DAO-DIEN.md` | Luật edit, quy trình, 3 phương án, 15 mẫu, 26 graphic |
| `2-TAI-LEN-DU-AN/TISA-15-MAU.jpg` | Ảnh giới thiệu 15 mẫu |
| `3-NEU-THIEU-THU-VIEN/thu-vien-ngoai-tuyen.zip` | Chỉ dùng khi trợ lý báo thiếu ffmpeg hoặc thiếu tách nền (118 MB) |
| `4-SKILL-CHATGPT-BUSINESS/tisa-dao-dien-edit-skill.zip` | Cách B, cho tài khoản có mục Skills |
| `TIN-NHAN-MAU.md` | Câu mẫu để gửi trợ lý |

**Cần có:** tài khoản ChatGPT trả phí (Go / Plus / Pro trở lên). Gói miễn phí giới hạn tệp và không kết nối được Google Drive.

---

## CÁCH A: DỰ ÁN (khuyên dùng, chạy trên điện thoại)

### Bước 0. Đưa thư mục này lên điện thoại
Tải cả thư mục `chatgpt-cloud` lên **Google Drive**. Trên điện thoại cài app **Google Drive**.
- **iPhone:** mở app **Tệp** → Duyệt → bật **Drive**.
- **Android:** chọn tệp từ Drive là có sẵn.

### Bước 1. Tạo dự án
1. Mở app **ChatGPT** → bấm **☰** (góc trái) → **Dự án** → **Dự án mới**.
2. Đặt tên: **TISA Đạo Diễn Edit Video** → **Tạo**.

### Bước 2. Dán câu lệnh
1. Trong dự án, bấm **⋯** (hoặc biểu tượng bánh răng) → **Hướng dẫn** (Instructions).
2. Mở tệp `1-CAU-LENH-DU-AN.txt`, **chọn tất cả → sao chép**, dán vào ô → **Lưu**.
   (7.200 ký tự, vừa ô hướng dẫn.)

### Bước 3. Tải 3 tệp lên dự án
1. Trong dự án, bấm **Tệp** (Files) → **Thêm tệp**.
2. Chọn từ Drive 3 tệp trong `2-TAI-LEN-DU-AN`:
   - `tisa-dao-dien-cloud.zip`
   - `TISA-KIEN-THUC-DAO-DIEN.md`
   - `TISA-15-MAU.jpg`
3. Chờ tải xong (tệp zip 42 MB, mạng yếu mất 1–2 phút).

### Bước 4. Kết nối Google Drive (để trợ lý đọc được link Drive và kịch bản)
1. ChatGPT → **Cài đặt** → **Ứng dụng** (Apps / Plugins) → **Google Drive** → **Kết nối**.
2. **Bạn tự đăng nhập Google** và bấm cho phép.
Bỏ qua bước này vẫn dùng được, chỉ là phải gửi video và kịch bản trực tiếp vào chat.

### Bước 5. Chọn mô hình biết chạy mã
Trong cuộc chat của dự án, chọn mô hình **Thinking** (hoặc bản có "suy nghĩ").
**Instant không chạy được bộ máy dựng.**

### Bước 6. Thử lần đầu
Trong dự án, tạo **cuộc chat mới**, gõ:
```
Kiểm tra môi trường
```
- Trợ lý báo **"san_sang": true** là xong. Gõ **Bắt đầu** để dùng.
- Báo **không thấy tisa-dao-dien-cloud.zip**: bấm **+** → **Tệp**, đính kèm `tisa-dao-dien-cloud.zip` vào chat một lần rồi gõ lại.
- Báo **thiếu ffmpeg**: đính kèm `3-NEU-THIEU-THU-VIEN/thu-vien-ngoai-tuyen.zip`, gõ *"cài thư viện ngoại tuyến"*.

---

## CÁCH B: SKILL (tài khoản Business / Enterprise / Edu)
1. ChatGPT trên máy tính → **Plugins** → thẻ **Skills** → **Thêm** → **Tải lên từ máy tính**.
2. Chọn `4-SKILL-CHATGPT-BUSINESS/tisa-dao-dien-edit-skill.zip` (42 MB, SKILL.md nằm ở gốc).
3. Chờ ChatGPT quét xong. Nếu báo *Needs Review* thì nhờ quản trị viên duyệt.
4. Dùng trong bất kỳ cuộc chat nào (cả điện thoại): gõ **@tisa-dao-dien-edit Bắt đầu**, hoặc chỉ cần gửi video kèm "edit giúp tôi".

---

## DÙNG HẰNG NGÀY TRÊN ĐIỆN THOẠI

**Muốn 3 phương án edit:**
1. Mở dự án → chat mới → dán link Drive (thư mục chứa video + kịch bản) → gõ **"Phân tích, đề xuất 3 phương án"**.
2. Trợ lý đọc kịch bản trong Drive, rồi nhờ bạn đính kèm video: **+** → **Tệp** → Drive → chọn video. (Máy chạy mã của ChatGPT không tự tải được video từ link.)
3. Nhận **ảnh so sánh 3 phương án** + bảng so sánh, gõ **1**, **2** hoặc **3** (hoặc trộn: *"hook của 1, mẫu của 2"*).
4. Đọc bản đề xuất + ảnh xem trước → gõ **DUYỆT**.
5. Chờ dựng. Video 30 giây mất khoảng 3–8 phút, trợ lý báo % từng lượt. Bấm link tải → **Lưu video**.

**Edit thẳng theo mẫu:** gõ **Bắt đầu** → chọn **2** → gõ số mẫu (vd **mẫu 07**) → đính kèm video.

**Mẹo cho kết quả đẹp:**
- Video nên **dưới 3 phút**, quay 1080p, gửi file gốc (đừng gửi qua Zalo/Messenger vì bị nén).
- Có **kịch bản** (Google Doc) hoặc **phụ đề .srt từ CapCut** thì phụ đề và chỗ cắt chính xác hơn nhiều.
- Muốn chèn B-roll thì gửi kèm clip/ảnh của bạn. Trên đám mây trợ lý không tải được B-roll từ mạng.

---

## GẶP LỖI

| Hiện tượng | Cách xử lý |
|---|---|
| Trợ lý trả lời nhưng không chạy mã, không ra video | Đổi sang mô hình **Thinking**. Instant không chạy được mã |
| "Không tìm thấy tisa-dao-dien-cloud.zip" | Đính kèm tệp zip vào chat một lần |
| "Thiếu ffmpeg" | Đính kèm `thu-vien-ngoai-tuyen.zip`, gõ *"cài thư viện ngoại tuyến"* |
| Chữ graphic nằm sau người không được | Bình thường khi thiếu tách nền. Muốn có thì đính kèm `thu-vien-ngoai-tuyen.zip` |
| Không mở được link Drive | Kiểm tra Bước 4, hoặc chia sẻ link "Bất kỳ ai có đường liên kết", hoặc đính kèm thẳng |
| Dựng giữa chừng bị dừng | Gõ **"dựng tiếp"**. Bộ máy có lưu tạm, chạy tiếp từ chỗ dừng |
| Video quá nặng không tải lên được | Cắt ngắn bớt hoặc xuất lại 1080p trong CapCut rồi gửi |

**Cập nhật bộ mới:** xóa 3 tệp cũ trong mục **Tệp** của dự án, tải 3 tệp mới lên, dán lại câu lệnh mới vào **Hướng dẫn**.
