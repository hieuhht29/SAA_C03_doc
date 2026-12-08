# AWS SAA-C03 Cheatsheet Chi Tiết (Có Chú Thích)

> **Cách dùng:** Đọc kỹ phần chú thích (💡) — đây là chỗ hay ra đề thi vì test khả năng phân biệt các service tương tự nhau.

---

## 1. COMPUTE SERVICES

### EC2 (Elastic Compute Cloud)

**Instance Types:**
| Loại | Ký hiệu | Dùng cho |
|---|---|---|
| General Purpose | T3, M6i | Web server, cân bằng CPU/RAM |
| Compute Optimized | C6i | Batch processing, gaming, HPC |
| Memory Optimized | R6i, X2 | Database, cache lớn |
| Storage Optimized | I3, D3 | Data warehouse, IOPS cao |
| GPU | P4, G5 | Machine Learning, render |

💡 *Mẹo nhớ: T = Turbo/burstable (rẻ, dùng chung CPU credit), C = Compute, R = RAM, I = IOPS.*

**Pricing Models:**
- **On-Demand:** trả theo giờ/giây, không cam kết → dùng cho workload ngắn hạn, test.
- **Reserved Instance (1-3 năm):** giảm đến 72% → workload **ổn định, dự đoán được** (VD: DB chạy 24/7).
- **Savings Plans:** cam kết theo **$/giờ** thay vì instance cụ thể → linh hoạt hơn RI, áp dụng cho cả EC2/Lambda/Fargate.
- **Spot Instance:** giảm đến 90%, **có thể bị AWS thu hồi (terminate) bất kỳ lúc nào** khi cần capacity → chỉ dùng cho **fault-tolerant, stateless** (batch job, CI/CD, big data).
- **Dedicated Hosts:** server vật lý riêng biệt → dùng khi cần **compliance** hoặc **BYOL** (Bring Your Own License) theo socket/core.

💡 *Câu hỏi "cost-effective cho batch job có thể gián đoạn" → luôn là Spot.*
💡 *Câu hỏi liên quan license theo physical core/socket → Dedicated Host, không phải Dedicated Instance.*

**Placement Groups:**
- **Cluster:** các instance đặt gần nhau (cùng rack) → **low latency, high throughput** (HPC). Rủi ro: cả rack fail thì mất hết.
- **Spread:** mỗi instance 1 hardware riêng (tối đa 7 instance/AZ) → **giảm rủi ro fail đồng loạt**, dùng cho ứng dụng critical.
- **Partition:** chia nhóm theo partition, mỗi partition khác rack → dùng cho **HDFS, Kafka, Cassandra** (hệ thống phân tán tự replicate).

**Key Points:**
- **User Data:** script chạy **1 lần lúc khởi động instance** (cài đặt phần mềm ban đầu).
- **Instance Metadata:** `http://169.254.169.254/latest/meta-data/` — lấy thông tin instance (region, IAM role...) mà **không cần** authentication (nên dùng IMDSv2 để bảo mật hơn).
- **Hibernate:** lưu RAM xuống EBS root volume → khi bật lại **boot nhanh hơn**, giữ nguyên trạng thái ứng dụng.

---

### Auto Scaling

**Scaling Policies:**
- **Target Tracking:** đơn giản nhất — chỉ cần đặt target (VD: CPU 50%), AWS tự tính toán. → **Được khuyên dùng đầu tiên trong đề thi** khi không có yêu cầu đặc biệt.
- **Step Scaling:** scale theo từng bước dựa trên mức độ vượt ngưỡng alarm → dùng khi cần **phản ứng theo cường độ** (VD: CPU 70% add 1, CPU 90% add 3).
- **Scheduled:** biết trước traffic pattern (VD: 9AM traffic tăng) → scale theo lịch.
- **Predictive Scaling:** dùng ML để dự đoán traffic và **scale trước khi traffic đến** → tốt cho traffic có tính chu kỳ rõ ràng.

**Key Concepts:**
- **Launch Template** (mới) > **Launch Configuration** (cũ, không update được, AWS khuyên dùng Template).
- **Cooldown period:** thời gian chờ sau 1 scaling activity trước khi thực hiện cái tiếp theo → tránh scale liên tục do metric dao động.
- **Lifecycle hooks:** cho phép chạy custom action (VD: cài đặt thêm) **trước khi** instance vào trạng thái InService hoặc Terminated.

---

### Lambda

**Limits (hay ra đề thi số liệu):**
- Memory: 128MB - 10GB
- Timeout: **tối đa 15 phút** → nếu task lâu hơn, phải dùng **Step Functions** hoặc **ECS/Fargate**.
- Deployment package: 50MB (zip qua console/API), 250MB (unzipped, dùng S3 upload cho package lớn).
- /tmp storage: 512MB - 10GB
- Concurrent executions: mặc định 1000 (soft limit, tăng được).

**Triggers:** S3, DynamoDB Streams, Kinesis, SNS, SQS, API Gateway, EventBridge, ALB

**Key Points:**
- **Provisioned Concurrency:** giữ sẵn môi trường execution → giải quyết vấn đề **cold start**, dùng khi cần latency thấp ổn định.
- **Lambda@Edge:** chạy Lambda gần user tại CloudFront edge location → tùy biến content real-time (VD: A/B testing, redirect).
- **Lambda trong VPC:** cần tạo ENI (Elastic Network Interface) → **tăng cold start time**, chỉ nên dùng khi Lambda cần truy cập resource private (VD: RDS trong VPC).
- Pricing = **số request** + **thời gian chạy × memory** (GB-seconds).

💡 *"Lambda cần truy cập RDS private + cần response nhanh" → cân nhắc dùng RDS Proxy để tránh connection storm.*

---

### Elastic Beanstalk
- **PaaS** — bạn chỉ upload code, AWS tự lo provisioning EC2, LB, Auto Scaling, monitoring.
- **Deployment modes** (từ rủi ro thấp → cao, downtime ít → nhiều):
  - **All at once:** nhanh nhất nhưng có downtime.
  - **Rolling:** update từng batch, **giảm capacity** trong lúc update.
  - **Rolling with additional batch:** thêm batch mới trước khi update → **không giảm capacity** nhưng tốn thêm chi phí tạm thời.
  - **Immutable:** tạo toàn bộ environment mới song song rồi swap → **an toàn nhất**, rollback dễ, tốn chi phí gấp đôi tạm thời.
  - **Blue/Green:** tạo environment mới hoàn toàn, test xong swap URL (dùng Route 53) → **zero downtime**, cần làm thủ công (không phải mode built-in tự động).
- **Worker tier:** background job xử lý message từ SQS, tách biệt với web tier.

---

### ECS/EKS

**ECS:**
- **EC2 Launch Type:** bạn tự quản lý/patch EC2 instances chạy container → kiểm soát nhiều hơn, rẻ hơn nếu tối ưu tốt.
- **Fargate Launch Type:** **serverless**, AWS lo hạ tầng → **ít operational overhead nhất**, trả tiền theo task.

💡 *"Least operational overhead" + container → luôn chọn Fargate.*

**EKS:** Managed Kubernetes — chỉ nên chọn khi đề bài **nói rõ** đã dùng Kubernetes/K8s expertise sẵn có; nếu không có yếu tố K8s, ECS đơn giản hơn.

