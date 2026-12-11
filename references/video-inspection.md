# Cách đọc file video (.mp4 / .mov) để kiểm tra

AI không "xem" trực tiếp được file video. Phải tách video thành dữ liệu đọc được: khung hình (ảnh), lời thoại (văn bản), thông số kỹ thuật. Chỉ nhận xét phần đã tách và xem thật; phần nào không tách được thì ghi rõ trong mục "Chưa kiểm chứng được" của báo cáo.

Yêu cầu: `ffmpeg` + `ffprobe` (bắt buộc). Nhận dạng giọng nói (ASR) là tùy chọn. Làm việc trong thư mục tạm, không ghi vào thư mục chứa video gốc. Đường dẫn có dấu tiếng Việt hoặc khoảng trắng: luôn đặt trong ngoặc kép.

---

## Bước 1. Thông số kỹ thuật

```bash
ffprobe -v error -show_entries format=duration:stream=codec_type,codec_name,width,height,r_frame_rate,sample_rate -of compact "video.mp4"
ffprobe -v error -show_entries format_tags -of compact "video.mp4"   # metadata: encoder, dấu hiệu C2PA
```

Ghi lại: tổng thời lượng (mốc 60 giây của YouTube Shorts), độ phân giải và tỉ lệ (9:16?), có âm thanh không. Nếu không phải 1080×1920 thì quy đổi số Safe Zone theo tỉ lệ (xem `safe-zone-and-remotion.md`).

## Bước 2. Khung hình: đọc chữ trên hình (OCR), watermark, CTA

```bash
mkdir -p frames
ffmpeg -v error -i "video.mp4" -vf "fps=1,scale=360:-1" frames/%03d.jpg             # 1 khung/giây, file 001 = giây 0
ffmpeg -v error -i "video.mp4" -vf "fps=1,scale=270:-1,tile=8x2" sheet_%02d.jpg      # bảng 16 khung/ảnh, xem nhanh cả video
```

- Xem **toàn bộ** các bảng `sheet_*.jpg` (mỗi bảng = 16 giây liên tiếp, đọc trái → phải, trên → dưới). Không bỏ đoạn nào.
- Đoạn nghi có lỗi (SĐT, URL, QR, logo app, chữ "100%", outro): cắt riêng khung lớn để đọc rõ:

```bash
ffmpeg -v error -y -ss 55 -i "video.mp4" -frames:v 1 -vf scale=540:-1 frame_55.jpg
```

- Soi kỹ 4 góc khung để tìm watermark (TikTok, CapCut, YouTube, Instagram).

## Bước 3. Đo Safe Zone bằng đường kẻ

Vẽ đường biên vùng an toàn lên khung hình (đưa về 1080×1920 trước, nên dùng luôn số chuẩn):

```bash
ffmpeg -v error -y -ss 4 -i "video.mp4" -frames:v 1 -vf "scale=1080:1920,\
drawbox=x=0:y=288:w=1080:h=3:color=lime:t=fill,\
drawbox=x=0:y=1248:w=1080:h=3:color=lime:t=fill,\
drawbox=x=780:y=840:w=3:h=1080:color=lime:t=fill,scale=540:960" safezone_4.jpg
```

Đường ngang trên = mép trên vùng an toàn (288 px); đường ngang dưới = mép dưới hộp nội dung (1248 px); đường dọc = giới hạn phải ở nửa dưới (780 px). Phụ đề, tiêu đề, CTA nằm **dưới** đường ngang dưới hoặc **bên phải** đường dọc (ở nửa dưới) → có nguy cơ bị UI che. Ảnh đã thu về 540×960 nên toạ độ đọc trên ảnh nhân 2 để ra px thật.

## Bước 4. Đoạn hình đứng yên (Static Video)

```bash
ffmpeg -i "video.mp4" -vf "freezedetect=n=0.003:d=2" -map 0:v -f null - 2>&1 | grep freeze_
```

Liệt kê các đoạn đứng yên ≥ 2 giây (`freeze_start`, `freeze_duration`). Ngưỡng `n=0.003` khá nhạy: phụ đề nhỏ thay đổi vẫn có thể bị tính là "đứng yên". Đối chiếu với khung hình ở Bước 2 trước khi kết luận; ghi rõ "chỉ phụ đề thay đổi" nếu đúng vậy.

## Bước 5. Lời thoại (ASR)

Tách âm thanh 16 kHz mono:

```bash
ffmpeg -v error -i "video.mp4" -vn -ac 1 -ar 16000 audio.wav
ffmpeg -i "video.mp4" -af volumedetect -vn -f null - 2>&1 | grep -E "mean_volume|max_volume"
```

Chọn công cụ nhận dạng theo thứ tự có sẵn trên máy (kiểm tra trước, **không tự cài thêm** khi người dùng chưa đồng ý):
1. Model tiếng Việt offline như **sherpa-onnx zipformer-vi** (có mốc thời gian từng từ). Nếu máy có skill `remotion-video-edit`, dùng script `scripts/transcribe_vi.py` của skill đó.
2. **Whisper / faster-whisper** nếu đã cài.
3. Không có công cụ nào: dựa vào **phụ đề cháy trên hình** ở Bước 2 làm bản lời thoại gần đúng, và ghi rõ trong báo cáo "chưa nhận dạng được giọng nói, lời thoại lấy theo phụ đề trên hình". Có thể đề nghị người dùng gửi kèm kịch bản.

Từ bản nhận dạng, tìm mốc `MM:SS` của các từ trong `word-blacklist-and-rewrites.md` (Zalo, số điện thoại, "ghé", tên miền, "100%", "tuyệt đối", "comment"...).

**Giới hạn của ASR tiếng Việt (bắt buộc ghi nhớ):**
- Model tiếng Việt hay nghe sai từ tiếng Anh: ví dụ "Skill" → "SEO", "Claude" → "Clot", "zip" → "dip". **Đừng kết luận giọng đọc phát âm sai chỉ dựa vào ASR**; ghi vào "Chưa kiểm chứng được" kèm mốc thời gian để người dùng tự nghe lại.
- Từ đồng âm do ASR (ví dụ "chọn" thay "trọn") không phải lỗi phụ đề nếu phụ đề trên hình viết đúng.
- ASR không cho biết có nhạc nền hay không và nhạc đó có bản quyền hay không. Mục Audio & Bản quyền chỉ kết luận được khi người dùng cho biết nguồn nhạc.

## Bước 6. Ghép kết quả

Mỗi lỗi trong báo cáo phải có: mốc `MM:SS` (từ số thứ tự khung hình hoặc mốc ASR) + lớp phát hiện (`ASR` / `OCR` / `Caption` / `Kỹ thuật`) + ký hiệu nguồn ✅/⚪ từ `platform-policy-matrix.md`. Cuối báo cáo luôn có mục **"Chưa kiểm chứng được"** liệt kê phần không tách hoặc không xác nhận được (nhạc nền, chất lượng giọng đọc, nhãn AI...).
