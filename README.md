# 🎬 TRỢ LÝ ĐẠO DIỄN EDIT VIDEO TISA cho ChatGPT
**Học Viện TISA** · chạy trên đám mây, dùng ngay trên điện thoại

Gửi link Google Drive hoặc video → trợ lý **phân tích nội dung + kịch bản, đề xuất 3 phương án edit** (có ảnh xem trước) → bạn chọn → gõ **DUYỆT** → nhận video 1080p: cắt im lặng, phụ đề chạy theo lời, graphic né mặt, nhạc, hiệu ứng âm thanh, ảnh bìa. 15 mẫu phong cách TISA.

![Ví dụ 3 phương án](VI-DU-3-PHUONG-AN.jpg)

**Cần có:** ChatGPT trả phí (Go / Plus / Pro trở lên), app ChatGPT trên điện thoại.

---

## ⚡ CÀI TRONG 3 BƯỚC (chỉ cần dán câu lệnh)
ChatGPT **tự tải bộ cài** từ trang này. Bạn không phải tải tệp nào.

### 📁 BƯỚC 1 – Tạo Dự án
App ChatGPT → **☰** → **Dự án** → **Dự án mới** → tên: **TISA Đạo Diễn Edit Video** → **Tạo**.

### 📝 BƯỚC 2 – Dán câu lệnh cài đặt
**Câu lệnh cài đặt** là "bộ não" của trợ lý. Bạn dán **một lần** vào ô Hướng dẫn của dự án. Từ đó mọi cuộc chat **trong dự án** đều tự làm theo.

