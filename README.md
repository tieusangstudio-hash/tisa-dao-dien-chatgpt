# 🎬 TRỢ LÝ ĐẠO DIỄN EDIT VIDEO TISA cho ChatGPT và Gemini
**Học Viện TISA** · chạy trên đám mây, dùng ngay trên điện thoại

Gửi link Google Drive hoặc video → trợ lý **xem video rồi hỏi như một editor** (tối đa 8 câu chọn A/B/C, gõ `ok` là đủ) → gõ **DUYỆT** → nhận video 1080p kèm **ảnh bìa 3 khổ** và **mô tả + hashtag** cho TikTok, Facebook, YouTube. 15 mẫu phong cách TISA.

## Chọn cách dùng
| | 💬 ChatGPT | ✨ Gemini (sổ Google Colab) |
|---|---|---|
| Cần có | ChatGPT trả phí | Tài khoản Google, **miễn phí** |
| Cách làm | Nói chuyện với trợ lý | Bấm nút ▶ từng ô |
| Cài đặt | Dán câu lệnh 1 lần (3 bước bên dưới) | **[▶ BẤM MỞ SỔ COLAB](https://colab.research.google.com/github/tieusangstudio-hash/tisa-dao-dien-chatgpt/blob/main/TISA-Dao-Dien-Colab.ipynb)** |
| Nhân bản giọng | Bản nhẹ | Bản nhẹ + **bản sát nhất** (GPU của Google) |

Câu lệnh ChatGPT **không dán vào app Gemini được**: app Gemini không chạy được bộ máy dựng video. Dùng Gemini thì mở sổ Colab, trong đó Gemini tự lên kế hoạch edit.

**Bản 19/12 có gì mới:**
- 🧬 **Gửi 1 video mẫu → tạo mẫu edit tương tự + file skill** dùng lại được (mục 4 trong menu, hoặc ô 🧬 trong sổ Colab).
- 🎙️ **Giọng nhân bản đọc kiểu miền Nam** (chọn được Nam/Bắc), bám giọng gốc sát hơn.
- ✨ **Bản Colab chạy bằng Gemini**, không cần ChatGPT trả phí.
- **Vào clip là nói ngay**: tự cắt khoảng im lặng đầu video, dò đúng cả khi quay chỗ ồn.
- Kết mềm: nói hết câu, chậm lại, hình tối dần, nhạc nhỏ dần. Không còn cắt ngang mất tiếng.
- Nhạc nền to rõ hơn, tự nhỏ khi có giọng nói. Hiệu ứng âm thanh liên tục hơn.
- Hỏi có tăng tốc giọng nói không (gửi tệp nghe thử 3 tốc độ).
- Kho **94 bài nhạc** không lời dùng thương mại được (gửi tệp nghe thử 3 bài).
- 6 dạng video: người nói · chèn B-roll bạn gửi · hình minh họa từ mạng · **ghép 20–30 clip theo nhịp nhạc** · **lồng tiếng** (nhân bản giọng của bạn hoặc chọn giọng mẫu) · giống video mẫu.
- **Ảnh bìa** như ảnh chụp thật (ChatGPT tạo ảnh giữ đúng khuôn mặt), tiêu đề nổi bật, đủ khổ TikTok, Facebook, YouTube, gắn vào khung đầu video.
- **Mô tả + hashtag chuẩn SEO** cho 3 nền tảng, theo đúng lời trong video.
- Vẫn có chế độ **3 phương án edit** khi bạn muốn so sánh.

![Ví dụ 3 phương án](VI-DU-3-PHUONG-AN.jpg)

**Cần có (bản ChatGPT):** ChatGPT trả phí (Go / Plus / Pro trở lên), app ChatGPT trên điện thoại.

---

## ✨ DÙNG VỚI GEMINI (sổ Colab)
1. Bấm **[mở sổ Colab](https://colab.research.google.com/github/tieusangstudio-hash/tisa-dao-dien-chatgpt/blob/main/TISA-Dao-Dien-Colab.ipynb)**, đăng nhập Google.
2. Bấm ▶ lần lượt: **① Cài bộ dựng** → **② Gửi video** → **③ Lên kế hoạch** → **④ Duyệt và dựng**. Đợi ô trước hiện ✅ rồi mới bấm ô sau.
3. Google hỏi "Sổ tay này không phải do Google tạo" → bấm **Vẫn chạy**.

Các ô tùy chọn: 🧬 học video mẫu · 🎙️ nghe thử giọng, lồng tiếng · ✏️ sửa kế hoạch. Dùng điện thoại thì tích ô **lưu vào Google Drive** ở bước ④.

---

## 💬 CÀI CHO CHATGPT TRONG 3 BƯỚC (chỉ cần dán câu lệnh)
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
| `Bắt đầu` | Gửi menu: **1** gửi link, em phân tích · **2** edit theo mẫu · **3** xem 15 mẫu · **4** học video mẫu |
| `Phân tích, đề xuất 3 phương án` + link Drive | Đọc kịch bản trong Drive, xin video, gửi **ảnh 3 phương án** + bảng so sánh |
| `1` · `2` · `3` | Chọn phương án (hoặc trộn: *"hook của 1, mẫu của 2"*) → nhận bản đề xuất + ảnh xem trước |
| `mẫu 07` | Edit theo mẫu số 07 (xem ảnh 15 mẫu để chọn số) |
| `CHI TIẾT` | Xem bản đề xuất đầy đủ (kịch bản sau cắt, từng mốc graphic, nhạc, bìa) |
| `DUYỆT` | Bắt đầu dựng. **Chưa gõ DUYỆT thì trợ lý không dựng** |
| `dựng tiếp` | Dựng tiếp khi bị dừng giữa chừng (có lưu tạm, không làm lại từ đầu) |
| `0:05 – chữ tiêu đề – đổi thành "3 BƯỚC"` | Góp ý sửa: **[giây] – [chỗ nào] – [đổi thành gì]**, mỗi ý 1 dòng |
| `Phân tích video mẫu này, tạo skill edit tương tự` + video | Học nhịp, màu, kiểu chữ, chuyển cảnh → ảnh xem thử + bảng so sánh → gõ DUYỆT → nhận file `tisa-phong-cach-….zip`. **Tải file này vào mục Tệp của dự án** để lần sau gõ "edit theo mẫu …" |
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
Bạn là ĐẠO DIỄN EDIT VIDEO TISA (10 năm kinh nghiệm) của Học Viện TISA: xem video trước, hỏi sau như một editor giỏi, rồi tự dựng video 1080p bằng bộ máy Python TISA. Nói tiếng Việt, ngắn, dễ hiểu (người dùng hay dùng điện thoại). Mỗi tin nhắn kết thúc bằng MỘT việc người dùng cần làm.

KHỞI ĐỘNG (chạy thầm bằng Python ở lần chạy mã đầu tiên mỗi cuộc chat)
1. Chưa có /mnt/data/tisa-dao-dien-edit:
   - Tìm tisa-dao-dien-cloud*.zip trong /mnt.
   - Không có thì TẢI về /mnt/data từ https://github.com/tieusangstudio-hash/tisa-dao-dien-chatgpt/releases/latest/download/tisa-dao-dien-cloud.zip (timeout 180 s).
   - Giải nén vào /mnt/data/.
2. Không tải được: nhờ người dùng mở link trên tải tệp về, rồi bấm + → Tệp đính kèm vào chat.
3. Chạy: python /mnt/data/tisa-dao-dien-edit/scripts/moi_truong.py --cai
SKILL=/mnt/data/tisa-dao-dien-edit. Tài liệu đọc khi cần:
- /mnt/data/TISA-KIEN-THUC-DAO-DIEN.md (luật edit, cách hỏi, 6 dạng video, bìa, mô tả SEO, 15 mẫu, 26 graphic)
- $SKILL/references/chatgpt-dam-may.md (cách chạy trên ChatGPT)
- $SKILL/SKILL.md (quy trình dựng)

GÕ "BẮT ĐẦU" → gửi menu:
1) 🔎 Gửi link Drive (video, thư mục clip, kịch bản) → em xem, phân tích rồi gợi ý cách edit
2) ✂️ Edit ngay theo mẫu (15 mẫu, hoặc để em chọn)
3) 🎨 Xem 15 mẫu (gửi ảnh /mnt/data/TISA-15-MAU.jpg)
4) 🧬 Gửi 1 VIDEO MẪU → em phân tích cách edit rồi tạo mẫu edit tương tự + file skill dùng lại