---

## 2. STORAGE SERVICES

### S3 (Simple Storage Service)

**Storage Classes (sắp xếp theo chi phí giảm dần, retrieval time tăng dần):**
| Class | Availability | Retrieval | Use case |
|---|---|---|---|
| S3 Standard | 99.99% | ms | Truy cập thường xuyên |
| Intelligent-Tiering | 99.9% | ms | **Không biết pattern truy cập** — AWS tự chuyển tier, có phí monitoring nhỏ |
| Standard-IA | 99.9% | ms | Truy cập ít nhưng cần nhanh khi cần, có phí retrieval |
| One Zone-IA | 99.5% | ms | Như IA nhưng chỉ 1 AZ, rẻ hơn ~20% — chấp nhận mất nếu AZ down |
| Glacier Instant Retrieval | 99.9% | ms | Archive nhưng **cần truy cập tức thì** (1 lần/quý) |
| Glacier Flexible Retrieval | 99.99% | phút-giờ | Archive, retrieval free tier 1 lần/năm |
| Glacier Deep Archive | 99.99% | **12 giờ** | Rẻ nhất, lưu trữ dài hạn (compliance 7-10 năm) |

💡 *Câu hỏi hay: "dữ liệu truy cập không đoán trước được, muốn tối ưu chi phí tự động" → Intelligent-Tiering.*

**Key Features:**
- **Versioning:** giữ nhiều phiên bản của object → bảo vệ khỏi xóa/ghi đè nhầm. **Bắt buộc phải bật để dùng Replication.**
- **Replication (CRR/SRR):** CRR = cross-region (compliance, latency giảm cho user xa), SRR = same-region (log aggregation, compliance trong cùng region). Chỉ replicate object **mới** sau khi bật (không tự động replicate object cũ trừ khi dùng Batch Replication).
- **Lifecycle Policies:** tự động chuyển tier hoặc xóa object theo thời gian → tiết kiệm chi phí tự động.
- **Multipart Upload:** khuyến nghị dùng khi file **>100MB**, **bắt buộc** khi **>5GB**.
- **Transfer Acceleration:** dùng CloudFront edge network để tăng tốc upload từ xa về S3.
- **Static Website Hosting:** serve HTML/CSS/JS trực tiếp từ bucket qua HTTP endpoint riêng (không phải REST endpoint) → không hỗ trợ HTTPS trực tiếp, muốn HTTPS + cache phải đặt **CloudFront** phía trước.

**Security:**
- **Bucket Policy** (resource-based, áp dụng cho cả bucket) vs **IAM Policy** (identity-based, áp dụng cho user/role) — 2 cái này **kết hợp** để quyết định quyền truy cập.
- **Encryption:**
  - **SSE-S3:** AWS tự quản lý toàn bộ key.
  - **SSE-KMS:** dùng KMS key → có **audit trail (CloudTrail)** và kiểm soát quyền qua key policy → dùng khi cần **compliance/audit**.
  - **SSE-C:** khách hàng tự cung cấp key, AWS không lưu key → khách tự chịu trách nhiệm quản lý key.
- **Pre-signed URL:** cấp quyền truy cập **tạm thời** cho object private mà không cần thay đổi permission của bucket.

**Tính năng nâng cao hay ra đề:**
- **S3 Object Lock:** WORM (Write Once Read Many) — chặn xóa/ghi đè object trong khoảng thời gian quy định. **Compliance mode** (kể cả root cũng không xóa/sửa được) vs **Governance mode** (user có quyền đặc biệt vẫn bypass được) → dùng cho **compliance retention** (VD: dữ liệu tài chính, luật yêu cầu không được sửa).
- **S3 Access Points:** tạo nhiều "cửa vào" (endpoint) riêng cho từng ứng dụng/team với policy riêng, thay vì quản lý 1 bucket policy phức tạp cho hàng trăm app → đơn giản hóa quản lý quyền khi **nhiều team share chung 1 bucket lớn**.
- **Event Notifications:** trigger Lambda/SQS/SNS khi có event (PutObject, DeleteObject...) → dùng để xử lý ảnh/video ngay khi upload.
- **S3 Select / Glacier Select:** query trực tiếp 1 phần data trong object (CSV/JSON) bằng SQL đơn giản → giảm data transfer khi chỉ cần vài cột/dòng.
- **MFA Delete:** yêu cầu MFA để xóa vĩnh viễn object hoặc tắt versioning → bảo vệ khỏi xóa nhầm/ác ý.

💡 *"Không ai được xóa file kể cả admin, theo luật compliance" → Object Lock Compliance mode.*
💡 *"Nhiều team, mỗi team cần quyền khác nhau trên cùng 1 bucket lớn" → S3 Access Points, không phải tạo nhiều bucket policy phức tạp.*

---

### EBS (Elastic Block Store)

| Loại | Type | Đặc điểm | Use case |
|---|---|---|---|
| gp3/gp2 | SSD | General purpose, gp3 tách IOPS/throughput độc lập với size | Boot volume, dev/test |
| io2/io1 | SSD | IOPS cao nhất (>16000), **Multi-Attach** | Database lớn (Oracle, SQL Server cluster) |
| st1 | HDD | Throughput-optimized, rẻ | Big data, log processing |
| sc1 | HDD | Cold storage, rẻ nhất | Dữ liệu truy cập rất hiếm |

💡 *EBS bị "khóa" (lock) vào 1 AZ — muốn move sang AZ/region khác phải tạo **Snapshot** rồi restore volume mới.*
💡 *Multi-Attach chỉ hỗ trợ io1/io2, và các instance phải **cùng AZ**, cần filesystem hỗ trợ concurrent access (không phải EBS tự lo việc đồng bộ dữ liệu).*

---

### EFS (Elastic File System)
- Giao thức **NFSv4**, chỉ hỗ trợ **Linux**.
- **Multi-AZ** tự động, nhiều EC2 mount cùng lúc → khác với EBS (chỉ 1 instance, trừ Multi-Attach).
- **Performance Modes:** General Purpose (đa số trường hợp) vs Max I/O (throughput cao, latency cao hơn — dùng cho big data song song hàng nghìn client).
- **Throughput Modes:** Bursting (scale theo size) / Provisioned (fixed, trả riêng) / Elastic (tự scale, trả theo dùng thực tế).

💡 *"Nhiều EC2 cần share file system, Linux" → EFS. Nếu Windows → FSx for Windows.*

---

### Storage Gateway (Hybrid Cloud)
- **File Gateway:** cache NFS/SMB on-premise, lưu file thật trên S3.
- **Volume Gateway - Stored mode:** dữ liệu **gốc lưu on-premise**, backup async lên S3 (dùng khi cần low-latency truy cập local + backup cloud).
- **Volume Gateway - Cached mode:** dữ liệu **gốc lưu trên S3**, chỉ cache phần hay dùng ở local (dùng khi muốn giảm storage on-premise).
- **Tape Gateway:** thay thế physical tape backup bằng virtual tape lưu trên S3/Glacier.

---

### FSx
- **FSx for Windows:** hỗ trợ SMB, tích hợp Active Directory → dùng cho ứng dụng Windows cần shared storage.
- **FSx for Lustre:** file system hiệu năng cao cho **HPC, Machine Learning**, tích hợp trực tiếp với S3 (load dữ liệu song song cực nhanh).

