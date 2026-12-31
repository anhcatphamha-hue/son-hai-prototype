# Bộ Hồ Sơ Đăng CH Play (Google Play) — Ứng Dụng FIRE

> **Phiên bản đóng gói:** `3.6.0` (`versionCode: 1`)
> **Package ID:** `io.github.anhcatphamha.fire`
> **Target SDK:** Android 16 (API 36) • **Min SDK:** Android 7.0 (API 24)
> **Tính chất:** 100% offline, không quyền mạng, không quảng cáo, không thu thập dữ liệu cá nhân.

---

## 1. Tài sản đã chuẩn bị sẵn

| Hạng mục | Đường dẫn / URL | Thông số |
| :--- | :--- | :--- |
| **Tên ứng dụng** | `FIRE` | 4 ký tự (giới hạn CH Play ≤ 30 ký tự) |
| **Biểu tượng (App Icon)** | `store-assets/fire_icon_512x512.png` | `512×512` PNG, không bo góc, biểu tượng ngọn lửa + mũi tên + núi (Sơn) + sóng (Hải) |
| **Ảnh bìa (Feature Graphic)** | `store-assets/fire_feature_graphic_1024x500.png` | `1024×500` PNG, chuẩn CH Play |
| **Chính sách quyền riêng tư** | `https://anhcatphamha-hue.github.io/son-hai-prototype/privacy.html` | Đã deploy HTTPS công khai |
| **File test điện thoại (APK)** | `fire-android/app/build/outputs/apk/debug/app-debug.apk` | Cài trực tiếp lên máy Android để test |
| **File tải lên CH Play (AAB)** | `fire-android/app/build/outputs/bundle/release/app-release.aab` | Cần ký bằng **Upload Keystore riêng** của anh trước khi upload |

> **Cần bổ sung trước khi bấm gửi duyệt:** Chụp **2–6 ảnh màn hình điện thoại** (tỷ lệ 9:16 hoặc 9:20, tối thiểu cạnh ngắn 320px, khuyến nghị `1080×2400`) trực tiếp khi chơi thử `FIRE` (Màn nhập môn kể chuyện, Màn setup 18+ lá số, Sổ ngân sách, Đầu tư, Chọn tình huống, Chứng nhận tổng kết 72 tháng).

---

## 2. Nội dung trang cửa hàng (Copy-Paste vào Play Console)

### Tên ứng dụng (App name)
`FIRE`

### Mô tả ngắn (Short description — 73/80 ký tự)
`Game mô phỏng quản lý tiền cá nhân 72 tháng dành cho người 18+ (miễn phí).`

### Mô tả đầy đủ (Full description)
```text
🔥 FIRE — Học quản lý tài chính cá nhân qua câu chuyện sống động trong 72 tháng!

Bạn mới đi làm, nhận lương đầu tháng là hết tiền, nghe đến quỹ dự phòng, lạm phát hay lãi kép là thấy nhức đầu?
FIRE được thiết kế riêng cho người bắt đầu từ con số 0 (18+): không lý thuyết khô khan, không rủi ro tiền thật — chỉ có một "buồng lái tập bay" 6 năm để bạn tự thử, tự sai và tự hiểu quy luật tiền bạc.

✨ ĐIỂM NỔI BẬT
• Màn nhập môn kể chuyện (8 cảnh tương tác): Trò chuyện cùng Minh Khuê & Bác sĩ Thiên Ân. Game luôn hỏi thói quen của bạn trước, rồi mới dẫn dắt đến bài học thực tế.
• Hành trình 72 tháng qua 5 chu kỳ kinh tế: Từ khởi đầu chật vật, bùng nổ hưng phấn, lạm phát, đóng băng tín dụng cho đến con đường Tự do tài chính (FIRE).
• Học thuật ngữ qua bài tập nhanh 15 giây: Mọi khái niệm khó (quỹ dự phòng, lạm phát, đòn bẩy, lãi kép, điểm tín dụng...) đều được giải thích đời thường kèm ví dụ VND dễ nhớ.
• Mọi lựa chọn đều để lại hậu quả thực: Quản lý dòng tiền, lối sống, đầu tư an toàn/rủi ro, giữ chữ Tín và mối quan hệ giữa hai thế lực hư cấu Sơn Cư & Hải Triều.
• Lá số vui theo Âm lịch Việt Nam: Xác minh 18+, tính đúng Can Chi, Ngũ Hành Nạp Âm, cung hoàng đạo và sao chiếu mệnh tạo nét riêng cho từng ván chơi.
• Hoạt động 100% ngoại tuyến (Offline): Không cần tạo tài khoản, không quảng cáo, không theo dõi và không lưu ngày sinh gốc.

⚠️ LƯU Ý QUAN TRỌNG
• FIRE là trò chơi mô phỏng giáo dục tài chính hư cấu dành cho người trưởng thành từ 18 tuổi trở lên.
• Ứng dụng KHÔNG cung cấp dịch vụ tài chính thật, KHÔNG tư vấn đầu tư, KHÔNG có giao dịch tiền thật và KHÔNG có yếu tố cờ bạc đổi thưởng.
```

