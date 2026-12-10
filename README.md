![HoanhHop11 · Real-time systems and product engineering. Two waveforms trace the turns of a conversation.](./assets/conversation.png)

## Chào bạn, mình là HoanhHop11.

Hai người nói khác ngôn ngữ đang gọi video. Một người vừa dứt câu, người kia vẫn chờ bản dịch. **Làm sao để cuộc trò chuyện giữ được nhịp?** Đó là câu hỏi mình theo đuổi với JB Calling.

### JB Calling · Bên trong một cuộc gọi

WebRTC và mediasoup lo phần truyền âm thanh, hình ảnh giữa những người trong phòng. Phần mình thích nhất nằm ở chỗ âm thanh rẽ sang một luồng xử lý khác, từ nhận dạng giọng nói qua dịch văn bản đến tổng hợp giọng đọc. Trong repo, bạn có thể lần theo từng bước ở các service riêng.

[Mã nguồn JB Calling](https://github.com/HoanhHop11/JB_Calling_translation_system) · [Sơ đồ kiến trúc](https://github.com/HoanhHop11/JB_Calling_translation_system/blob/main/docs/01-ARCHITECTURE.md) · [Các service xử lý](https://github.com/HoanhHop11/JB_Calling_translation_system/tree/main/services)

### Hai góc khác trong công việc của mình

**Hommy** — Nút “Hẹn xem phòng” trông đơn giản. Phía sau nó, người thuê chọn giờ, nhân viên xác nhận lịch và đội vận hành theo dõi kết quả. Đây là dự án nhóm mà mình muốn giới thiệu với những ai thích nhìn một tính năng từ cả phía người dùng lẫn phía vận hành. [Khám phá Hommy](https://github.com/HoanhHop11/Hommy-Website) · [Đọc luồng nghiệp vụ](https://github.com/HoanhHop11/Hommy-Website/blob/main/docs/use-cases-v1.2.md)

**Goodreads Crawling** — Một lát cắt về dữ liệu sách. Bạn có thể mở spider viết bằng Scrapy để xem cách thu thập dữ liệu, rồi khám phá kết quả qua dashboard Power BI. [Xem dự án Goodreads](https://github.com/HoanhHop11/Goodreads_Crawling)