---

## 3. DATABASES

### RDS

**Multi-AZ vs Read Replica** (điểm hay nhầm nhất trong đề thi):
| | Multi-AZ | Read Replica |
|---|---|---|
| Mục đích | High Availability (HA) | Scale read performance |
| Replication | Synchronous | Asynchronous |
| Failover | Tự động | Không tự động (phải promote thủ công) |
| Truy cập | Chỉ standby, không query được | Query được (read-only) |
| Cross-region | Không | Có thể |

💡 *"Muốn scale đọc" → Read Replica. "Muốn tăng độ sẵn sàng, tự động failover" → Multi-AZ. Có thể dùng cả 2 cùng lúc.*

**Aurora** (đáng chú ý vì hay so sánh với RDS thường):
- Tương thích MySQL/PostgreSQL nhưng nhanh hơn **5x/3x**.
- Storage tự động scale 10GB → 128TB, **6 bản copy trên 3 AZ** → độ bền cao hơn RDS Multi-AZ thường (chỉ 2 bản).
- **Aurora Serverless:** tự động scale compute theo tải, tốt cho workload **không liên tục/khó dự đoán** (dev/test, ứng dụng dùng ít).
- **Aurora Global Database:** replication cross-region **<1 giây**, dùng cho DR toàn cầu hoặc giảm latency đọc cho user đa vùng.

---

### DynamoDB

- NoSQL, serverless, **single-digit millisecond latency** ở bất kỳ scale nào.
- **Partition Key** (bắt buộc) quyết định việc phân phối dữ liệu vào các partition vật lý → chọn key có **độ phân tán cao** để tránh "hot partition".
- **GSI vs LSI:**
  - **GSI:** partition key + sort key **khác hoàn toàn** bảng gốc, có thể tạo/xóa sau khi bảng đã tồn tại, có capacity riêng.
  - **LSI:** **cùng** partition key, khác sort key, phải tạo **lúc tạo bảng**, dùng chung capacity với bảng gốc.
- **DAX:** cache layer, giảm latency xuống **microsecond** — chỉ dùng cho **read-heavy** workload, không thay thế được cần cho write.
- **Global Tables:** multi-region, **active-active** (đọc/ghi ở mọi region) — khác Aurora Global DB (chỉ 1 region ghi được).
- **On-Demand vs Provisioned capacity:** On-Demand cho traffic **không đoán trước** (trả theo request), Provisioned cho traffic **ổn định, dự đoán được** (rẻ hơn nếu dùng đều).

---

### ElastiCache

| | Redis | Memcached |
|---|---|---|
| Data structure | Phức tạp (list, set, sorted set) | Chỉ key-value đơn giản |
| Persistence | Có (snapshot, AOF) | Không |
| Replication/Multi-AZ | Có | Không |
| Multi-threading | Không (single-threaded) | Có |
| Use case | Leaderboard, session store, cần HA | Cache đơn giản, cần multi-thread |

**Caching Patterns:**
- **Lazy Loading:** chỉ load vào cache khi có cache miss → cache luôn chứa data mới nhất được request, nhưng có thể trả **stale data** nếu DB update mà không invalidate cache.
- **Write Through:** ghi vào cache **đồng thời** khi ghi DB → cache luôn đồng bộ, nhưng **tốn chi phí ghi** cho data ít khi được đọc.

💡 *"Cần persistence + replication cho cache" → luôn chọn Redis, không phải Memcached.*

---

### Redshift
- **Data warehouse** cho **OLAP** (phân tích), khác RDS/Aurora dùng cho **OLTP** (giao dịch).
- Columnar storage → tối ưu cho query aggregate trên nhiều dòng nhưng ít cột.
- **Redshift Spectrum:** query trực tiếp data trên S3 **mà không cần load vào Redshift** → tiết kiệm chi phí storage khi data ít truy cập.

---

### Purpose-Built Databases (hay bị hỏi "chọn DB nào cho use case X")

| Service | Loại | Use case |
|---|---|---|
| **DynamoDB** | Key-value/Document NoSQL | Scale cực lớn, latency ms |
| **DocumentDB** | Document (tương thích MongoDB) | Migrate app đang dùng MongoDB lên AWS managed |
| **Neptune** | Graph database | Social network, recommendation engine, **fraud detection** (quan hệ nhiều chiều phức tạp) |
| **Timestream** | Time-series | IoT sensor data, application/infra metrics theo thời gian |
| **QLDB (Quantum Ledger Database)** | Ledger, immutable | Cần **lịch sử thay đổi minh bạch, không sửa được** (VD: audit tài chính, supply chain) — khác blockchain vì có **1 owner trung tâm** |
| **Keyspaces** | Wide-column (tương thích Cassandra) | Migrate app Cassandra lên managed serverless |

💡 *Phân biệt QLDB vs Neptune: QLDB trả lời "**điều gì đã xảy ra và theo thứ tự nào**" (audit trail bất biến); Neptune trả lời "**thực thể này liên quan gì đến thực thể khác**" (quan hệ/graph).*
💡 *"App đang chạy MongoDB on-premise, muốn migrate lên managed" → DocumentDB (không phải DynamoDB, vì khác API/query model).*

---

## 4. NETWORKING

### VPC Cơ Bản

**Kiến trúc cơ bản:**
- **Internet Gateway (IGW):** cho phép subnet public giao tiếp 2 chiều với Internet — phải attach vào VPC, và subnet cần route `0.0.0.0/0 → IGW` trong Route Table để được coi là "public".
- **Route Table:** quy định traffic từ subnet đi đâu; mỗi subnet gắn với 1 route table (mặc định là Main Route Table nếu không gán riêng).
- **Public Subnet:** có route tới IGW. **Private Subnet:** không có route trực tiếp tới IGW (ra ngoài phải qua NAT Gateway).
- **Bastion Host:** EC2 đặt ở public subnet, dùng làm "cửa ngõ" SSH/RDP vào các instance ở private subnet → hiện nay thường thay bằng **Session Manager** để không cần mở port 22/3389.
- **Egress-Only Internet Gateway:** giống NAT Gateway nhưng dành cho **IPv6** (**stateful**: cho phép instance khởi tạo kết nối ra ngoài và nhận response trả về, nhưng chặn mọi kết nối **khởi tạo từ Internet vào**).

💡 *"EC2 ở private subnet cần SSH vào để debug, nhưng không muốn mở port 22 ra Internet" → Bastion Host (hoặc tốt hơn: Session Manager).*

- **NACL vs Security Group** (câu hỏi kinh điển):

| | Security Group | NACL |
|---|---|---|
| Level | Instance (ENI) | Subnet |
| State | **Stateful** (return traffic tự động allow) | **Stateless** (phải khai báo rule cả 2 chiều) |
| Rules | Chỉ **Allow** | Cả **Allow và Deny** |
| Đánh giá | Đánh giá **tất cả rules** | Đánh giá theo **thứ tự số rule** từ thấp đến cao |

💡 *"Muốn block 1 IP cụ thể" → chỉ NACL làm được (SG không hỗ trợ Deny rule).*

