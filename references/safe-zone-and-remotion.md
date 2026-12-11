# Universal Safe Zone (1080×1920), Checklist Cho Editor & Tùy Chọn Remotion

> **Nguyên tắc:** Tài liệu này chỉ quy định **giới hạn kỹ thuật để không bị che UI hoặc bị nền tảng quét lỗi** — hoàn toàn không can thiệp vào phong cách dựng, màu sắc hay sáng tạo hình ảnh của Editor.

## 1. Thông số Safe Zone cho 3 nền tảng (Canvas 1080 × 1920 — 9:16)

> **Độ tin cậy (đối chiếu 11/12/2026):** Các con số dưới đây là **số tham khảo thực tế** (⚪), không có trang chính sách chung nào của 3 nền tảng công bố đúng các số này, và giao diện app thay đổi theo thiết bị/phiên bản. Khi báo lỗi Safe Zone, xếp mức 🟢 kỹ thuật (bị che chữ), không gọi là vi phạm chính sách.
>
> **Video không phải 1080×1920:** quy đổi theo tỉ lệ. Ví dụ file 1440×2560 thì nhân mọi số với `1440/1080 = 1,333` (top 384 px, bottom 896 px, left 160 px, right 256 px / 400 px ở nửa dưới).

| Cạnh bị UI che | TikTok | YouTube Shorts | Facebook Reels | **Universal Safe Zone (Lấy mức gắt nhất)** | Tỷ lệ `%` cho Editor (CapCut / Premiere / DaVinci) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Trên (Top)** | 240 px | **288 px** | 269 px | **Chừa trống ≥ 288 px** | **~15% mép trên** |
| **Dưới (Bottom)** | 660 px | **672 px** | **672 px** | **Chừa trống ≥ 672 px** | **~35% mép dưới** |
| **Trái (Left)** | **120 px** | 48 px | 65 px | **Chừa trống ≥ 120 px** | **~11% mép trái** |
| **Phải (Right)** | **192 px** *(300 px ở nửa dưới chỗ nút Like/Cmt)* | 192 px | 65 px | **Chừa trống ≥ 192 px** *(≥ 300 px ở nửa dưới)* | **~18% mép phải** *(~28% ở góc dưới phải)* |

### Hộp an toàn tuyệt đối (Universal Content Box)
Mọi **tiêu đề, phụ đề (captions), badge quan trọng, chữ minh họa** nên nằm gọn trong vùng:
- `Y` (từ trên xuống): **`288 px` → `1248 px`** (chiều cao khả dụng: `960 px`, tức nằm trong khoảng **15% → 65%** chiều cao khung hình)
- `X` (từ trái sang phải): **`120 px` → `780 px`** (tránh góc dưới bên phải nơi có cụm nút tương tác)

> **Lỗi phổ biến nhất cần tránh:** Đặt phụ đề ở sát đáy màn hình (`bottom: 40–180px`). Trên TikTok, Reels và Shorts, vùng 35% dưới cùng bị đè bởi tên kênh, caption và thanh nhạc.

---

## 2. Checklist Kỹ Thuật Gửi Editor (CapCut / Premiere / DaVinci / Quay dựng thật)

Dùng để đính kèm cuối kịch bản khi giao người dựng (chỉ nêu ràng buộc chống bóp reach, để Editor tự do sáng tạo cách dựng):

1. **Khung hình & Safe Zone:** Xuất `1080×1920` (9:16). Đặt toàn bộ chữ và phụ đề nằm trong vùng an toàn (**chừa 15% trên, 35% dưới, tránh góc dưới bên phải**).
2. **File Master sạch 100%:** Không dính watermark CapCut/TikTok/nền tảng khác; không chèn số điện thoại, Zalo, URL/domain hay mã QR vào video.
3. **Nhạc nền sạch bản quyền:** Dùng nhạc Royalty-Free có quyền thương mại hoặc tách nhạc nền để gắn trực tiếp trên từng app. Nếu có ghép nhạc ngoài và video dài **> 60 giây**, bắt buộc kiểm tra sạch bản quyền để tránh bị YouTube Shorts chặn toàn cầu.
4. **Tránh cảnh tĩnh kéo dài:** Không để màn hình đứng yên hoàn toàn quá lâu (dễ bị TikTok/Meta quét *Static Video* / *Low-quality*).
5. **Outro ngắn gọn:** Phần màn hình kết/CTA chỉ kéo dài khoảng **3–4 giây** cuối.

---

## 3. Tùy chọn: Hằng số chuẩn cho dự án dựng bằng Remotion (TypeScript)

Chỉ sử dụng khi dự án được dựng bằng Remotion (`1080x1920`, `30fps` hoặc `60fps`):

```ts
export const VIDEO_SPEC = {
  width: 1080,
  height: 1920,
  fps: 30,
  maxRecommendedShortsWithExternalAudioSec: 59, // Tránh bẫy Content ID chặn toàn cầu >60s trên YT Shorts
} as const;

export const UNIVERSAL_SAFE_ZONE = {
  top: 288,
  bottom: 672,
  left: 120,
  rightUpper: 192,
  rightLower: 300, // Vùng nút tương tác TikTok từ Y >= 840px
  contentTop: 288,
  contentBottom: 1248,
  contentHeight: 960,
  contentLeft: 120,
  contentRightSafe: 780,
  subtitleY: 1120, // Vị trí an toàn cao hơn vùng UI đáy của cả 3 app
} as const;

export const READABILITY_RULES = {
  minHeadlineFontSizePx: 54,
  minBodyFontSizePx: 36,
  minSubtitleFontSizePx: 42,
  minCodeFontSizePx: 28,
  maxStaticSceneSec: 3,
  maxOutroSec: 4,
} as const;
```

---

## 4. Gợi ý mẫu CTA sạch 3–4 giây (Tham khảo khi CTA gốc dính lỗi Off-platform / Engagement Bait)

Chỉ dùng để gợi ý thay thế tối thiểu khi CTA gốc chứa SĐT/Zalo/URL hoặc câu ép tương tác:

1. **CTA Thảo luận mở (An toàn nhất cho cả Facebook Reels):**
   > *"Bạn đã từng gặp trường hợp này chưa? Chia sẻ góc nhìn bên dưới nhé."*
2. **CTA Lưu lại (Tín hiệu tốt trên TikTok & Reels):**
   > *"Lưu lại để dùng khi cần nhé."*
3. **CTA Dẫn về thông tin kênh (Không nhắc Zalo/SĐT/URL):**
   > *"Xem thêm hướng dẫn chi tiết trong phần thông tin kênh nhé."*
4. **CTA Theo dõi tự nhiên (Không hứa tặng quà/ép tương tác):**
   > *"Theo dõi kênh để xem thêm các chia sẻ thực tế tiếp theo nhé."*