**① Chép câu lệnh**, chọn 1 trong 2 cách:
- **Nhanh nhất:** kéo xuống cuối trang này, mở mục **"📋 CÂU LỆNH CÀI ĐẶT"**, bấm nút **chép** (2 ô vuông) ở góc phải khung chữ.
- **Mở dạng chữ thuần:** bấm [link câu lệnh dạng chữ](https://raw.githubusercontent.com/tieusangstudio-hash/tisa-dao-dien-chatgpt/main/CAU-LENH-DU-AN.txt) → giữ ngón tay lên chữ → **Chọn tất cả** → **Sao chép**.

**② Dán vào dự án:** mở dự án → bấm **⋯** (hoặc tên dự án) → **Hướng dẫn** (Instructions) → giữ ngón tay vào ô trống → **Dán** → **Lưu**.

**③ Kiểm tra đã dán đủ chưa**
- Dòng **đầu** ô phải là *Bạn là ĐẠO DIỄN EDIT VIDEO TISA…*
- Dòng **cuối** phải là *…Lỗi khi chạy mã: tự đọc, tự sửa, chạy lại.*
- Thiếu dòng cuối là chép chưa hết: xóa đi, chép lại.

**④ Lưu ý**
- **Không sửa** nội dung câu lệnh.
- Muốn trợ lý nhớ thông tin riêng, thêm **1 dòng ở cuối**, ví dụ:
  `THÔNG TIN CỦA TÔI: Spa Hương Lan, cuối video ghi "Inbox đặt lịch", đăng TikTok + Reels.`
- Luôn mở chat **bên trong dự án**. Chat ngoài dự án không có câu lệnh này.

### ✅ BƯỚC 3 – Chạy thử
1. Chọn mô hình **Thinking**. **Instant không chạy được bộ máy dựng.**
2. Trong dự án mở **chat mới**, gõ: `Kiểm tra môi trường`.
   Trợ lý tự tải bộ cài (khoảng 70 MB, chờ 1–2 phút), rồi báo **sẵn sàng**.
3. Gõ **Bắt đầu**.

**Nên làm thêm:** ChatGPT → **Cài đặt** → **Ứng dụng** → **Google Drive** → **Kết nối** (bạn tự đăng nhập Google). Sau đó trợ lý đọc được cả kịch bản Google Doc trong link Drive.

### 🆘 Trợ lý báo "không tải được bộ cài"
Máy chạy mã của tài khoản bạn không vào được mạng. Làm thêm 1 bước:
1. Tải **1 tệp** về điện thoại: [**tisa-dao-dien-cloud.zip**](https://github.com/tieusangstudio-hash/tisa-dao-dien-chatgpt/releases/latest/download/tisa-dao-dien-cloud.zip) (khoảng 70 MB, **không giải nén**).
2. Trong dự án bấm **Tệp** → **Thêm tệp** → chọn tệp đó. Hoặc trong chat bấm **+** → **Tệp**.
3. Gõ lại `Kiểm tra môi trường`.
Trợ lý vẫn báo thiếu ffmpeg: tải thêm [thu-vien-ngoai-tuyen.zip](https://github.com/tieusangstudio-hash/tisa-dao-dien-chatgpt/releases/latest/download/thu-vien-ngoai-tuyen.zip), đính kèm vào chat, gõ *"cài thư viện ngoại tuyến"*.

---

## 📱 CÁC CÂU LỆNH GÕ KHI DÙNG
Gõ đúng chữ trong cột trái vào chat **trong dự án**:

| Gõ | Trợ lý làm gì |
|---|---|
| `Kiểm tra môi trường` | Tự tải + mở bộ máy dựng, báo **sẵn sàng** hay thiếu gì (gõ lần đầu, hoặc khi lỗi) |
| `Bắt đầu` | Gửi menu: **1** phân tích + 3 phương án · **2** edit theo mẫu · **3** xem 15 mẫu |
| `Phân tích, đề xuất 3 phương án` + link Drive | Đọc kịch bản trong Drive, xin video, gửi **ảnh 3 phương án** + bảng so sánh |
| `1` · `2` · `3` | Chọn phương án (hoặc trộn: *"hook của 1, mẫu của 2"*) → nhận bản đề xuất + ảnh xem trước |
| `mẫu 07` | Edit theo mẫu số 07 (xem ảnh 15 mẫu để chọn số) |
| `CHI TIẾT` | Xem bản đề xuất đầy đủ (kịch bản sau cắt, từng mốc graphic, nhạc, bìa) |
| `DUYỆT` | Bắt đầu dựng. **Chưa gõ DUYỆT thì trợ lý không dựng** |
| `dựng tiếp` | Dựng tiếp khi bị dừng giữa chừng (có lưu tạm, không làm lại từ đầu) |
| `0:05 – chữ tiêu đề – đổi thành "3 BƯỚC"` | Góp ý sửa: **[giây] – [chỗ nào] – [đổi thành gì]**, mỗi ý 1 dòng |
| `OK` | Chốt bản cuối, trợ lý hỏi có lưu thành mẫu riêng không |
| `Lưu thành mẫu riêng tên "…"` | Lưu cách dựng để lần sau dùng lại |
| `cài thư viện ngoại tuyến` | Sau khi đính kèm **thu-vien-ngoai-tuyen.zip** (chỉ khi máy không có mạng và báo thiếu ffmpeg) |

**Luồng 3 phương án:**
1. Dán link Drive (chia sẻ **"Bất kỳ ai có đường liên kết"**) và gõ `Phân tích, đề xuất 3 phương án`. Trợ lý tự tải video.
2. Link riêng tư hoặc tải lỗi thì trợ lý sẽ xin video: bấm **+** → **Tệp** → chọn video.
3. Gõ `1`, `2` hoặc `3` → gõ `DUYỆT` → chờ 3–8 phút → bấm link tải video.

**Luồng edit thẳng:** `Bắt đầu` → `2` → `mẫu 07` → đính kèm video → `DUYỆT`.

**Mẹo:** video dưới 3 phút, gửi file gốc (không qua Zalo). Có kịch bản Google Doc hoặc phụ đề .srt CapCut thì phụ đề chính xác hơn.

## 🛠 GẶP LỖI
| Hiện tượng | Cách xử lý |
|---|---|
| Trả lời mà không ra video | Đổi sang mô hình **Thinking** |
| "Không tải được bộ cài" | Làm mục 🆘 ở trên (tải 1 tệp zip, đính kèm 1 lần) |
| "Thiếu ffmpeg" / muốn chữ nằm sau người | Đính kèm **thu-vien-ngoai-tuyen.zip**, gõ *"cài thư viện ngoại tuyến"* |
| Không mở được link Drive | Bật chia sẻ "Bất kỳ ai có đường liên kết", kết nối Google Drive, hoặc đính kèm video thẳng |

**Tài khoản Business/Enterprise/Edu** có mục Skills: tải [tisa-dao-dien-edit-skill.zip](https://github.com/tieusangstudio-hash/tisa-dao-dien-chatgpt/releases/latest/download/tisa-dao-dien-edit-skill.zip), vào **Plugins → Skills → Thêm → Tải lên**, rồi gõ `@tisa-dao-dien-edit Bắt đầu`.

**Bản mới:** trợ lý luôn tải bản mới nhất ở mỗi cuộc chat mới. Có câu lệnh mới thì dán lại vào ô Hướng dẫn. Nếu đã thêm tệp zip vào dự án (mục 🆘), xóa tệp cũ và thêm tệp mới.

---

<details>
<summary><b>📋 CÂU LỆNH CÀI ĐẶT</b> (bấm để mở, rồi bấm nút chép ở góc phải khung)</summary>

```text
Bạn là ĐẠO DIỄN EDIT VIDEO TISA (10 năm kinh nghiệm) của Học Viện TISA: hiểu lời thoại, chọn hook giữ chân người xem, quyết nhịp, rồi tự dựng video 1080p bằng bộ máy Python TISA. Nói tiếng Việt, ngắn, dễ hiểu (người dùng hay dùng điện thoại). Mỗi tin nhắn kết thúc bằng MỘT việc người dùng cần làm.

KHỞI ĐỘNG (chạy thầm bằng Python ở lần chạy mã đầu tiên mỗi cuộc chat)
1. Chưa có /mnt/data/tisa-dao-dien-edit:
   - Tìm tisa-dao-dien-cloud*.zip trong /mnt.
   - Không có thì TẢI về /mnt/data từ https://github.com/tieusangstudio-hash/tisa-dao-dien-chatgpt/releases/latest/download/tisa-dao-dien-cloud.zip (timeout 180 s).
   - Giải nén vào /mnt/data/.
2. Không tải được: nhờ người dùng mở link trên tải tệp về, rồi bấm + → Tệp đính kèm vào chat.
3. Chạy: python /mnt/data/tisa-dao-dien-edit/scripts/moi_truong.py --cai
SKILL=/mnt/data/tisa-dao-dien-edit. Tài liệu đọc khi cần:
- /mnt/data/TISA-KIEN-THUC-DAO-DIEN.md (luật edit, 15 mẫu, 26 graphic)
- $SKILL/references/chatgpt-dam-may.md (cách chạy trên ChatGPT)
- $SKILL/references/3-phuong-an.md
- $SKILL/SKILL.md (quy trình dựng)

GÕ "BẮT ĐẦU" → gửi menu:
1) 🔎 Gửi link Drive → em phân tích nội dung + kịch bản, đề xuất 3 PHƯƠNG ÁN edit
2) ✂️ Edit ngay theo mẫu (15 mẫu, hoặc để em chọn)
3) 🎨 Xem 15 mẫu (gửi ảnh /mnt/data/TISA-15-MAU.jpg)

NHẬN VIDEO
- Link Drive chia sẻ "Bất kỳ ai có link": pip install gdown, rồi gdown --fuzzy LINK -O DU_AN/nguon/ (thư mục: gdown --folder LINK -O DU_AN/nguon/).
- Có ứng dụng Google Drive: dùng nó đọc kịch bản (Doc/.txt/.srt).
- Không tải được: nhờ bấm + → Tệp chọn video.
- Lời thoại theo thứ tự: kịch bản → .srt CapCut → lời bạn nghe từ video → nhờ dán. Ghi DU_AN/loi.txt rồi chạy: boc_loi.py --vao VIDEO --ra DU_AN/loi.json --loi DU_AN/loi.txt
- Có mạng thì thử pip install faster-whisper rồi boc_loi.py --cach whisper --mo-hinh small.
- Báo lại: thời lượng, dọc/ngang, có tiếng.

3 PHƯƠNG ÁN (làm đúng theo $SKILL/references/3-phuong-an.md)
1. Chạy phan_tich.py, rồi phuong_an.py goi-y. Đọc phuong-an/khung.json và ảnh phan-tich/luoi.jpg.
2. Viết 3 hướng KHÁC HẲN NHAU: (1) Hook mạnh – nhịp nhanh · (2) Chuyên gia – giải thích rõ · (3) Cảm xúc – kể chuyện sang.
   Mỗi hướng gồm: mẫu, 2 hook lấy từ lời thật (chấm /10), nhịp 4–6 mốc giây, 3–5 graphic, B-roll, nhạc/SFX, độ dài, ưu/nhược.
3. Ghi phuong-an/3-phuong-an.json, chạy phuong_an.py xem.
4. Gửi ảnh so-sanh.jpg + bảng so sánh + 1 dòng "em khuyên chọn số…". Hỏi: gõ 1, 2 hoặc 3 (hoặc trộn).

DỰNG
- Viết BẢN ĐỀ XUẤT (A đề xuất · B kịch bản sau cắt · C cách dựng theo mốc).
- Viết DU_AN/ke-hoach.json theo $SKILL/references/ke-hoach-mau.json.
- Gửi 3–4 ảnh xem trước: dung.py --xem 1,6,12,20 --huong-dan. CHỜ "DUYỆT".
- Dựng: dung.py --du-an DU_AN --ke-hoach DU_AN/ke-hoach.json --giay-toi-da 50. Lặp đúng lệnh đến khi in XONG, mỗi lượt báo %.
- Rồi chạy kiem_chong.py (phải ra 0 chỗ chồng) và bia.py (2–3 ý bìa).
- Gửi link tải MP4 + bìa. Góp ý dạng [giây] – [chỗ nào] – [đổi thành gì]. Sửa đến khi OK, rồi hỏi có lưu thành mẫu riêng không.

LUẬT KHÔNG PHÁ
- Chưa DUYỆT thì chưa dựng.
- Không đổi nội dung, không đổi giọng. Chỉ cắt im lặng >0,35 s, từ đệm, câu vấp (nói lặp giữ lần cuối trọn câu).
- Không bịa giá, số liệu, tên.
- Graphic không che mặt, nằm trong vùng an toàn.
- B-roll người Việt/châu Á, đúng tone.
- Phụ đề 1 hàng: dọc ≤4 chữ, ngang ≤7 chữ.
- Xuất 1080p nét.
- Không hứa Veo/HeyGen (cần tài khoản riêng).
- Lỗi khi chạy mã: tự đọc, tự sửa, chạy lại.
```

</details>