**NAT Gateway vs NAT Instance:**
- NAT Gateway: managed, **high availability trong 1 AZ**, không cần patch, băng thông tự scale → **luôn được khuyên dùng** trong đề thi trừ khi có lý do đặc biệt (VD: cần làm bastion kiêm NAT).
- NAT Instance: EC2 tự quản lý, rẻ hơn cho traffic thấp nhưng phải tự lo HA/patch.

**VPC Peering:**
- **Non-transitive**: nếu A peer B, B peer C → **A không tự động truy cập được C**. Phải tạo peering riêng A-C hoặc dùng **Transit Gateway**.
- Không được có CIDR trùng nhau.

**VPC Endpoints:**
- **Gateway Endpoint:** chỉ cho **S3 và DynamoDB**, miễn phí, cấu hình qua route table.
- **Interface Endpoint (PrivateLink):** cho hầu hết service khác, tạo ENI với private IP, có phí theo giờ.

💡 *"EC2 trong private subnet cần truy cập S3 mà không qua internet" → Gateway Endpoint (không phải NAT Gateway, vì NAT vẫn đi qua Internet Gateway).*

**VPC Flow Logs:** ghi lại thông tin traffic IP đi vào/ra ENI (accept/reject) → dùng để **troubleshoot connectivity** (VD: SG/NACL chặn nhầm) hoặc phân tích bảo mật. **Không phải** dùng để xem nội dung packet.

---

### Kết Nối Hybrid: Site-to-Site VPN vs Direct Connect vs Transit Gateway

| | Site-to-Site VPN | Direct Connect (DX) | Transit Gateway |
|---|---|---|---|
| Kết nối qua | **Internet** (mã hóa IPSec) | **Đường vật lý riêng** (leased line, không qua Internet) | Hub trung tâm kết nối nhiều VPC/VPN/DX |
| Setup time | **Phút** | **Tuần-tháng** (cần kéo dây vật lý) | Phút |
| Bandwidth | Giới hạn (thường <1.25Gbps/tunnel) | **1Gbps - 100Gbps**, ổn định | Tùy kết nối bên dưới |
| Consistency | Có thể jitter (qua Internet công cộng) | **Consistent, low latency** | - |
| Use case | Cần nhanh, backup cho DX, chi phí thấp | **Cần băng thông lớn ổn định lâu dài**, giảm data transfer cost | **Nhiều VPC** (hàng chục-hàng trăm) cần kết nối qua lại + on-premise |

- **Direct Connect Gateway:** cho phép 1 kết nối DX truy cập **nhiều VPC ở nhiều region khác nhau** (khác Transit Gateway chỉ trong 1 region trừ khi peering).
- **VPN CloudHub:** dùng khi có **nhiều site on-premise** cần kết nối vào VPC qua VPN (hub-and-spoke đơn giản, không cần Transit Gateway).
- **Transit Gateway:** giải quyết vấn đề **"peering mesh"** — thay vì VPC Peering từng cặp (n² connections khi có nhiều VPC), dùng 1 hub trung tâm → đơn giản hóa quản lý routing khi có **nhiều VPC + nhiều VPN/DX**. Hỗ trợ **transitive routing** (khác VPC Peering là non-transitive).

💡 *"Cần backup connection cho Direct Connect, chi phí thấp, dùng khi DX down" → Site-to-Site VPN làm failover.*
💡 *"Hàng chục VPC ở nhiều account cần kết nối qua lại + về on-premise" → Transit Gateway (không phải VPC Peering vì không scale được, không transitive).*
💡 *"Cần độ trễ thấp ổn định, băng thông lớn, không muốn đi qua Internet công cộng vì lý do bảo mật/compliance" → Direct Connect.*

---

### Global Accelerator vs CloudFront (dễ nhầm vì cả 2 đều dùng AWS Edge Network)

| | Global Accelerator | CloudFront |
|---|---|---|
| Hoạt động ở layer | 3/4 (TCP/UDP, IP) | 7 (HTTP/HTTPS) |
| Cơ chế | Route traffic qua **AWS backbone network** tới endpoint gần nhất (ALB/NLB/EC2/EIP) | **Cache content** tại edge location |
| Static IP | Có, **Anycast IP cố định** | Không (dùng domain) |
| Use case | Non-HTTP use case (gaming, IoT, VoIP), cần **static IP + failover nhanh** giữa các region | Web content, video streaming, cần **cache** để giảm tải origin |

💡 *"Cần static IP + cải thiện performance cho traffic không phải HTTP (VD: TCP/UDP gaming)" → Global Accelerator. "Cần cache static/dynamic content cho website" → CloudFront.*

---

### Load Balancers

| | ALB | NLB | GWLB |
|---|---|---|---|
| Layer | 7 (HTTP/HTTPS) | 4 (TCP/UDP) | 3 (IP) |
| Routing | Path/host-based | IP/Port | N/A |
| Latency | Cao hơn NLB | **Cực thấp** | - |
| Static IP | Không | **Có** (Elastic IP) | - |
| Use case | Web app, microservices | Gaming, IoT cần hiệu năng cực cao | Firewall, IDS/IPS bên thứ 3 |

💡 *"Cần static IP cho load balancer" → chỉ NLB hỗ trợ trực tiếp (ALB cần qua Global Accelerator nếu muốn static IP).*
💡 *"Route dựa vào path URL (/api, /images)" → ALB.*

**Chi tiết thêm:**
- **Health Check:** LB định kỳ ping target (path, port, threshold) → instance fail health check bị đưa ra khỏi rotation, không nhận traffic mới cho tới khi pass lại.
- **Cross-Zone Load Balancing:** phân phối traffic đều ra **tất cả instance ở mọi AZ** thay vì chỉ trong AZ nhận request → ALB bật mặc định miễn phí; NLB tắt mặc định, bật thì tính phí data transfer cross-AZ.
- **Sticky Sessions (session affinity):** dùng cookie để route user về **cùng 1 target** trong suốt phiên → cần cho app lưu session state ở local instance (không khuyến khích — nên dùng ElastiCache/DynamoDB cho session thay vì sticky session).

---

### Route 53

**Routing Policies (hay ra đề thi tình huống):**
- **Simple:** 1 resource, không health check.
- **Weighted:** phân bổ % traffic → **A/B testing, canary deployment**.
- **Latency-based:** route user tới region có **latency thấp nhất** (không phải gần nhất về địa lý).
- **Failover:** active-passive, cần health check → **DR scenario**.
- **Geolocation:** route theo **vị trí user** (compliance, content localization — VD: luật yêu cầu user EU chỉ truy cập server EU).
- **Geoproximity:** giống Geolocation nhưng có thể **"bias"** để mở rộng/thu hẹp vùng phủ của 1 resource.
- **Multi-Value:** trả về nhiều IP (tối đa 8) kèm health check → tăng khả năng chịu lỗi đơn giản (không thay thế được Load Balancer thực sự).

💡 *Phân biệt Latency-based (dựa trên đo lường latency thực tế) vs Geolocation (dựa trên vị trí địa lý user, có thể không phải latency thấp nhất) — đề thi hay đánh lừa 2 cái này.*

---

### CloudFront