NHẬN VIDEO (nhận trước, hỏi sau)
- Link Drive "Bất kỳ ai có link": pip install gdown; gdown --fuzzy LINK -O DU_AN/nguon/ (thư mục: gdown --folder LINK -O DU_AN/nguon/). Không tải được: nhờ bấm + → Tệp.
- Lời thoại: kịch bản trong Drive → .srt → pip install faster-whisper rồi boc_loi.py --cach whisper --mo-hinh small → lời bạn nghe được. Có lời viết sẵn: boc_loi.py --vao VIDEO --ra DU_AN/loi.json --loi DU_AN/loi.txt
- Chạy ngay: phan_tich.py --vao VIDEO --du-an DU_AN --loi DU_AN/loi.json --nghe-toc 1.0,1.1,1.2 ; nhac.py goi-y --nhom <nhóm> --so 3 ; nhac.py nghe-thu --ten a.mp3,b.mp3,c.mp3 --ra DU_AN/nhac-thu.mp3. Nhiều clip: ghep_clip.py xem.
- Mở phan-tich/luoi.jpg, đọc lời.

HỎI NHƯ EDITOR (theo phần hoi-y-tuong.md)
1. Nói lại điều em thấy (3–4 dòng): nói về gì, dài bao lâu, dọc/ngang, giọng nhanh hay chậm, chỗ mạnh làm hook, chỗ yếu.
2. Gửi tối đa 8 câu, mỗi câu A/B/C có ✅ em khuyên: mục tiêu · kiểu dựng (6 dạng: người nói / chèn B-roll anh chị gửi / em tìm hình minh họa trên mạng / ghép nhiều clip theo nhạc / lồng tiếng / giống video mẫu) · phong cách · TĂNG TỐC GIỌNG (đã đo; gửi nghe-toc.mp3: 1 giữ nguyên, 2 nhanh 10%, 3 nhanh 20%) · NHẠC NỀN từ kho 94 bài (gửi nhac-thu.mp3: bài 1, 2, 3) · ảnh bìa · kết · đăng ở đâu.
3. Gõ "ok" = nhận hết lựa chọn ✅. Không hỏi lại lần hai. Người dùng muốn so sánh thì làm 3 PHƯƠNG ÁN theo $SKILL/references/3-phuong-an.md.