---

## 3. Đáp án khai báo bắt buộc trên Google Play Console

| Mục khai báo | Lựa chọn đúng | Lý do |
| :--- | :--- | :--- |
| **App or game** | Cân nhắc **App → Education** (Giáo dục) hoặc **Game → Simulation** | Lưu ý tại Việt Nam: nếu chọn mục `Game` để phát hành thương mại cần lưu ý quy định thông báo game G4; mục `Education` phù hợp nếu định vị là ứng dụng học tài chính mô phỏng |
| **Free or paid** | **Free** (Miễn phí) | Không thu phí tải |
| **Ads** | **No, my app does not contain ads** | Không chứa SDK quảng cáo |
| **Privacy Policy** | `https://anhcatphamha-hue.github.io/son-hai-prototype/privacy.html` | Đã có link HTTPS công khai |
| **App access** | **All functionality is available without special access** | Không cần đăng nhập |
| **Target audience** | **18 and over** | Đã có màn xác nhận tuổi 18+ |
| **Financial features** | **My app doesn't provide any financial features** | Chỉ mô phỏng giáo dục hư cấu, không giao dịch/vay/đầu tư thật |
| **Data Safety** | **Does your app collect or share any user data types? → No** | Ứng dụng không có quyền INTERNET, không gửi dữ liệu ra ngoài |
| **Content rating (IARC)** | Educational / Simulation • Không bạo lực • Không cờ bạc tiền thật • Không mua hàng trong app | Nhận nhãn phù hợp người lớn/học tập |
| **News / Health / Government** | Chọn **No** cho tất cả | Không thuộc các nhóm trên |

---

## 4. Tạo chữ ký (Upload Keystore) & Ký file `.aab`

> **BẢO MẬT:** Tuyệt đối **KHÔNG** gửi hoặc đẩy file `.jks` và `keystore.properties` lên GitHub. Hãy sao lưu file `.jks` + mật khẩu ở nơi an toàn (USB / trình quản lý mật khẩu), vì mất key sẽ không thể cập nhật app về sau (trừ khi gửi yêu cầu reset Upload Key với Google).

Chạy lệnh sau trên máy cá nhân (đã cài JDK) tại thư mục `fire-android/`:

```bash
# 1. Tạo Upload Keystore riêng (chỉ làm 1 lần duy nhất)
keytool -genkeypair -v -storetype PKCS12 \
  -keystore fire-upload.jks \
  -alias fire_upload \
  -keyalg RSA -keysize 2048 -validity 10000

# 2. Tạo file keystore.properties (đã có sẵn trong .gitignore)
cat <<'EOF' > keystore.properties
storeFile=fire-upload.jks
storePassword=MAT_KHAU_CUA_ANH
keyAlias=fire_upload
keyPassword=MAT_KHAU_CUA_ANH
EOF

# 3. Build file AAB đã ký sẵn để upload lên Play Console
gradle bundleRelease --no-daemon
```

File thành phẩm để upload lên Google Play Console:
`fire-android/app/build/outputs/bundle/release/app-release.aab`

*(Nếu sau này anh muốn đổi Package ID `io.github.anhcatphamha.fire` sang tên miền riêng, hãy đổi trong `app/build.gradle` và `MainActivity.java` **trước** lần upload đầu tiên — vì sau khi tạo app trên CH Play sẽ không đổi Package ID được nữa).*

---

## 5. Lộ trình từng bước mở tài khoản & đưa FIRE lên CH Play

1. **Đăng ký Google Play Developer Account (tài khoản cá nhân):**
   - Truy cập `https://play.google.com/console/signup`
   - Thanh toán phí **\$25** một lần duy nhất (thẻ Visa/Mastercard thanh toán quốc tế).
   - Xác minh danh tính bằng CCCD/Hộ chiếu + số điện thoại.
2. **Tạo ứng dụng mới (`Create app`):**
   - Nhập tên **`FIRE`**, ngôn ngữ mặc định **Vietnamese (vi-VN)**, chọn **Free**.
3. **Điền đủ 100% mục App Content & Store Listing:**
   - Upload icon `512×512`, ảnh bìa `1024×500`, 2–6 ảnh chụp màn hình điện thoại.
   - Dán mô tả ngắn, mô tả đầy đủ, link Privacy Policy và đáp án mục 3.
4. **Quy định bắt buộc với tài khoản cá nhân mới (12 tester × 14 ngày):**
   - Tạo bản phát hành ở mục **Testing → Closed testing** (không phải Internal testing — Internal testing không được tính ngày!).
   - Upload file `app-release.aab` đã ký.
   - Mời tối thiểu **12 tester** bấm link tham gia thử nghiệm và **giữ họ tham gia liên tục đủ 14 ngày**.
5. **Xin quyền phát hành chính thức (`Apply for Production`):**
   - Sau đủ 14 ngày, trả lời form ngắn của Google về cách anh thu thập góp ý và sửa lỗi từ 12 tester.
   - Khi được duyệt, tạo release ở **Production** → Google xét duyệt và xuất hiện trên CH Play!