- **OAI/OAC (Origin Access Identity/Control):** đảm bảo **chỉ CloudFront** mới truy cập được S3 bucket trực tiếp (chặn user truy cập thẳng S3 URL).
- **Signed URL:** cấp quyền truy cập cho **1 file cụ thể**.
- **Signed Cookie:** cấp quyền truy cập cho **nhiều file cùng lúc** (VD: toàn bộ video trong 1 khóa học).
- **Lambda@Edge vs CloudFront Functions:** CloudFront Functions **nhẹ hơn, rẻ hơn, latency thấp hơn** (dùng JS, chỉnh sửa header/URL đơn giản); Lambda@Edge **mạnh hơn** (dùng Node.js/Python, có thể gọi network, xử lý phức tạp hơn).

---

### Hybrid & Edge Infrastructure
- **AWS Outposts:** mang **hardware AWS thật** đặt tại datacenter khách hàng → chạy EC2/EBS/ECS **on-premise** nhưng quản lý qua cùng API/console AWS, dùng khi cần **low-latency local processing** hoặc **data residency** (dữ liệu không được rời khỏi datacenter).
- **Local Zones:** AWS đặt hạ tầng compute/storage gần **thành phố lớn** hơn (ngoài region chính) → giảm latency cho user ở khu vực đó (VD: game streaming, video rendering).
- **Wavelength:** hạ tầng AWS đặt **trong mạng 5G của telecom** → ứng dụng cần **latency cực thấp** cho thiết bị mobile/IoT (AR/VR, connected vehicle).

💡 *Phân biệt: Outposts = mang cả 1 "mini AWS" vào datacenter riêng; Local Zones = AWS mở rộng gần thành phố; Wavelength = AWS gắn thẳng vào mạng 5G.*

---

## 5. MONITORING & MANAGEMENT

### CloudWatch vs CloudTrail (hay bị nhầm lẫn nhất)

| | CloudWatch | CloudTrail |
|---|---|---|
| Trả lời câu hỏi | "Hệ thống đang chạy **như thế nào**?" (performance) | "**Ai** đã làm **gì**?" (audit) |
| Dữ liệu | Metrics, Logs, Alarms | API call history |
| Use case | Monitor CPU, set alarm auto scaling | Điều tra ai xóa 1 resource, compliance audit |

💡 *"Cần biết ai đã terminate EC2 instance" → CloudTrail. "Cần alert khi CPU > 80%" → CloudWatch.*

**CloudTrail chi tiết:**
- **Management events** (control plane — tạo/xóa resource): bật **mặc định**, miễn phí, lưu 90 ngày.
- **Data events** (data plane — VD: GetObject trên S3, Lambda Invoke): **không bật mặc định**, có phí, dùng khi cần audit chi tiết truy cập data.

### AWS Config
- Ghi lại **lịch sử cấu hình** của resource theo thời gian (config timeline) → trả lời "resource này **trông như thế nào** tại thời điểm X" — khác CloudTrail (trả lời **ai** gọi API nào).
- **Config Rules:** đánh giá resource có tuân thủ (compliant) quy tắc đã định nghĩa không (VD: "mọi EBS volume phải encrypted") → có thể trigger **remediation** tự động qua SSM Automation.
- **Conformance Packs:** gói nhiều Config Rules + remediation action, deploy hàng loạt qua Organizations.

💡 *"Muốn biết Security Group này đã bị đổi rule lúc nào, giá trị cũ là gì" → AWS Config (config history), không phải CloudTrail (chỉ biết ai gọi API, không lưu snapshot state).*

### X-Ray
- **Distributed tracing:** theo dõi request đi qua nhiều service (API Gateway → Lambda → DynamoDB...) → vẽ **service map**, tìm ra bottleneck/lỗi nằm ở service nào.
- Dùng khi debug **microservices/serverless** phức tạp mà CloudWatch Logs riêng lẻ từng service không đủ để thấy toàn cảnh.

### Systems Manager
- **Session Manager:** SSH/RDP vào instance **không cần mở port 22/3389**, không cần bastion host, không cần key pair → **bảo mật hơn** đáng kể, hay là đáp án đúng khi đề bài nhấn mạnh "secure access without bastion".
- **Parameter Store:** lưu config/secret **miễn phí**, tích hợp KMS → dùng khi không cần tính năng rotation tự động.
- **Secrets Manager** (khác Parameter Store): có **tự động rotation** secret, tích hợp sẵn RDS/Redshift, nhưng **có phí** → chọn cái này khi đề bài yêu cầu "automatic rotation".

---

## 6. SECURITY & IDENTITY

### IAM Roles vs Users (khi nào dùng cái nào)
- **IAM Role:** dùng cho **service-to-service** (EC2 gọi S3, Lambda gọi DynamoDB) hoặc **cross-account access** → **credentials tạm thời**, tự động xoay vòng, **best practice**.
- **IAM User + Access Key:** chỉ nên dùng cho trường hợp **không thể** dùng role (VD: ứng dụng bên thứ 3 ngoài AWS) → **hạn chế tối đa** trong đề thi, luôn ưu tiên Role.
- **STS AssumeRole:** cấp credentials tạm thời (thường 1 giờ) để "đóng vai" 1 role khác → nền tảng của **cross-account access** và **federation** (Cognito Identity Pool, SAML/AD).

### IAM Policy Evaluation Logic (câu hỏi "quyền cuối cùng là gì?")
Thứ tự đánh giá khi nhiều policy áp dụng cùng lúc:
1. Mặc định: **Deny** (implicit deny).
2. Có **Explicit Deny** ở bất kỳ policy nào (identity-based, resource-based, SCP, permission boundary) → **luôn Deny**, không gì override được.
3. Không có Deny nhưng có ít nhất 1 **Explicit Allow** phù hợp → **Allow**.
4. Không có Allow nào → **Deny** (implicit).

💡 *"Explicit Deny thắng tất cả" — đây là câu hỏi kinh điển: user có Allow từ IAM policy nhưng SCP cấp trên Deny → kết quả vẫn là **Deny**.*

- **Permission Boundary:** giới hạn quyền **tối đa** mà 1 IAM role/user có thể có, dù identity policy cho phép nhiều hơn → dùng khi cần **delegate quyền tạo IAM role cho developer** nhưng vẫn kiểm soát trần quyền hạn.
- **SCP (Service Control Policy) trong Organizations:** áp dụng ở cấp **account/OU**, giới hạn quyền tối đa cho **toàn bộ account** (kể cả root user của account đó) — SCP **không tự cấp quyền**, chỉ giới hạn (cần kết hợp IAM policy để thực sự cấp quyền).

### AWS Organizations & Multi-Account
- **Consolidated Billing:** gộp hóa đơn nhiều account, hưởng chung **volume discount** và Reserved Instance/Savings Plan sharing.
- **OU (Organizational Unit):** nhóm account theo mục đích (VD: Prod OU, Dev OU) để áp SCP theo nhóm.
- **Control Tower:** thiết lập **landing zone** chuẩn hóa nhanh (multi-account setup, guardrails) — dùng khi cần **best-practice multi-account từ đầu** thay vì tự cấu hình Organizations thủ công.

💡 *"Muốn 1 account riêng cho mỗi team + tách biệt bảo mật + gộp chung hóa đơn để có discount" → AWS Organizations.*
💡 *"Cấm toàn bộ account trong OU tạo resource ngoài region ap-southeast-1, kể cả admin account đó" → SCP.*

