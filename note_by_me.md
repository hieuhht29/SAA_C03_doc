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

## EC2 — Tổng kết ôn thi

### 1. Sự thật nền → suy ra

| Sự thật nền | Suy ra |
|---|---|
| **AZ** độc lập nguồn điện, làm mát, mạng. **Region** gồm nhiều AZ | HA = đặt ở ≥2 AZ. Placement group, Auto Scaling, RDS Multi-AZ đều dựa vào ý này |
| **AMI** = bản mẫu để launch instance, **gắn với 1 Region** | Sang Region khác thì **Copy AMI**. Bản copy có AMI ID riêng |
| **Instance store đi theo host. EBS đi theo AZ** (network drive) | Stop → host bị trả, instance store mất, EBS còn |
| Stop → Start thường lên host khác | Public IP đổi (private IP trong VPC giữ nguyên). Muốn IP cố định thì dùng **Elastic IP** |
| Chọn instance type theo tài nguyên workload cần nhất | C = CPU, R/X = RAM, I/D = disk local, P/G = GPU, T = burstable |
| Giá rẻ = cam kết thời gian **hoặc** chấp nhận rủi ro | On-Demand → RI / Savings Plans → Spot |
| Spread cách ly **từng instance**, Partition cách ly **từng nhóm** (theo rack) | Spread chứa ít, Partition chứa hàng trăm |

- **User Data**: script chạy **1 lần** ở lần start đầu, quyền root (slide file 04 p.3–4).
- **Instance Metadata**: `http://169.254.169.254/latest/meta-data/`, instance tự hỏi về mình. IMDSv2 = `PUT` lấy token, rồi `GET` kèm token (chống SSRF).
- **Hibernate**: RAM ghi xuống EBS root volume. Start lại thì app tiếp tục từ trạng thái cũ.

### 2. Bảng so sánh hay bị gài

**Hành động trên instance**

| | Root EBS | EBS phụ | Instance store | Public IP |
|---|---|---|---|---|
| Stop → Start | Còn | Còn | **Mất** | **Đổi** |
| Terminate | **Xóa** (mặc định) | **Giữ** (mặc định) | Mất | — |
| Hibernate → Start | Còn (chứa RAM dump) | Còn | Mất | Đổi |

Delete on Termination: root mặc định **bật**, volume phụ mặc định **tắt**. Hai mặc định này ngược nhau (file 06 p.5).

**Pricing**

| Mô hình | Đổi lấy giá rẻ bằng | Giảm giá | Lưu ý |
|---|---|---|---|
| On-Demand | Không gì | 0 | Linux/Windows tính theo giây, OS khác tính theo giờ (file 04 p.25) |
| Reserved Instance | Cam kết 1–3 năm cho 1 cấu hình | đến 72% | Hợp workload ổn định 24/7 |
| Convertible RI | Cam kết 1–3 năm, được đổi family/OS | đến 66% | |
| Savings Plans | Cam kết $/giờ | đến 72% | Slide chỉ có EC2 Savings Plan (khóa family + Region). Phần Lambda/Fargate là Compute Savings Plans, **ngoài slide** |
| Spot | Chấp nhận bị thu hồi | đến 90% | Báo trước 2 phút, chọn stop hoặc terminate |
| Dedicated Host | Trả giá cao nhất | — | Cả server vật lý, kiểm soát placement. Compliance, BYOL theo socket/core |
| Dedicated Instance | Trả thêm | — | Phần cứng dành riêng nhưng **không** kiểm soát placement |
| Capacity Reservation | Trả On-Demand dù có chạy hay không | **Không giảm giá** | Giữ chỗ trong **1 AZ**, không cần cam kết thời hạn |

**Placement Groups**

| | Cluster | Spread | Partition |
|---|---|---|---|
| Phạm vi AZ | **1 AZ** | **Nhiều AZ** | **Nhiều AZ** |
| Giới hạn | — | **7 instance / AZ / group** | **7 partition / AZ**, hàng trăm instance |
| Giải nỗi sợ | Độ trễ | Lỗi đồng loạt từng instance | Lỗi đồng loạt ở quy mô lớn |
| Rủi ro | AZ hỏng thì mất hết | Quy mô nhỏ | Một partition hỏng ảnh hưởng nhiều instance, nhưng không lan sang partition khác |
| Use case | HPC, big data cần xong nhanh | Critical app | HDFS, HBase, Cassandra, Kafka |

