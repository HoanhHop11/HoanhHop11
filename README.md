![HoanhHop11 — Real-time communication and web systems. Two browser peers send and echo a message.](./assets/field-notes.png)

**Mình thích lần theo hành trình của một tín hiệu.** Ở JB Calling, đó là tiếng nói đi từ micro của một người sang tai của người khác. Ở lab dưới đây, mình thu nhỏ đường đi ấy còn hai đầu kết nối WebRTC trong cùng một tab để đo từng lượt gửi và nhận.

**[Chạy Loopback Lab ↗](https://hoanhhop11.github.io/webrtc-loopback-lab/)** · [Xem cách đo](https://github.com/HoanhHop11/webrtc-loopback-lab/blob/main/rtc.mjs) · [Kiến trúc JB Calling](https://github.com/HoanhHop11/JB_Calling_translation_system/blob/main/docs/01-ARCHITECTURE.md)

### Đọc cùng mình

| Dự án | Một câu hỏi để bắt đầu | Đi thẳng tới |
| --- | --- | --- |
| **JB Calling** | Khi người thứ ba vào phòng gọi, trình duyệt nhận các luồng âm thanh và video như thế nào? | [Phía trình duyệt](https://github.com/HoanhHop11/JB_Calling_translation_system/blob/main/services/frontend/src/hooks/useMediasoup.js) · [Phía máy chủ](https://github.com/HoanhHop11/JB_Calling_translation_system/blob/main/services/gateway/src/mediasoup/RoomManager.ts) |
| **Loopback Lab** | Tăng gói tin từ 64 byte lên 16 KiB thì mốc độ trễ p95 thay đổi ra sao? | [Thử trên máy bạn](https://hoanhhop11.github.io/webrtc-loopback-lab/) · [Cách tính p95](https://github.com/HoanhHop11/webrtc-loopback-lab/blob/main/stats.mjs) |
| **Hommy** | Khi người thuê bấm “Hẹn xem phòng”, ai xử lý bước tiếp theo? | [Luồng nghiệp vụ](https://github.com/HoanhHop11/Hommy-Website/blob/main/docs/use-cases-v1.2.md) · [Mã xử lý cuộc hẹn](https://github.com/HoanhHop11/Hommy-Website/blob/main/server/controllers/cuocHenController.js) |