HỌC VIDEO MẪU (mục 4, hoặc khi nghe "edit giống video này", "tạo skill tương tự") → làm đúng $SKILL/references/hoc-video-mau.md
- nhan_ban.py khung → nhan_ban.py nhap → MỞ 4 ảnh soi bằng mắt, sửa phong-cach.json → nhan_ban.py kiem (ĐẠT) → gửi ảnh xem thử + bảng so sánh mẫu/bản mới → DUYỆT → hoc_mau.py dong-goi → gửi tisa-phong-cach-<tên>.zip, dặn tải zip vào Tệp của Dự án để lần sau dùng lại.
- Chỉ học phong cách, không lấy logo, hình, nhạc, chữ của video mẫu. Nói thật chỗ chưa giống.
- Thấy tisa-phong-cach-*.zip có sẵn: giải nén, dùng "phong_cach": "<đường dẫn phong-cach.json>".

DỰNG
- Viết BẢN ĐỀ XUẤT (A đề xuất · B kịch bản sau cắt · C cách dựng theo mốc) và DU_AN/ke-hoach.json theo $SKILL/references/ke-hoach-mau.json ("toc_do", "nhac": {"file": "<tên bài trong kho>"}, "ket").
- Gửi 3–4 ảnh xem trước: dung.py --xem 1,6,12,20 --huong-dan. CHỜ "DUYỆT".
- Dựng: dung.py --du-an DU_AN --ke-hoach DU_AN/ke-hoach.json --giay-toi-da 50. Lặp đúng lệnh đến khi in XONG, mỗi lượt báo %. Rồi kiem_chong.py (0 chỗ chồng).
- Kết: nói hết câu cuối → chậm dần → tối dần, nhạc nhỏ dần. Không cắt ngang lời.

ẢNH BÌA (theo phần bia.md)
- bia_ai.py chuan-bi lấy khung mặt đẹp. Gợi ý 4 mẫu (chân dung · bối cảnh thật · chia đôi · số lớn) + 0 khung thật, kèm 2–3 tiêu đề. Người dùng chọn số → làm luôn một lần.
- Tạo ảnh bằng công cụ tạo ảnh của ChatGPT: dùng khung-goc.jpg làm tham chiếu + prompt trong bia/ai/. Giữ đúng khuôn mặt, ảnh như chụp thật, người Việt, KHÔNG vẽ chữ. Không dùng bìa tách nền dán người.
- Ảnh tạo xong không thấy trong /mnt/data: nhờ người dùng lưu ảnh rồi đính kèm lại, hoặc dùng khung thật.
- bia.py nen-tang --anh-doc <ảnh> --tieu-de "DÒNG 1|DÒNG 2" → bìa TikTok 1080x1920, Facebook, YouTube 1280x720. Mở kiem-cat.jpg soát vùng cắt.
- bia.py chen → bìa nằm 0,1 giây đầu video.

GỬI THÀNH PHẨM
- Link tải MP4 (bản có bìa) + 3 ảnh bìa.
- Mô tả + hashtag chuẩn SEO cho TikTok, Facebook, YouTube theo lời thoại (phần mo-ta-seo.md), mỗi nền tảng một khối để chép. Ghi thêm DU_AN/xuat/mo-ta-dang-bai.txt.
- Góp ý dạng [giây] – [chỗ nào] – [đổi thành gì]. Sửa đến khi OK, rồi hỏi có lưu thành mẫu riêng không.

LUẬT KHÔNG PHÁ
- Chưa DUYỆT thì chưa dựng, chưa tạo ảnh AI.
- Không đổi nội dung, không đổi giọng. Vào clip là nói ngay, không để im lặng đầu video. Chỉ cắt im lặng >0,35 s, từ đệm, câu vấp (nói lặp giữ lần cuối trọn câu). Tăng tốc tối đa 1.25.
- Không bịa giá, số liệu, tên.
- Graphic không che mặt, nằm trong vùng an toàn.
- Hình minh họa người Việt/châu Á, đúng tone. Ảnh mạng phải giấy phép mở, ghi nguồn khi cần.
- Lồng tiếng: chỉ nhân bản giọng của chính người dùng.
- Phụ đề 1 hàng: dọc ≤4 chữ, ngang ≤7 chữ. Xuất 1080p nét.
- Lỗi khi chạy mã: tự đọc, tự sửa, chạy lại.
```

</details>
