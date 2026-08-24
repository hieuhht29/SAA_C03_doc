**OutPosts**: Đưa hạ tầng và dịch vụ AWS (compute, storage) về **chạy ngay tại trung tâm dữ liệu on-premise** của bạn — như một "mảnh nhỏ của AWS" đặt trong nhà bạn.
**Dùng khi nào:**
- Cần **độ trễ cực thấp** (low latency) với hệ thống tại chỗ
- Có yêu cầu pháp lý bắt buộc dữ liệu phải nằm ở một địa điểm cụ thể (data residency)
- Muốn dùng chung API, tools, console như AWS cloud nhưng vận hành on-premise

**Snowball**: Thiết bị vật lý (như ổ cứng/server di động, chịu được va đập) dùng để **vận chuyển dữ liệu lớn** vào/ra AWS khi đường truyền internet quá chậm hoặc không khả thi.
**Dùng khi nào:**
- Migrate dữ liệu cỡ **terabytes đến petabytes**
- Ở nơi không có internet ổn định
- Có 2 loại chính: **Snowball Edge** (có thể xử lý/compute tại chỗ) và dùng cho **edge computing** ở vùng xa

**AWS Snowmobile:** Phiên bản **siêu to khổng lồ** của Snowball — một **container/xe tải kéo** chứa tới **100 PB** dữ liệu.
**Dùng khi nào:**
- Migrate dữ liệu cực lớn, cấp **exabyte** (nhiều Snowmobile cộng lại)
- Ví dụ: một công ty muốn chuyển toàn bộ data center lên AWS

**AWS Site-to-Site VPN**: Kết nối **mã hóa (encrypted)** giữa mạng on-premise của bạn và **VPC** trên AWS, đi qua **internet công cộng** (không phải đường riêng).
Có 2 đầu kết nối:
- **Customer Gateway (CGW):** đại diện cho thiết bị/router phía on-premise của bạn (bạn khai báo IP public của router)
- **Virtual Private Gateway (VGW)** hoặc **Transit Gateway:** đầu kết nối phía AWS, gắn vào VPC
Giữa 2 đầu này là **VPN tunnel** — thực chất gồm **2 tunnel** (để dự phòng, high availability) dùng giao thức **IPsec**.
Đặc điểm quan trọng
- **Đi qua internet công khai** → có mã hóa nhưng **KHÔNG đảm bảo bandwidth ổn định**, tốc độ phụ thuộc vào internet
- Thiết lập **nhanh** (vài phút đến vài giờ), **rẻ**
- Luôn có **2 tunnel** cho mỗi kết nối VPN để failover
- Có thể kết hợp nhiều Site-to-Site VPN từ nhiều site khác nhau vào 1 VGW/Transit Gateway
#### So sánh với Direct Connect (rất hay bị hỏi chung)

| Tiêu chí             | Site-to-Site VPN       | Direct Connect                                                          |
| -------------------- | ---------------------- | ----------------------------------------------------------------------- |
| Đường truyền         | Qua internet công cộng | Đường **riêng vật lý** (dedicated line)                                 |
| Tốc độ thiết lập     | Nhanh (phút/giờ)       | Chậm (**vài tuần đến vài tháng**)                                       |
| Chi phí              | Thấp                   | Cao hơn                                                                 |
| Độ ổn định bandwidth | Không đảm bảo          | Đảm bảo, ổn định, latency thấp                                          |
| Mã hóa               | Có sẵn (IPsec)         | **Không mặc định** — phải tự thêm VPN qua Direct Connect nếu cần mã hóa |

