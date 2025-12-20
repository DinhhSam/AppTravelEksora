# App Travel Eksora (EKSORA) 🌍📱

Dự án tốt nghiệp – Ứng dụng du lịch giúp người dùng khám phá tour/địa điểm, đặt tour nhanh, quản lý booking và lịch trình.  
Dự án được xây dựng bằng **Expo React Native** và **expo-router** (file-based routing).


## ✨ Tính năng chính

- **Onboarding**
- **Auth**: đăng nhập/đăng ký (email)
- **Khám phá tour/địa điểm**: danh sách, tìm kiếm, xem chi tiết
- **Trip Detail**: thông tin tour, hình ảnh, review
- **Booking flow**: tạo booking, giỏ hàng, hoàn tất booking, xem chi tiết booking
- **Thanh toán**: chọn phương thức, trang thanh toán + **QR (ZaloPay)**
- **My Bookings**: quản lý các booking, form thông tin người dùng
- **Schedule/Itinerary**: lịch trình (Schedule, Schedule Detail, Schedule Trip)
- **Favorites**: lưu tour yêu thích (lưu local)
- **Map & Location**: bản đồ, vị trí hiện tại, gợi ý địa điểm gần bạn
- **Voucher / Offers**
- **Notifications**
- **Chat AI**



## 🧰 Công nghệ sử dụng

- **Expo** + **React Native**
- **TypeScript**
- **expo-router** (Tabs + Stack)
- **Redux Toolkit** (state management)
- **Axios** (API)
- **AsyncStorage** (lưu local/cache)
- **Maps/Location**: `react-native-maps`, `expo-location`
- **UI/UX**: Modal, Toast, DateTime Picker, Image Picker, WebView, Render HTML
- **EAS Build**: cấu hình trong `eas.json`

---

## 🗺️ Điều hướng (expo-router)

- **Tabs**: `home`, `trips`, `offers`, `favorites`, `account`
- **Stack** : onboarding, login/signup, search, trip-detail, booking/payment, schedule, voucher, review, notification, chat-ai...

---

## ✅ Yêu cầu môi trường

- Node.js 
- npm / yarn / pnpm (tuỳ bạn)
- Expo CLI (chạy bằng `npx expo ...`)
- Android Studio (Android) / Xcode (iOS)

---

## 🚀 Cài đặt & chạy dự án

> Nếu repo của bạn có thư mục `EKSORA/` chứa app thì chạy trong thư mục đó. Nếu không, chạy ở root dự án.

### 1) Cài dependencies

```bash
npm install
```

### 2) Chạy development

```bash
npx expo start
```

### 3) Chạy trên thiết bị

```bash
npm run android
npm run ios
npm run web
```

### 4) Fix lỗi cache (nếu gặp lỗi lạ)

```bash
npx expo start -c
```

---

## 📦 Build với EAS (tuỳ chọn)

Repo có `eas.json` với các profile (development/preview/production).  
Ví dụ build Android preview:

```bash
eas build --profile preview --platform android
```

---

## 🔗 Deep Linking

- **Scheme**: `eksora://`
- **Universal/App Links**: `https://eksora.com/dl/...`

---

## 📁 Cấu trúc thư mục (tóm tắt)

```bash
.
├─ app/                
├─ components/        
├─ API/               
├─ store/               
├─ android/           
├─ app.json            
├─ eas.json            
└─ README.md
```

## 👥 Contributors

Xem danh sách contributors trực tiếp trên GitHub repo.
---

## 📫 Liên hệ

- GitHub: https://github.com/dinhhsam
- Email: dinhhsam@gmail.com