Spread và Partition **đều** qua được nhiều AZ. Chỉ Cluster bị khóa trong 1 AZ.

### 3. Từ khóa trong đề → đáp án

| Từ khóa | Đáp án |
|---|---|
| "can be restarted / checkpointed / fault-tolerant" + "MOST cost-effective" | **Spot** |
| "must NOT be interrupted", "database" | Loại Spot |
| "24/7, 1–3 years, steady-state" | **RI** hoặc **Savings Plans** |
| "$/hour commitment, flexible" | **Savings Plans** |
| "guarantee capacity in a specific AZ", "no long-term commitment" | **Capacity Reservation** |
| "per-socket / per-core license", "BYOL", "compliance" | **Dedicated Host** |
| "tightly coupled", "LOWEST latency", "HPC" | **Cluster** placement group |
| "maximize availability, small number of critical instances" | **Spread** |
| "Kafka / Cassandra / HDFS / HBase", hàng chục đến hàng trăm node | **Partition** |
| "large in-memory dataset" | Memory Optimized (R, X) |
| "compute-intensive, batch, transcoding" | Compute Optimized (C) |
| "data must persist after stop/start" | **EBS**, không dùng instance store |
| "buffer / cache / scratch, very high IOPS" | Instance store |
| "resume in-memory state without reloading" | **Hibernate** |
| "partner whitelist one fixed IPv4" | **Elastic IP** |
| "bootstrap at first launch" | **User Data** |
| "instance needs its own AZ / ID / IAM role info" | **Instance Metadata** (dùng IMDSv2) |

### 4. Những chỗ tôi đã trả lời sai và lý do

| Câu | Tôi chọn | Đúng | Lý do sai / cách tránh |
|---|---|---|---|
| Stop/Start: data và IP (câu dò) | "Không biết" | EBS còn, instance store mất, IP đổi | Chưa biết instance store gắn vào host, còn EBS gắn qua mạng |
| Predict: ổ gắn host vs ổ qua mạng | Cả hai đều còn | Chỉ ổ qua mạng (EBS) còn | Cùng lỗ hổng như trên |
| Predict: Stop/Start | Cả hai đều còn | EBS còn, instance store mất | Quên rằng Start thường lên **host khác** |
| AMI cùng lúc dùng ở Region khác | Dùng thẳng ở mọi Region | Copy AMI sang Region đích | AMI gắn với 1 Region |
| Kafka (câu dò) | Spread | Partition | Câu đề của tôi tự mâu thuẫn (3 broker mà đòi hơn 7 instance). Kiến thức đúng: Spread qua được nhiều AZ, giới hạn 7 instance/AZ, Partition dành cho hệ phân tán lớn |
| HPC 40 instance, MOST cost-effective | RI 3 năm + Partition | Spot + Cluster | Loại Spot vì "có thể bị thu hồi" mà bỏ qua vế "can be restarted". RI 3 năm không hợp job chạy vài giờ mỗi đêm. Partition không tối ưu độ trễ |
| Cassandra 30 node (đúng nhưng chọn theo từ khóa) | Partition | Partition | Phải đối chiếu thêm số liệu: 30 node > 7 của Spread, Cluster gom 1 rack |

**Quy tắc rút ra:** đọc **hết** đề. Ràng buộc ở vế sau (interrupted, restarted, persist, latency, số lượng node) đổi đáp án. Mỗi đáp án chỉ cần sai ở một trục là loại.

### 5. Nguồn

Có trong slide: user data, purchasing options, instance family, EBS, instance store, placement groups.
**Không** có trong slide, lấy từ cheatsheet và kiến thức AWS, chưa đối chiếu: GPU, burstable T/CPU credits, AMI, IMDSv2, Elastic IP, Hibernate, Compute Savings Plans.
Spot Block có trong slide (p.34) nhưng AWS đã ngừng, không cần học.