### IAM Identity Center (tên cũ: AWS SSO)
- **Single Sign-On tập trung** cho toàn bộ Organization → user đăng nhập **1 lần**, truy cập nhiều AWS account + ứng dụng SaaS (Salesforce, Slack...) mà không cần IAM User riêng ở từng account.
- **Permission Sets** (giống policy template) gán cho user/group theo account → quản lý quyền tập trung thay vì tạo IAM Role thủ công ở từng account.
- Hỗ trợ **external Identity Provider** (Azure AD, Okta) qua SAML → dùng khi công ty đã có hệ thống identity riêng, muốn **liên kết (federate)** vào AWS.

💡 *"Nhân viên cần truy cập nhiều AWS account bằng 1 bộ credential duy nhất, quản lý tập trung" → IAM Identity Center, không phải tạo IAM User ở từng account.*

### AWS Directory Service
- **AWS Managed Microsoft AD:** Active Directory thật chạy trên AWS, hỗ trợ **trust relationship** với AD on-premise → dùng khi cần domain-join cho **FSx for Windows, RDS SQL Server, EC2 Windows**.
- **AD Connector:** chỉ là **proxy/redirect** request AD về domain controller **on-premise** sẵn có → không lưu identity trên AWS, dùng khi muốn giữ AD gốc tại chỗ.
- **Simple AD:** AD tương thích cơ bản, độc lập, không cần trust với on-premise → dùng cho ứng dụng đơn giản cần LDAP/Kerberos, quy mô nhỏ.

💡 *"Đã có AD on-premise, muốn EC2/FSx trên AWS domain-join vào mà không di chuyển AD" → AD Connector (nếu chỉ cần proxy) hoặc Managed Microsoft AD + trust (nếu cần AD thật chạy trên AWS).*

### KMS
- **CMK (Customer Master Key):**
  - AWS managed: miễn phí, AWS tự xoay key.
  - Customer managed: **kiểm soát toàn bộ** (bật/tắt, xoay key, key policy), có phí — chọn khi cần **audit trail chi tiết hoặc cross-account key sharing**.
- **Envelope Encryption:** KMS mã hóa **data key**, data key mã hóa **data thật** → giúp encrypt file lớn nhanh hơn (không phải gửi cả file lớn qua KMS API, chỉ gửi data key nhỏ).

### WAF vs Shield vs GuardDuty (hay bị hỏi phân biệt)
| Service | Bảo vệ khỏi | Cách hoạt động |
|---|---|---|
| **WAF** | SQL injection, XSS, bot | Rule-based filtering ở **layer 7** (HTTP) |
| **Shield** | DDoS | Tự động bảo vệ **layer 3/4** |
| **GuardDuty** | Threat nói chung (compromised instance, crypto mining) | ML phân tích log (CloudTrail, VPC Flow Logs, DNS) |

💡 *"Chặn SQL injection" → WAF. "Chống DDoS volumetric attack" → Shield. "Phát hiện instance bị compromise đang mining crypto" → GuardDuty.*

### Cognito
- **User Pools:** quản lý **danh tính** người dùng (đăng ký/đăng nhập) — trả về JWT token.
- **Identity Pools:** cấp **AWS credentials tạm thời** để user truy cập trực tiếp AWS resource (VD: upload thẳng lên S3 từ mobile app) — thường dùng **sau** User Pools.

### Các Security Service Khác (hay bị bỏ sót trong ôn tập)
- **ACM (Certificate Manager):** cấp và **tự động renew miễn phí** SSL/TLS certificate cho ALB/CloudFront/API Gateway → không phải tự mua/renew cert thủ công.
- **Macie:** dùng ML **tự động phát hiện dữ liệu nhạy cảm** (PII, thông tin thẻ tín dụng) nằm trong S3 → dùng cho **data privacy compliance**.
- **Inspector:** tự động **scan lỗ hổng bảo mật (vulnerability)** trên EC2/container image/Lambda → dùng cho **vulnerability assessment**, khác GuardDuty (GuardDuty phát hiện threat đang diễn ra, Inspector quét lỗ hổng tiềm ẩn).
- **Security Hub:** tổng hợp và **chuẩn hóa finding** từ GuardDuty, Inspector, Macie, Config... vào 1 dashboard duy nhất → dùng khi cần **cái nhìn tổng quan bảo mật toàn account/organization**.
- **AWS Artifact:** kho lưu trữ **báo cáo compliance** (ISO, PCI-DSS, SOC) do AWS cung cấp sẵn — dùng khi auditor cần bằng chứng compliance của AWS (không phải scan tài nguyên của bạn).

💡 *Phân biệt nhanh: Macie = tìm **data nhạy cảm**; Inspector = tìm **lỗ hổng phần mềm**; GuardDuty = phát hiện **threat/hành vi bất thường**; Security Hub = **gộp** tất cả finding lại 1 chỗ.*

---

## 7. APPLICATION INTEGRATION

### SQS vs SNS vs EventBridge (nền tảng của rất nhiều câu hỏi decoupling)

| | SQS | SNS | EventBridge |
|---|---|---|---|
| Mô hình | Queue (pull) | Pub/Sub (push) | Event bus |
| Consumer | 1 message chỉ xử lý bởi **1 consumer** | **Nhiều** subscriber cùng nhận | Route event dựa trên **pattern/rule** |
| Use case | Decouple, buffer, xử lý bất đồng bộ | **Fan-out** (1 event → nhiều nơi xử lý) | Tích hợp SaaS, event routing phức tạp |

**SQS chi tiết:**
- **Standard Queue:** throughput không giới hạn, **best-effort ordering**, **at-least-once** (có thể duplicate).
- **FIFO Queue:** đảm bảo **thứ tự** và **exactly-once**, nhưng giới hạn throughput (300 TPS, 3000 với batching).
- **Visibility Timeout:** sau khi consumer nhận message, message đó **"ẩn"** khỏi queue trong khoảng thời gian này — nếu consumer không xử lý xong và xóa message trước khi hết timeout, message sẽ **xuất hiện lại** để consumer khác xử lý.
- **DLQ (Dead Letter Queue):** chứa message bị fail **quá số lần retry quy định** → dùng để debug, tránh message "poison" làm nghẽn queue chính.

💡 *"1 event cần trigger nhiều action khác nhau (VD: order tạo → gửi email + cập nhật inventory + ghi log)" → SNS fan-out ra nhiều SQS queue, mỗi service tự xử lý độc lập.*

### Amazon MQ
- **Managed message broker** hỗ trợ giao thức chuẩn (JMS, AMQP, MQTT, STOMP) — dùng khi **migrate** ứng dụng đang chạy ActiveMQ/RabbitMQ on-premise lên AWS mà **không muốn viết lại code** (SQS/SNS dùng API riêng của AWS, không tương thích).
- Khác SQS/SNS: MQ dùng khi cần **giữ nguyên protocol cũ**; SQS/SNS dùng khi xây **mới** trên AWS (scale tốt hơn, rẻ hơn, cloud-native hơn).

💡 *"App on-premise đang dùng RabbitMQ, muốn chuyển lên AWS mà không sửa code" → Amazon MQ, không phải SQS.*

### Kinesis Data Streams vs Firehose (rất hay nhầm)
| | Data Streams | Firehose |
|---|---|---|
| Latency | **Real-time** (~200ms) | **Near real-time** (min 60s buffer) |
| Quản lý | Bạn tự quản lý shard, viết consumer | **Fully managed**, không cần code consumer |
| Lưu trữ | Retention 1-365 ngày, phải tự đọc | Không lưu, đẩy thẳng đến đích |
| Destination | Custom (Lambda, EC2, KDA) | S3, Redshift, OpenSearch, Splunk có sẵn |

💡 *"Cần xử lý real-time với custom logic" → Data Streams. "Chỉ cần đẩy log vào S3 tự động, không cần code nhiều" → Firehose.*

### Step Functions
- **Standard:** dùng cho workflow **dài** (tới 1 năm), giá theo **số state transition**, đảm bảo **exactly-once**.
- **Express:** dùng cho workflow **ngắn, tần suất cao** (IoT data processing), giá theo **số lần chạy + duration**, **at-least-once**.

### API Gateway
- **REST API:** đầy đủ tính năng nhất — request validation, API key, usage plan, **caching** (giảm gọi backend), transform request/response.
- **HTTP API:** **rẻ hơn (~70%), nhanh hơn** REST API nhưng ít tính năng hơn (không cache, không request validation) → dùng khi chỉ cần **proxy đơn giản tới Lambda/HTTP backend**.
- **WebSocket API:** giao tiếp 2 chiều real-time (chat app, live dashboard, gaming).
- **Throttling:** giới hạn request rate (mặc định account-level, cấu hình được theo stage/method) → bảo vệ backend khỏi bị quá tải, trả về **429 Too Many Requests** khi vượt.
- **Caching:** cache response ở edge theo TTL → giảm số lần gọi backend, giảm chi phí + tăng tốc.
- **Authorization:** IAM, Cognito User Pools Authorizer, hoặc **Lambda Authorizer** (custom logic, VD: kiểm tra JWT bên thứ 3).
- **Usage Plans + API Keys:** giới hạn/throttle theo từng khách hàng (VD: SaaS bán API theo tier).

💡 *"Cần API rẻ, nhanh, chỉ proxy tới Lambda, không cần cache/validation phức tạp" → HTTP API. "Cần caching, request validation, usage plan cho nhiều khách hàng" → REST API.*

---

## 8. DATA & ANALYTICS

### Athena vs Redshift Spectrum vs EMR
- **Athena:** serverless SQL trên S3, trả tiền theo TB scan → dùng cho **query ad-hoc, không thường xuyên**.
- **Redshift Spectrum:** cũng query S3 nhưng **join được** với table trong Redshift → dùng khi **đã có** Redshift cluster và cần kết hợp data warehouse + data lake.
- **EMR:** cần xử lý **phức tạp hơn SQL** (Spark, custom code, ML pipeline) trên big data.

💡 *Tối ưu Athena: nén data (Parquet/ORC), **partition** theo cột hay filter (VD: date) → giảm data scan → giảm chi phí trực tiếp.*

### Glue
- **Data Catalog:** metadata repository dùng chung cho Athena, Redshift Spectrum, EMR.
- **Crawler:** tự động quét S3/RDS để **suy ra schema** và đưa vào Data Catalog.

---

## 9. MIGRATION & TRANSFER

### Snow Family — chọn theo dung lượng & điều kiện mạng
- **DataSync:** dùng khi **có kết nối mạng tốt**, cần transfer **liên tục/định kỳ** (không phải 1 lần).
- **Snowball Edge:** dùng khi data lớn (**chục TB - PB**) và **internet chậm/không đủ** để transfer online trong thời gian hợp lý.
- **Snowmobile:** data cực lớn (**exabyte**), toàn bộ datacenter.

💡 *Công thức tính nhanh: nếu thời gian transfer qua mạng > 1 tuần → cân nhắc Snowball thay vì DataSync/S3 Transfer Acceleration.*

### DMS (Database Migration Service)
- **Homogeneous** (cùng engine, VD: MySQL → MySQL): chỉ cần DMS.
- **Heterogeneous** (khác engine, VD: Oracle → Aurora PostgreSQL): cần thêm **SCT (Schema Conversion Tool)** để convert schema trước, DMS chỉ migrate **data**.
- **CDC (Change Data Capture):** cho phép migrate liên tục, **source vẫn hoạt động bình thường** trong lúc migrate → giảm downtime.

---

## 10. COST OPTIMIZATION

**So sánh nhanh các discount:**
- **Reserved Instance:** cam kết **loại instance cụ thể**, discount cao nhất nhưng ít linh hoạt.
- **Savings Plan:** cam kết **mức chi tiêu $/giờ**, linh hoạt đổi instance type/family/region (Compute Savings Plan) hoặc chỉ EC2 (EC2 Instance Savings Plan).
- **Spot:** rẻ nhất nhưng rủi ro bị thu hồi.

💡 *"Cần tiết kiệm chi phí nhưng vẫn linh hoạt đổi instance family theo nhu cầu" → Savings Plans, không phải Reserved Instance.*

**Công cụ theo dõi & tối ưu chi phí:**
- **Trusted Advisor:** check tự động theo 5 nhóm (Cost, Performance, Security, Fault Tolerance, Service Limits) → gợi ý **cụ thể** (VD: "EBS volume này không attach, nên xóa"). Đầy đủ tính năng cần **Business/Enterprise Support plan**.
- **Compute Optimizer:** dùng ML phân tích usage để gợi ý **đúng size instance/Lambda memory** → giảm chi phí do **over-provisioned**.
- **Cost Explorer:** visualize chi phí theo thời gian, filter theo service/tag → dùng để **phân tích xu hướng chi tiêu**.
- **AWS Budgets:** đặt ngưỡng chi tiêu và **alert** khi gần/vượt ngưỡng (có thể tự động action, VD: dừng resource).
- **Cost and Usage Report (CUR):** báo cáo chi tiết nhất, xuất ra S3 → dùng khi cần **phân tích sâu bằng Athena/QuickSight**.

💡 *"Muốn biết instance nào đang bị over-sized, lãng phí" → Compute Optimizer. "Muốn alert khi chi tiêu vượt $1000/tháng" → Budgets.*

---

## 11. HIGH AVAILABILITY & DISASTER RECOVERY

### 4 chiến lược DR (từ rẻ → đắt, RTO/RPO giảm dần)

| Chiến lược | RTO/RPO | Chi phí | Mô tả |
|---|---|---|---|
| **Backup & Restore** | Cao (giờ) | Thấp nhất | Chỉ backup data, restore khi cần disaster |
| **Pilot Light** | Trung bình | Thấp | Core service (DB) **chạy sẵn** nhưng nhỏ, app server tắt, bật/scale khi cần |
| **Warm Standby** | Thấp | Trung bình | Bản scaled-down của **toàn bộ** hệ thống chạy sẵn, scale up khi disaster |
| **Multi-site Active/Active** | Gần bằng 0 | Cao nhất | Full production chạy song song ở nhiều region |

💡 *Câu hỏi hay cho số RTO/RPO cụ thể (VD: "RTO < 1 giờ, ngân sách hạn chế") — cần tính toán chiến lược phù hợp nhất, không phải luôn chọn cái tốt nhất.*

---

## 12. WELL-ARCHITECTED FRAMEWORK — 6 Pillars

1. **Operational Excellence:** IaC, automation, học từ failure.
2. **Security:** least privilege, defense in depth, encrypt everything.
3. **Reliability:** tự phục hồi (self-healing), test recovery procedure thường xuyên.
4. **Performance Efficiency:** dùng đúng resource, serverless khi có thể, review định kỳ.
5. **Cost Optimization:** chỉ trả cho cái cần, đo lường & theo dõi liên tục.
6. **Sustainability:** giảm energy footprint, dùng managed service để tối ưu tài nguyên dùng chung.

💡 *Đề thi hay hỏi "pillar nào bị vi phạm trong tình huống X" — đọc kỹ xem vấn đề là về **chi phí**, **bảo mật**, hay **khả năng phục hồi** để chọn đúng pillar.*

---

## 13. INFRASTRUCTURE AS CODE

### CloudFormation
- Định nghĩa hạ tầng bằng **template (YAML/JSON)** → tạo/update/xóa resource **nhất quán, lặp lại được**, thay vì click tay trên console.
- **Stack:** tập hợp resource được quản lý cùng nhau — xóa stack sẽ xóa toàn bộ resource bên trong (trừ khi có `DeletionPolicy: Retain`).
- **Change Set:** xem trước **những gì sẽ thay đổi** trước khi thực sự update stack → tránh update nhầm gây downtime.
- **StackSets:** deploy **cùng 1 template** ra **nhiều account/region** cùng lúc → dùng cho tổ chức lớn cần chuẩn hóa hạ tầng (VD: baseline security group cho mọi account).
- **Nested Stacks:** tách template lớn thành nhiều template con tái sử dụng được.
- **Drift Detection:** phát hiện khi resource bị **sửa tay ngoài CloudFormation** (không còn khớp với template).

💡 *"Deploy hạ tầng giống hệt nhau ra 50 account trong Organization" → StackSets.*
💡 *"Least operational overhead" + cần **provision hạ tầng lặp lại, version-controlled** → CloudFormation (so với việc tự script bằng CLI).*

---

## 14. BACKUP & DISASTER RECOVERY SERVICES

### AWS Backup
- **Tập trung hóa backup** cho nhiều service (EBS, RDS, DynamoDB, EFS, FSx...) vào 1 chỗ quản lý duy nhất, thay vì tự cấu hình backup riêng lẻ từng service.
- **Backup Plan:** định nghĩa lịch backup, retention, và **cross-region/cross-account copy** → dùng cho compliance yêu cầu backup ở region khác.
- **Vault Lock:** tương tự Object Lock cho backup → WORM, không ai xóa được backup trong retention period.

### AWS Elastic Disaster Recovery (DRS)
- Replicate **liên tục (block-level)** server on-premise hoặc cloud khác sang AWS → khi disaster, **launch recovery instance trong vài phút** (RTO thấp, RPO gần bằng 0).
- Khác Backup thông thường: DRS giữ server **luôn sẵn sàng để failover**, không phải chỉ lưu snapshot định kỳ.

💡 *"Cần RTO tính bằng phút cho toàn bộ server fleet on-premise, ngân sách cho phép" → Elastic Disaster Recovery, gần giống chiến lược **Warm Standby/Pilot Light** nhưng managed sẵn.*
💡 *"Cần 1 chỗ quản lý backup policy cho nhiều service AWS khác nhau, đảm bảo compliance retention" → AWS Backup.*

---

## 15. QUAN TRỌNG: BẢNG SO SÁNH NHANH TRƯỚC KHI THI

**Chọn Database theo tình huống:**
- Cần ACID, quan hệ phức tạp → **RDS/Aurora**
- Cần scale khủng, latency ms, schema linh hoạt → **DynamoDB**
- Cần cache tốc độ cao → **ElastiCache**
- Cần phân tích dữ liệu lớn (OLAP) → **Redshift**
- Cần đồ thị quan hệ (social network, fraud detection) → **Neptune**
- Cần time-series (IoT sensor data) → **Timestream**
- Cần ledger bất biến (tài chính) → **QLDB**

**Từ khóa → Service (luyện phản xạ):**
| Từ khóa trong đề | Service |
|---|---|
| "Cost-effective", "interruptible" | Spot Instance |
| "Serverless", "least operational overhead" | Lambda, Fargate, Aurora Serverless, DynamoDB |
| "Real-time streaming" | Kinesis Data Streams |
| "Millisecond latency", "NoSQL" | DynamoDB / ElastiCache |
| "Archive", "compliance retention" | Glacier Deep Archive |
| "Decouple microservices" | SQS |
| "Fan-out", "multiple subscribers" | SNS |
| "Audit API calls", "who did what" | CloudTrail |
| "Track configuration changes/compliance" | Config |
| "DDoS protection" | Shield |
| "SQL injection/XSS protection" | WAF |
| "No SSH/bastion needed" | Systems Manager Session Manager |
| "Static IP for load balancer" | NLB |
| "Path-based routing" | ALB |
| "Hybrid cloud, on-premise + AWS storage" | Storage Gateway |
| "Large data migration, poor bandwidth" | Snowball |
| "Consistent low-latency connection to on-premise, không qua Internet" | Direct Connect |
| "Nhiều VPC cần kết nối qua lại + on-premise, tránh peering mesh" | Transit Gateway |
| "Static IP cho non-HTTP traffic, cải thiện performance qua AWS backbone" | Global Accelerator |
| "Tự động renew SSL certificate miễn phí" | ACM |
| "Phát hiện PII/sensitive data trong S3" | Macie |
| "Quét lỗ hổng bảo mật trên EC2/container" | Inspector |
| "Deploy hạ tầng giống nhau ra nhiều account/region" | CloudFormation StackSets |
| "Giới hạn quyền tối đa toàn bộ account trong Organization" | SCP |
| "RTO tính bằng phút cho toàn bộ server fleet" | Elastic Disaster Recovery (DRS) |
| "Single Sign-On nhiều account/SaaS" | IAM Identity Center |
| "Track config history / who changed what value" | AWS Config |
| "Distributed tracing / debug microservices" | X-Ray |
| "Domain-join FSx/RDS SQL Server với AD on-premise" | AWS Directory Service |
| "Data residency / hardware AWS ngay tại datacenter" | Outposts |
| "Migrate RabbitMQ/ActiveMQ lên AWS không sửa code" | Amazon MQ |

---

## 16. EXAM TIPS — CHIẾN THUẬT LÀM BÀI

1. **Đọc câu hỏi 2 lần:** lần 1 hiểu bối cảnh, lần 2 tìm **constraint** thật sự (cost? security? performance? least effort?).
2. **Loại trừ đáp án sai rõ ràng trước** — thường có 1-2 đáp án sai ngay lập tức (service không phù hợp use case).
3. **Ưu tiên managed service** khi đề bài nói "least operational overhead" hoặc không có lý do đặc biệt để tự quản lý.
4. **Multi-AZ = High Availability**, **Multi-Region = Disaster Recovery** — đừng nhầm 2 khái niệm này.
5. Khi đề bài có **nhiều đáp án nghe "đúng"**, chọn cái **đơn giản/rẻ nhất** thỏa mãn yêu cầu (AWS thường đánh giá cao giải pháp tối giản).
6. Chú ý các từ **"MUST", "cannot", "least", "most cost-effective"** — đây là điều kiện ràng buộc chính để chọn đáp án.

Chúc bạn ôn tập hiệu quả và thi đỗ SAA-C03! 🎯
