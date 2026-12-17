# Bài giảng lý thuyết HTTTDN: học nhanh, hiểu bản chất

> Nguồn: các slide trên Moodle, gồm IS foundation, ERP & CRM, DSS, BI overview + BI Introduction, Recommender System, Modeling, Đặc tả xử lí.
> Cách đọc: mỗi khái niệm có **(1) tên đầy đủ**, **(2) giải thích một câu**, **(3) ví dụ đời thường**.
> ⭐ = hay ra đề · ⚠️ = dễ nhầm

## Bảng từ viết tắt (tra nhanh khi quên)

| Viết tắt | Tên đầy đủ | Nghĩa tiếng Việt |
|---|---|---|
| IS / HTTT | Information System | Hệ thống thông tin |
| IT | Information Technology | Công nghệ thông tin |
| CBIS | Computer-Based Information System | HTTT dựa trên máy tính |
| TPS | Transaction Processing System | Hệ xử lý giao dịch |
| PCS | Process Control System | Hệ điều khiển quá trình |
| ECS | Enterprise Collaboration System | Hệ cộng tác doanh nghiệp |
| MIS | Management Information System | Hệ thông tin quản lý |
| DSS | Decision Support System | Hệ hỗ trợ ra quyết định |
| EIS | Executive Information System | Hệ thông tin cho lãnh đạo |
| ES | Expert System | Hệ chuyên gia |
| KMS | Knowledge Management System | Hệ quản lý tri thức |
| KBIS | Knowledge-Based Information System | HTTT dựa trên tri thức |
| CRM | Customer Relationship Management | Quản lý quan hệ khách hàng |
| ERP | Enterprise Resource Planning | Hoạch định nguồn lực doanh nghiệp |
| SCM | Supply Chain Management | Quản lý chuỗi cung ứng |
| BI | Business Intelligence | Trí tuệ kinh doanh |
| DW | Data Warehouse | Kho dữ liệu |
| ETL | Extract – Transform – Load | Trích xuất – Biến đổi – Nạp |
| OLTP | Online Transaction Processing | Xử lý giao dịch trực tuyến |
| OLAP | Online Analytical Processing | Xử lý phân tích trực tuyến |
| KPI | Key Performance Indicator | Chỉ số hiệu suất chính |
| BPM | Business Performance Management | Quản lý hiệu suất kinh doanh |
| SCD | Slowly Changing Dimension | Chiều thay đổi chậm |
| RS | Recommender System | Hệ thống gợi ý |
| CF | Collaborative Filtering | Lọc cộng tác |
| MF | Matrix Factorization | Phân rã ma trận |
| NDCG | Normalized Discounted Cumulative Gain | (một độ đo xếp hạng) |
| DFD | Data Flow Diagram | Sơ đồ luồng dữ liệu |
| SA / SD | Structured Analysis / Structured Design | Phân tích / Thiết kế có cấu trúc |
| SRS | Software Requirements Specification | Tài liệu đặc tả yêu cầu phần mềm |
| ERD | Entity Relationship Diagram | Sơ đồ thực thể – kết hợp |
| UML | Unified Modeling Language | Ngôn ngữ mô hình hoá thống nhất |
| BPMN | Business Process Model and Notation | Ký hiệu mô hình quy trình nghiệp vụ |
| NLP | Natural Language Processing | Xử lý ngôn ngữ tự nhiên |
| AHP | Analytic Hierarchy Process | Phân tích thứ bậc |

---

## Bài 1. Hệ thống thông tin là gì?

### 1.1. Hệ thống (System)
**Hệ thống** là một nhóm thành phần liên kết với nhau, có **ranh giới** rõ và cùng làm việc vì **một mục tiêu**.

> 🧋 **Ví dụ quán trà sữa:** nguyên liệu (sữa, trà, trân châu) đi vào → nhân viên pha chế → ra ly trà sữa. Cả quán là một hệ thống.

⭐ Mọi hệ thống đều có **3 chức năng:**

| Chức năng | Nghĩa | Ở quán trà sữa |
|---|---|---|
| **Input** (đầu vào) | Thu nhận thứ cần xử lý | Nhập sữa, trà, đơn gọi món |
| **Processing** (xử lý) | Biến đổi đầu vào | Pha chế |
| **Output** (đầu ra) | Đưa kết quả tới nơi cần | Đưa ly trà sữa cho khách |

⭐ **Cybernetic system** (hệ thống tự điều chỉnh) là hệ thống có thêm 2 thứ:
- **Feedback** (phản hồi): dữ liệu cho biết hệ thống đang chạy tốt hay dở.
- **Control** (kiểm soát): xem phản hồi rồi điều chỉnh để đi đúng mục tiêu.

> 🌡️ **Ví dụ máy lạnh:** cảm biến đo nhiệt độ phòng (feedback) → thấy nóng hơn 25°C thì tăng công suất (control). Ở quán trà sữa: khách chê ngọt (feedback) thì quán giảm đường (control).

### 1.2. Hệ thống thông tin làm 5 việc
1. **Input**: nhập dữ liệu (thu ngân bấm đơn).
2. **Processing**: tính, so sánh, sắp xếp, phân loại, tổng hợp (máy tính tổng tiền).
3. **Output**: in hoá đơn, báo cáo, biểu đồ.
4. **Storage**: lưu vào cơ sở dữ liệu.
5. **Control**: theo dõi hệ thống có chạy đúng không.

### 1.3. ⭐ Năm nguồn lực của một IS
Mẹo nhớ: **"Người – Máy – Phần mềm – Dữ liệu – Mạng"**.

| Nguồn lực | Gồm gì | Ví dụ ở quán trà sữa |
|---|---|---|
| **People** (con người) | **End users** (người dùng) và **IS specialists** (người làm, vận hành hệ thống) | Thu ngân là end user; anh IT cài phần mềm là IS specialist |
| **Hardware** (phần cứng) | Máy móc, thiết bị | Máy tính tiền, máy in bill |
| **Software** (phần mềm) | Chương trình + **procedures** (hướng dẫn quy trình cho người) | App KiotViet; tờ hướng dẫn cách bấm đơn |
| **Data** (dữ liệu) | Dữ liệu giao dịch, cơ sở dữ liệu | Danh sách đơn hàng, menu |
| **Network** (mạng) | Internet, intranet, extranet | Wifi để gửi đơn lên server |

⚠️ **"Procedures" thuộc Software**, không thuộc People.

⚠️ **IS ≠ IT.**
- **IT** chỉ là phần công nghệ: máy, phần mềm, mạng.
- **IS** là toàn bộ hệ thống, gồm cả con người và quy trình. Về lý thuyết, IS có thể chạy hoàn toàn trên giấy (sổ ghi chép bán hàng thời xưa vẫn là một IS). Môn này học **CBIS**, tức IS chạy bằng máy tính.

**E-business và E-commerce**
- **E-business** (kinh doanh điện tử) dùng Internet cho mọi hoạt động: quy trình nội bộ, cộng tác, mua bán.
- **E-commerce** (thương mại điện tử) chỉ là phần **mua bán** qua mạng, nằm bên trong e-business.

> 🛒 Shopee bán hàng online là e-commerce. Shopee dùng Slack để nhân viên làm việc với nhau, dùng hệ thống online để làm việc với người bán: phần này thuộc e-business.

### 1.4. ⭐ Các loại hệ thống thông tin
Chia làm 2 nhóm lớn: nhóm **giúp vận hành hằng ngày** và nhóm **giúp quản lý ra quyết định**.

**Nhóm A: Operations Support Systems (hỗ trợ tác nghiệp)**

| Loại | Tên đầy đủ | Làm gì | Ví dụ |
|---|---|---|---|
| **TPS** | Transaction Processing System | Ghi nhận giao dịch | Máy tính tiền ở Circle K, phần mềm kế toán |
| **PCS** | Process Control System | Điều khiển máy móc, quá trình **vật lý** | Cảm biến ở nhà máy lọc dầu tự chỉnh nhiệt độ |
| **ECS** | Enterprise Collaboration System | Giúp nhóm làm việc chung | Email, Zoom, Teams |

⭐ **Hai cách xử lý giao dịch:**
- **Batch** (theo lô): gom lại rồi xử lý một lần. Ví dụ: ngân hàng gom séc cả ngày, xử lý vào ban đêm; công ty tính lương cuối tháng.
- **Online** (trực tuyến, tức thì): xử lý ngay. Ví dụ: rút tiền ATM, quẹt thẻ thanh toán.

**Nhóm B: Management Support Systems (hỗ trợ quản lý)**

| Loại | Tên đầy đủ | Làm gì | Ví dụ |
|---|---|---|---|
| **MIS** | Management Information System | **Báo cáo định sẵn**, định kỳ cho quản lý | Báo cáo doanh số mỗi sáng gửi trưởng cửa hàng |
| **DSS** | Decision Support System | Cho phép **hỏi – đáp, thử kịch bản** | "Nếu chuyển 30% ngân sách quảng cáo sang TikTok thì doanh thu ra sao?" |
| **EIS** | Executive Information System | Thông tin **then chốt** cho lãnh đạo cấp cao | Màn hình của CEO xem đối thủ đang làm gì |

**Nhóm C: Loại khác**
- **Expert System** (hệ chuyên gia): khuyên như một chuyên gia. Ví dụ: hệ thống tư vấn có nên duyệt khoản vay không.
- **KMS** (Knowledge Management System): lưu và chia sẻ kinh nghiệm, tri thức. Ví dụ: trang intranet công ty chứa "best practices".

**Phân loại theo phạm vi:**
- **Functional** (theo chức năng): phục vụ một phòng ban, như phần mềm kế toán.
- **Strategic** (chiến lược): tạo **lợi thế cạnh tranh**. Ví dụ: tính năng theo dõi đơn hàng realtime của Giao Hàng Nhanh giúp hút khách.
- **Cross-functional** (liên chức năng): phục vụ nhiều phòng ban cùng lúc, như ERP.

### 1.5. ⭐ Đo thành công của IS: Efficiency và Effectiveness

| | Efficiency (hiệu suất) | Effectiveness (hiệu quả) |
|---|---|---|
| Câu hỏi | Có **làm đúng cách** không? | Có **làm đúng việc** không? |
| Đo bằng | Tiết kiệm chi phí, thời gian, tài nguyên | Hỗ trợ chiến lược, tăng giá trị cho khách |
| Ví dụ | Máy tính tiền mới in bill nhanh gấp đôi | App mới giúp khách đặt trước, quán tăng 20% doanh thu |

---

## Bài 2. Bốn hệ thống "xuyên phòng ban": CRM, ERP, SCM, ECS

**Cross-functional enterprise system** (hệ thống liên chức năng) phá bỏ "bức tường" giữa các phòng ban để dữ liệu chạy thông suốt.

> 🏢 **Vì sao cần:** nếu phòng Bán hàng dùng Excel, phòng Kho dùng sổ tay, phòng Kế toán dùng MISA, thì khách đặt 100 thùng hàng mà không ai biết kho còn hàng không. Hệ thống liên chức năng nối các phòng lại.

### ⭐ Phân biệt nhanh 4 hệ thống
Hãy tưởng tượng **Vinamilk**:

| Hệ thống | Tên đầy đủ | Nhìn về đâu | Ví dụ ở Vinamilk |
|---|---|---|---|
| **CRM** | Customer Relationship Management | **Khách hàng** (bên ngoài, phía trước) | Lưu thông tin đại lý, chăm sóc khách, chạy khuyến mãi |
| **ERP** | Enterprise Resource Planning | **Bên trong** công ty | Sản xuất, kho, kế toán, nhân sự dùng chung một hệ thống |
| **SCM** | Supply Chain Management | **Đối tác** (nhà cung cấp → nhà phân phối) | Phối hợp với trang trại bò sữa, nhà cung cấp bao bì, nhà vận chuyển |
| **ECS** | Enterprise Collaboration System | **Nhân viên với nhau** | Teams, email nội bộ |

⚠️ SCM là hệ thống **interenterprise** (**liên doanh nghiệp**, vượt ra ngoài công ty). ERP chỉ lo **nội bộ**.

### 2.1. CRM: Customer Relationship Management
**Một câu:** dùng công nghệ để quản lý mọi thứ liên quan tới khách hàng, gồm **bán hàng, marketing và chăm sóc khách hàng**, rồi nối các quy trình đó với phần còn lại của công ty.

⭐ **5 nhóm chức năng CRM** (lấy ví dụ một showroom điện thoại):

| Nhóm | Làm gì | Ví dụ |
|---|---|---|
| **Contact & Account Management** | Ghi lại mọi lần liên hệ với khách và khách tiềm năng | Lưu: chị Lan gọi hỏi iPhone ngày 3/12, hẹn ghé xem ngày 10/12 |
| **Sales** | Công cụ cho nhân viên bán hàng | Gợi ý mua kèm, mua nâng cấp (xem bên dưới) |
| **Marketing & Fulfillment** | Chạy chiến dịch marketing, **lọc khách tiềm năng** (qualifying leads) | Gửi SMS khuyến mãi cho khách từng hỏi về iPhone |
| **Customer Service & Support** | Chăm sóc, hỗ trợ khách | **Call center** chuyển cuộc gọi tới đúng nhân viên; **Help desk** gợi ý cách sửa lỗi |
| **Retention & Loyalty** | Giữ chân, thưởng khách trung thành | Thẻ thành viên, tích điểm; dùng **data mining** tìm khách VIP |

⭐⚠️ **Cross-selling và Up-selling** (rất hay hỏi):
- **Cross-selling** (bán **chéo**): mời mua thêm **món liên quan**. Mua điện thoại thì mời mua ốp lưng, tai nghe. Ở McDonald's: "Anh có muốn thêm khoai tây chiên không?"
- **Up-selling** (bán **nâng cấp**): mời mua **bản tốt hơn, đắt hơn**. Khách hỏi iPhone 16 thì giới thiệu iPhone 16 Pro. Ở Highlands: "Anh lấy size L nhé?"

**CRM giúp gì:** tìm đúng khách tốt nhất; cá nhân hoá ngay lập tức; biết khách liên hệ lúc nào; khách được phục vụ nhất quán ở mọi kênh.

⭐ **Vì sao CRM thất bại:** chuẩn bị kém; **mua phần mềm về rồi mong nó tự giải quyết vấn đề, mà không thay đổi quy trình làm việc trước**; người liên quan không tham gia.

### 2.2. ERP: Enterprise Resource Planning
**Một câu:** một **bộ phần mềm gồm nhiều module gắn liền nhau** (kế toán, kho, sản xuất, nhân sự, bán hàng…) cùng dùng **một cơ sở dữ liệu**, phục vụ các quy trình **nội bộ**.

> 📦 **Ví dụ:** nhân viên bán hàng nhập đơn 100 thùng sữa → module Kho tự trừ tồn → module Sản xuất biết cần sản xuất thêm → module Kế toán tự ghi công nợ. Không ai phải nhập lại.

⭐ **4 lợi ích của ERP:**
- **Quality & efficiency**: nhanh, ít sai.
- **Decreased costs**: giảm chi phí.
- **Decision support**: số liệu tức thời để ra quyết định.
- **Enterprise agility**: công ty linh hoạt, phản ứng nhanh.

⭐ **Vì sao ERP thất bại:**
- Coi nhẹ độ phức tạp.
- Không cho nhân viên bị ảnh hưởng tham gia.
- **Làm quá nhiều, quá nhanh.**
- Đào tạo không đủ.
- Chuyển dữ liệu cũ và test chưa kỹ.
- Phụ thuộc quá nhiều vào nhà cung cấp hoặc tư vấn.

### 2.3. SCM: Supply Chain Management
**Một câu:** quản lý cả **chuỗi** đưa sản phẩm từ nguyên liệu tới tay khách, gồm nhà cung cấp → nhà máy → kho → nhà phân phối → cửa hàng → khách.

> 🥛 Chuỗi của Vinamilk: trang trại bò → nhà máy → kho trung tâm → đại lý → Bách Hoá Xanh → người mua.

- **Mục tiêu:** chuỗi **nhanh, hiệu quả, chi phí thấp**.
- **Vấn đề hay gặp:**
  - **Dự báo nhu cầu sai hoặc quá lạc quan** (dự đoán Tết bán 1 triệu hộp, thực tế chỉ bán 600 nghìn).
  - Dữ liệu tồn kho sai.
  - Các bên không phối hợp.
  - Phần mềm SCM còn non trẻ.

### 2.4. ECS: Enterprise Collaboration System
⭐ **3C:**
- **Communicate** (trao đổi thông tin): chat, email.
- **Coordinate** (phối hợp công việc, tài nguyên): lịch họp chung, chia việc trên Trello.
- **Collaborate** (cùng làm chung một sản phẩm): cùng sửa một Google Doc.

---

## Bài 3. DSS: Decision Support System (Hệ hỗ trợ ra quyết định)

### 3.1. Ra quyết định
**Decision-making** là dựa trên thông tin tốt nhất đang có để chọn hướng đi phù hợp nhất.

⭐ **3 cấp quản lý** (ví dụ chuỗi The Coffee House):

| Cấp | Ai | Quyết định kiểu gì | Ví dụ |
|---|---|---|---|
| **Strategic** (chiến lược) | CEO, ban giám đốc | Mục tiêu, chiến lược dài hạn | Có mở rộng ra Campuchia không? |
| **Tactical** (chiến thuật) | Quản lý cấp trung | Chính sách, thủ tục cho từng bộ phận | Quy định khuyến mãi quý tới |
| **Operational** (tác nghiệp) | Quản lý cửa hàng, tổ trưởng | Kế hoạch **ngắn hạn** | Xếp ca nhân viên tuần sau, lịch sản xuất tuần |

⭐ **3 kiểu quyết định theo mức độ "có công thức sẵn hay không":**

| Kiểu | Nghĩa | Ví dụ |
|---|---|---|
| **Structured** (có cấu trúc) | **Có quy trình sẵn**, làm theo là ra | Tồn kho < 20 thì đặt thêm hàng |
| **Semi-structured** (bán cấu trúc) | Có quy trình **một phần**, còn lại cần người phán đoán | Nên giảm giá bao nhiêu % để xả hàng? |
| **Unstructured** (phi cấu trúc) | **Không có công thức**, phải dựa vào kinh nghiệm, trực giác | Có nên ra mắt dòng sản phẩm hoàn toàn mới? |

⭐ **DSS chủ yếu phục vụ quyết định bán cấu trúc (semi-structured).**

### 3.2. ⭐ Thông tin tốt phải có 3 chiều
Mẹo nhớ: **Time – Content – Form** = **Khi nào – Cái gì – Trông ra sao**.

| Chiều | Hỏi | Thuộc tính |
|---|---|---|
| **Time** (thời gian) | Có đúng lúc không? | **Timeliness** (có khi cần), **Currency** (mới, cập nhật), **Frequency** (tần suất), **Time period** (khoảng thời gian) |
| **Content** (nội dung) | Có đúng, đủ không? | **Accuracy** (chính xác), **Relevance** (liên quan, hữu ích), **Completeness** (đầy đủ), **Conciseness** (súc tích), **Scope** (phạm vi), Performance |
| **Form** (hình thức) | Có dễ đọc không? | **Clarity** (rõ ràng), **Detail** (độ chi tiết), **Order** (thứ tự), **Presentation** (trình bày), **Media** (phương tiện) |

⚠️ **"Currency" ở đây là "độ mới"**, không phải tiền tệ, và nó thuộc chiều **Time**.

**Quy trình ra quyết định** (mô hình Simon; slide chỉ có hình):
1. **Intelligence**: phát hiện vấn đề. Doanh thu tháng này giảm.
2. **Design**: nghĩ ra các phương án. Giảm giá? Chạy quảng cáo? Ra món mới?
3. **Choice**: chọn một phương án. Chạy quảng cáo.
4. **Implementation**: thực hiện.

### 3.3. ⭐ MIS và DSS: khác nhau chỗ nào?
Ví dụ dễ nhớ:
- **MIS** giống **tờ báo cáo in sẵn mỗi sáng**: "Hôm qua bán được 500 ly". Bạn chỉ đọc, không hỏi thêm được.
- **DSS** giống **bảng tính bạn tự nghịch được**: "Nếu tăng giá 5k/ly và lượng bán giảm 10% thì lời hay lỗ?"

| | MIS | DSS |
|---|---|---|
| Cung cấp | Tình hình hoạt động | Công cụ phân tích một vấn đề cụ thể |
| Cách dùng | Báo cáo định kỳ, ngoại lệ, đẩy tới | **Tương tác**, hỏi đáp |
| Định dạng | **Cố định, định sẵn** | **Ad hoc**, tuỳ biến linh hoạt |
| Cách tạo thông tin | Trích xuất, tổng hợp dữ liệu | **Mô hình phân tích** |
| Loại quyết định | Có cấu trúc | Bán cấu trúc |

DSS dựa vào 3 thứ: **mô hình phân tích**, **cơ sở dữ liệu chuyên biệt**, và **phán đoán của chính người ra quyết định**.

**KMS** (Knowledge Management System) lưu và chia sẻ tri thức.
- **KBIS** (Knowledge-Based IS) = **một IS bình thường + knowledge base** (kho tri thức).

### 3.4. ⭐ 5 loại DSS
Mẹo nhớ: hỏi **"nó dựa chủ yếu vào cái gì?"**

| Loại | Dựa vào | Ví dụ công cụ | Ví dụ dùng |
|---|---|---|---|
| **Communication-driven** | Giao tiếp, họp nhóm | Teams, Slack | Cả team họp online để chốt kế hoạch |
| **Data-driven** | Lượng lớn **dữ liệu có cấu trúc** (bảng số) | Power BI, Tableau | Xem dashboard doanh thu theo vùng |
| **Document-driven** | **Tài liệu phi cấu trúc** (văn bản, file) | SharePoint, Google Drive | Tìm lại hợp đồng, biên bản cũ để quyết định |
| **Knowledge-driven** | **Tri thức chuyên gia** | IBM Watson, hệ chuyên gia | Hệ thống tư vấn chẩn đoán bệnh |
| **Model-driven** | **Mô hình toán**, thống kê, tối ưu, mô phỏng | Excel, R, Python | Tính phương án nhập hàng tối ưu |

**Data-driven DSS** phân tích dữ liệu lịch sử, thời gian thực và dữ liệu bên ngoài, dùng **Data Warehouse, OLAP, công cụ BI**. ⭐ **BI chính là một data-driven DSS.**

**Model-driven DSS:** "mô hình" là trái tim. Chọn kỹ thuật theo bài toán:

| Bài toán | Kỹ thuật |
|---|---|
| Ít phương án, chọn cái tốt nhất | Decision table, decision tree, AHP |
| Nhiều phương án, cải tiến từng bước | Linear programming (quy hoạch tuyến tính) |
| Tìm lời giải "đủ tốt" bằng **thử nghiệm** | **Simulation** (mô phỏng) |
| Tìm lời giải "đủ tốt" bằng **luật kinh nghiệm** | **Heuristics** |
| Dự đoán tương lai | Forecasting (dự báo), Markov |

- **Predictive analytics** (phân tích dự đoán): "chuyện gì **có thể** xảy ra?"
- **Prescriptive analytics** (phân tích đề xuất): "**nên làm gì**?"

⭐ **3 công cụ Excel, phân biệt bằng câu hỏi:**

| Công cụ | Câu hỏi | Ví dụ |
|---|---|---|
| **What-if / Data Table** | "**Nếu** đổi đầu vào **thì** kết quả ra sao?" | Nếu giá 30k thay vì 25k thì lợi nhuận bao nhiêu? |
| **Goal Seek** | "Muốn đạt **mục tiêu** thì đầu vào phải là bao nhiêu?" (đi ngược) | Muốn lời 50 triệu/tháng thì phải bán bao nhiêu ly? |
| **Solver** | Tối ưu khi có nhiều ràng buộc | Chia ngân sách quảng cáo thế nào để lời nhiều nhất? |

### 3.5. Tri thức và Hệ chuyên gia
**Knowledge** (tri thức) là thông tin đã **có ngữ cảnh và dùng để hành động được**: "information in action".

⭐ **Hai loại tri thức:**
- **Explicit** (hiện, tường minh): **viết ra được, dạy được**. Ví dụ: công thức pha trà sữa in trên giấy, sổ tay quy trình, phần mềm.
- **Tacit** (ẩn, ngầm): **nằm trong đầu, khó viết ra**. Ví dụ: "cảm giác tay" của bartender lâu năm, kỹ năng lập trình của một người.

**Expert System (ES)** là phần mềm **đóng vai chuyên gia** để tư vấn cho người không phải chuyên gia. Chỉ giỏi trong **một lĩnh vực hẹp**.

> 🩺 **Ví dụ:** ứng dụng hỏi triệu chứng rồi gợi ý có thể bị bệnh gì. Nó rất giỏi đúng một mảng, không trả lời chuyện ngoài lề được.

⭐ **Cấu tạo ES:**
- **Knowledge acquisition**: lấy tri thức từ chuyên gia.
- **Knowledge representation**: viết tri thức thành luật **IF – THEN**. Ví dụ: NẾU sốt + ho + mất vị giác THÌ nghi COVID.
- **Knowledge base** (kho tri thức): gồm **facts** (sự thật) và **heuristics** (mẹo, luật kinh nghiệm, "rules of thumb").
- **Inference engine** (bộ suy diễn): "bộ não" chạy các luật để đưa ra kết luận.

| ✅ Ưu | ❌ Nhược |
|---|---|
| Nhanh, nhất quán hơn người | Phạm vi hẹp |
| Gộp kiến thức của nhiều chuyên gia | **Không tự học được** |
| Không mệt, không stress | Khó bảo trì |
| Giữ lại tri thức khi chuyên gia nghỉ việc | Tốn chi phí phát triển |

**"Expert"** (chuyên gia) phải giải quyết vấn đề **tốt hơn hẳn người bình thường**.

**Intelligent agent** (tác tử thông minh) là "trợ lý phần mềm" (bot) tự làm việc thay người dùng.
- **Chatbot** gồm: người dùng, máy (AI, avatar), knowledge base, giao diện, và **NLP** (Natural Language Processing). NLP là phần giúp máy **hiểu** người nói gì.

**Thành phần của DSS** (mô hình chuẩn): quản lý dữ liệu + quản lý mô hình + giao diện người dùng, có thể thêm quản lý tri thức.

---

## Bài 4. BI: Business Intelligence (Trí tuệ kinh doanh)

### 4.1. BI là gì? Hiểu bằng ví dụ trước
> 🏪 **Tình huống:** chuỗi siêu thị mini có 50 cửa hàng. Giám đốc hỏi: "Tết năm sau nên nhập bao nhiêu thùng bánh kẹo?"
> Để trả lời, cần **doanh số Tết 3 năm trước** (nằm ở phần mềm bán hàng cũ), **kế hoạch khuyến mãi** (ở phòng marketing), **đơn đặt trước** (ở ERP), **xu hướng trên mạng xã hội** (dữ liệu bên ngoài).
> Không có hệ thống nào chứa đủ hết. **Gom tất cả về một chỗ rồi phân tích để ra quyết định: đó chính là BI.**

⭐ **Định nghĩa:**
- BI là tập hợp **ứng dụng, công nghệ và quy trình** để **thu thập, lưu trữ, truy cập và phân tích dữ liệu**, giúp người làm kinh doanh ra quyết định tốt hơn (Watson).
- BI là một **data-driven DSS** (Negash & Gray).
- Mục đích (Vercellis): trao cho **knowledge workers** (người làm việc bằng tri thức) công cụ để ra quyết định **hiệu quả và kịp thời**.

**Data → Information → Knowledge**, ví dụ nấu súp:

| Bậc | Ví dụ nấu súp | Trong BI |
|---|---|---|
| **Data** | Rau, thịt, gia vị nằm lộn xộn trên bàn | Dữ liệu thô từ nhiều hệ thống |
| **Information** | Đã rửa, cắt, nấu thành nồi súp | Dữ liệu đã qua **ETL**, sạch, có tổ chức |
| **Knowledge** | Múc súp ra bát và ăn | Người dùng đọc báo cáo, hiểu và ra quyết định |

Rồi có thể đi tiếp lên **Wisdom** (sự khôn ngoan).

**Vấn đề BI giải quyết:** "**quá nhiều dữ liệu, quá ít thông tin**".

### 4.2. Vì sao cần Data Warehouse (kho dữ liệu)?
- **Vấn đề 1: dữ liệu không đồng nhất.** Mỗi hệ thống một kiểu: chỗ ghi "Nam/Nữ", chỗ ghi "M/F"; cùng một khách mà ở quầy lưu bằng số điện thoại, ở web lưu bằng email.
- **Vấn đề 2: phân mảnh dọc ("vertical stove pipes" – như các ống khói riêng lẻ).** Mỗi phòng ban một hệ thống, không nói chuyện với nhau.

⭐ **Hai cách gom dữ liệu:**

| | Query-driven ("lười", hỏi khi cần) | Warehousing (kho dữ liệu) |
|---|---|---|
| Cách làm | Khi có câu hỏi mới chạy đi hỏi từng hệ thống | **Gom và làm sạch trước**, cất sẵn vào kho |
| Ví dụ | Mỗi lần nấu mới chạy ra chợ mua từng món | Đi chợ một lần, sơ chế sẵn, cất tủ lạnh |
| Nhược điểm | Chậm; nguồn có thể sập; tích hợp phức tạp; tốn kém nếu hỏi thường xuyên; **giành tài nguyên với hệ thống nguồn** | Tốn công xây kho ban đầu |

⭐ **Hai định nghĩa Data Warehouse kinh điển:**

- **Inmon:** DW là tập dữ liệu có 4 đặc điểm.

| Đặc điểm | Nghĩa | Ví dụ |
|---|---|---|
| **Subject-oriented** | Tổ chức theo **chủ đề** (khách hàng, sản phẩm, doanh thu), không theo ứng dụng | Có khu "Khách hàng" gom từ mọi hệ thống |
| **Integrated** | **Tích hợp**, thống nhất định dạng từ nhiều nguồn | "M/F" và "Nam/Nữ" đều chuẩn hoá thành một kiểu |
| **Time-variant** | **Gắn thời gian**, giữ lịch sử | Biết khách An là hạng Bạc tới 30/6, từ 1/7 là hạng Vàng |
| **Nonvolatile** | **Không bị sửa, xoá** tuỳ tiện; chỉ nạp thêm | Dữ liệu năm 2022 vẫn nằm nguyên |

- **Kimball:** DW là hệ thống **trích xuất, làm sạch, chuẩn hoá, phân phối** dữ liệu vào một **kho dạng chiều (dimensional)** để truy vấn và phân tích.

**Hai kiến trúc nổi tiếng:** Inmon (CIF – Corporate Information Factory) và Kimball (enterprise data bus).

**Lược đồ của kho:**
- **Star schema** (hình sao): một bảng sự kiện (fact) ở giữa, các bảng chiều (dimension) xung quanh.
- **Snowflake schema** (bông tuyết): star schema nhưng các bảng chiều được tách nhỏ thêm.
- Hoặc chuẩn hoá 3NF.

**Tiến hoá:** DSS → EIS → BI.

### 4.3. ⭐ OLTP và BI: hai thế giới khác nhau
- **OLTP** (Online Transaction Processing) là hệ thống chạy công việc hằng ngày. Ví dụ: máy tính tiền ghi từng đơn hàng.
- **BI** dùng để nhìn lại, phân tích, dự báo.

> 🏪 Máy tính tiền (OLTP) trả lời: "Đơn hàng #1234 bao nhiêu tiền?"
> BI trả lời: "So với Tết năm ngoái, miền Nam bán bánh kẹo tăng hay giảm, vì sao?"

| | OLTP (tác nghiệp) | BI (kho dữ liệu + phân tích) |
|---|---|---|
| Để làm gì | **Vận hành**: bán, thu, đặt | **Hiểu, dự báo, ra quyết định** |
| Ai dùng | Thu ngân, nhân viên (rất đông) | Nhà phân tích, quản lý, lãnh đạo |
| Thao tác | Thêm, sửa, xoá từng dòng nhỏ | **Đọc** hàng triệu dòng, tổng hợp |
| Thiết kế | **Chuẩn hoá 3NF** | **Star schema, cube** |
| Phạm vi | Một ứng dụng | Nhiều nguồn, nhiều năm |

⚠️ Hai loại này **bổ sung cho nhau, không thay thế nhau**. OLTP chính là nguồn dữ liệu đổ vào BI.

⭐ **Operational data và Decision support data** khác nhau ở **3 điểm chính:**
1. **Time span** (khoảng thời gian): hiện tại ↔ lịch sử nhiều năm.
2. **Granularity** (độ chi tiết): từng giao dịch ↔ số tổng hợp.
3. **Dimensionality** (số chiều): một chiều ↔ nhiều chiều (theo thời gian × vùng × sản phẩm…).

| | Operational | Decision support |
|---|---|---|
| Dữ liệu | Hiện tại, real-time | Lịch sử, ảnh chụp theo tuần/tháng/năm |
| Độ chi tiết | **Atomic** (từng dòng) | **Tổng hợp** |
| Mô hình | Chuẩn hoá cao | Không chuẩn hoá, đa chiều |
| Chủ yếu làm | **Cập nhật** | **Truy vấn** |
| Quan trọng nhất | Tốc độ cập nhật | Tốc độ đọc |
| Dung lượng | Hàng trăm GB | TB đến PB |

### 4.4. ⭐ Sáu tình huống: OLTP gặp khó thì BI xử lý thế nào?

| Tình huống | BI giải bằng |
|---|---|
| Khách lên hạng thẻ ngày 1/7, báo cáo doanh thu tháng 6 theo hạng bị sai | **SCD** (Slowly Changing Dimension), kho **time-variant** giữ lịch sử |
| Cùng một khách: quầy lưu SĐT, web lưu email, app lưu mã thành viên | **ETL** gộp về một mã khách duy nhất |
| Báo cáo nặng chạy giờ cao điểm làm quầy thu ngân đứng hình | Chạy báo cáo trên **kho riêng** |
| Đổi phần mềm bán hàng 3 lần, dữ liệu cũ nằm rải rác | ETL gom về; kho **nonvolatile** giữ lâu dài |
| Phòng Kinh doanh báo 52 tỷ, phòng Tài chính báo 45 tỷ | **Metadata** định nghĩa chỉ số thống nhất → "**single version of the truth**" (một phiên bản sự thật) |
| "Vì sao miền Nam giảm 18%?" | **OLAP drill-down** tự đào sâu |

⭐ **Các thao tác OLAP** (tưởng tượng một khối Rubik dữ liệu với 3 chiều Thời gian × Vùng × Sản phẩm):
- **Drill-down** (khoan sâu): Miền Nam → TP.HCM → Cửa hàng Quận 1.
- **Slice** (cắt lát): chỉ xem **một** giá trị của một chiều, ví dụ chỉ Miền Nam.
- **Dice** (cắt khối): lọc theo **nhiều** chiều, ví dụ Miền Nam + Quý 4 + Bánh kẹo.

**Đưa dữ liệu mới vào kho bằng cách nào?**
- **Batch** (theo lô): nạp định kỳ, trễ vài giờ đến một ngày. Dùng cho doanh thu tháng, so cùng kỳ.
- **Streaming** (liên tục): trễ vài giây. Dùng cho **phát hiện gian lận lúc quẹt thẻ**, cảnh báo sắp hết hàng.

⭐ **4 mức phân tích** (từ dễ tới khó):

| Mức | Câu hỏi | Ví dụ |
|---|---|---|
| **Descriptive** (mô tả) | Chuyện gì đã xảy ra? | Tháng 9 doanh thu 10 tỷ |
| **Diagnostic** (chẩn đoán) | Vì sao? | Vì cửa hàng Q1 đóng cửa sửa chữa |
| **Predictive** (dự đoán) | Chuyện gì sẽ xảy ra? | Tết tới sẽ bán khoảng 8.000 thùng |
| **Prescriptive** (đề xuất) | Nên làm gì? | Nên nhập 8.500 thùng, chuyển bớt hàng từ kho A sang B |

### 4.5. ⭐ Cấu tạo của BI

**4 thành phần chính** (nhìn vào một dashboard là thấy đủ cả 4):

| Thành phần | Là gì | Trên dashboard |
|---|---|---|
| **Data Warehouse** | Kho chứa dữ liệu đã tích hợp | "Số liệu cập nhật lúc 2:00 sáng" |
| **Business Analytics** | Các phép phân tích | Nút lọc theo miền, so sánh tháng 9 với tháng 8 |
| **BPM** (Business Performance Management) | **So thực tế với mục tiêu, KPI**, cảnh báo | "Đạt 85% KPI", ô đỏ khi vượt ngưỡng |
| **User Interface** | Giao diện | Chính màn hình, nút bấm, màu sắc |

**4 nhóm dịch vụ BI** (theo dòng chảy dữ liệu):
1. **Integration** (tích hợp): ETL.
2. **Data Management** (quản lý dữ liệu): DW, data mart, OLAP cube.
3. **Reporting & Analytical** (báo cáo, phân tích): dashboard, truy vấn ad-hoc, data mining, dự báo.
4. **Information Delivery** (phân phối): web portal, gửi báo cáo định kỳ.

**4 lớp kiến trúc BI** (như xây nhà):

| Lớp | Giống khi xây nhà | Nội dung |
|---|---|---|
| **Information architecture** | Gia chủ cần gì | **What, Who, Where, Why**: cần số gì, ai xem, lấy ở đâu, để làm gì |
| **Data architecture** | Bản vẽ đường điện nước | Dữ liệu đi từ nguồn đến người dùng thế nào; nền tảng cho data governance |
| **Technical architecture** | Kết cấu các tầng | 4 tầng: Data sources → Data warehousing → Information access & data integration → BI & analytics |
| **Product architecture** | Chọn thương hiệu gạch, sơn | Chọn SSIS, Snowflake, Power BI… |

⚠️ **Chọn công cụ (product) sau cùng.** Đừng mua Power BI trước rồi mới nghĩ cần báo cáo gì.

**Ai dùng BI:** IT developers, analysts, information workers, managers & executives, nhân viên tuyến đầu, kể cả nhà cung cấp, khách hàng, cơ quan quản lý.

⭐ **BI tạo giá trị cho 3 nhóm quy trình (Williams, 2004):**
- **Management**: lập kế hoạch, ngân sách, theo dõi hiệu quả.
- **Revenue generating** (tạo doanh thu): phân khúc khách hàng, chiến dịch marketing, bán hàng.
- **Resource consumption** (tiêu tốn nguồn lực): sản xuất, mua hàng, chuỗi cung ứng.

**Lợi ích của BI:** mục tiêu chính là **ra quyết định tốt hơn**. Ngoài ra có kiến trúc tích hợp, giao diện chung, **kho dữ liệu chung → một phiên bản số liệu duy nhất**, tổ chức hoạt động tốt hơn.

⚠️ Các lợi ích này **không có ngay**: cần nhiều tiền, người và thời gian.

**Thách thức:** chi phí cao, phức tạp, mất thời gian.

> 📉 **Bài học:** siêu thị làm dashboard tồn kho, nhưng mã sản phẩm ở máy bán hàng và ở ERP không khớp. Dashboard báo "hết hàng" trong khi kho còn, nên quản lý không tin dashboard nữa.
> **Chất lượng và quản trị dữ liệu mới quyết định BI có được tin hay không**, không phải công cụ xịn.

**Một số ứng dụng BI:**
- **Dashboard**: một màn hình tóm tắt nhanh bằng đồng hồ, biểu đồ, màu sắc.
- **Reporting**: báo cáo in ấn chuẩn.
- **Data mining**, gồm 4 bước: đặt mục tiêu → chuẩn bị dữ liệu → xây mô hình → triển khai và bảo trì.

**BI và các "người họ hàng":**

| | Thời kỳ | Câu hỏi điển hình |
|---|---|---|
| DSS | 1960s–80s | Nên đặt bao nhiêu hàng theo mô hình tồn kho? |
| **BI** | 1990s–nay | Doanh thu theo vùng, so cùng kỳ, đạt bao nhiêu % KPI? |
| Data Analytics | 2000s–nay | Yếu tố nào làm doanh thu miền Nam giảm? |
| Data Science | 2010s–nay | Khách nào sắp bỏ đi? Tuần sau bán bao nhiêu? |
| Big Data | 2010s–nay | Phân tích hàng tỷ dòng log, camera (5V: Volume, Velocity, Variety…) |

⚠️ Recommender system **không phải là BI**. Nó là một ứng dụng BI nâng cao, mạnh về predictive và prescriptive.

---

## Bài 5. Recommender System (Hệ thống gợi ý)

### 5.1. Là gì và để làm gì?
**Recommender System (RS)** là phần mềm **gợi ý** thứ bạn có thể thích: phim trên Netflix, sản phẩm trên Shopee, nhạc trên Spotify, video trên TikTok.

⭐ **Lý do chính:** **giúp người dùng chọn được giữa một kho nội dung khổng lồ.** Netflix có hàng chục nghìn phim; bạn không thể xem hết danh sách.
⚠️ RS **không tạo nội dung mới** và cũng **không dùng để phân loại dữ liệu**.

⭐ **Search và Recommendation:**

| | Search (tìm kiếm) = **Pull** (kéo) | Recommendation (gợi ý) = **Push** (đẩy) |
|---|---|---|
| Người dùng | **Biết** mình muốn gì | **Chưa biết**, muốn khám phá |
| Đầu vào | Câu truy vấn | Hành vi, hồ sơ, ngữ cảnh |
| Ví dụ | Gõ "phim Christopher Nolan" | Trang chủ Netflix tự hiện phim |

**4 nguyên liệu của RS:**
- **Users**: người dùng và sở thích.
- **Items**: phim, sản phẩm và thuộc tính của chúng.
- **Interactions**: dấu vết hành vi như chấm sao, xem, mua.
- **Context**: thời gian, địa điểm, thiết bị (tối thứ Bảy, xem trên TV).

⭐ **Hai loại phản hồi:**

| | Explicit (rõ ràng) | Implicit (ngầm) |
|---|---|---|
| Là gì | Người dùng **tự nói** | Hệ thống **tự suy** từ hành vi |
| Ví dụ | Chấm 5 sao, bấm like | Click, thời gian xem, đã mua |
| Ưu và nhược | **Chính xác nhưng hiếm** (ít ai chấm sao) | **Nhiều nhưng nhiễu** |

⚠️ Với implicit, **ô trống chưa chắc là "không thích"**; có thể chỉ là **chưa xem**.

**RS dự đoán cái gì?**
- **Rating prediction**: An sẽ chấm phim này mấy sao?
- **Top-K**: 10 phim nào nên hiện trên trang chủ của An?
- **Next-item**: xem xong tập này, An sẽ xem gì tiếp?

### 5.2. ⭐ Các phương pháp gợi ý

**A. Non-personalized (không cá nhân hoá):** ai cũng thấy giống nhau.

| Kiểu | Ví dụ |
|---|---|
| **Popularity-based** (theo độ phổ biến) | Mục "Top 10 phim hot hôm nay"; **hợp với người dùng mới** chưa có lịch sử |
| **Demographics-based** (theo nhân khẩu) | Gợi ý theo tuổi, giới tính, vùng |
| **Association rules** (luật kết hợp) | "Khách mua tã cũng hay mua bia" |
| **Temporal** (theo thời gian, mùa) | Gần Tết thì gợi ý bánh mứt |

**B. Personalized (cá nhân hoá):** mỗi người thấy một kiểu.

**① Content-based (dựa trên nội dung)**
**Ý tưởng:** "Bạn thích phim A, phim B **giống** A, vậy gợi ý B."

> 🎬 An đã thích Avengers, Inception, Interstellar (đều là khoa học viễn tưởng, hành động). Hệ thống thấy phim **Dune 2** cũng là khoa học viễn tưởng, hành động, nên gợi ý cho An, **dù chưa ai xem Dune 2**.

- ✅ Cá nhân hoá; **không bị item cold-start** (phim mới chưa ai xem vẫn gợi ý được, vì chỉ cần biết thể loại).
- ❌ **Kém đa dạng**: toàn gợi ý phim na ná nhau, xem mãi một kiểu. ❌ Phụ thuộc vào việc mô tả đặc trưng của item.

**② Collaborative Filtering – CF (lọc cộng tác)**
**Ý tưởng:** "**Người giống bạn** thích gì thì bạn cũng sẽ thích cái đó." Nguyên văn: *người có sở thích giống nhau trong quá khứ sẽ thích giống nhau trong tương lai.*

> 🎬 Bình chấm phim gần giống An nhất. Bình rất thích **Parasite** (phim tâm lý, không phải khoa học viễn tưởng), An chưa xem, nên gợi ý Parasite cho An.
> Đây là gợi ý **bất ngờ mà hay (serendipity)**, điều content-based không làm được.

- Có 2 kiểu: **User-based** (tìm **người** giống mình) và **Item-based** (tìm **món** hay được thích cùng nhau; Amazon dùng kiểu này).
- ✅ Gợi ý được thứ mới lạ, bất ngờ.
- ❌ Bị **sparsity** (dữ liệu thưa), **cold-start** (người dùng mới, phim mới chưa có ai chấm thì không có gì để so), **khó mở rộng**.

**③ Context-aware (theo ngữ cảnh)**
"Đúng gợi ý, đúng lúc." Ví dụ: Google Maps gợi ý quán ăn **gần đây, đang mở cửa**; Spotify gợi ý playlist "Workout" hay "Focus".

**④ Hybrid (lai)**
Kết hợp nhiều cách để bù trừ điểm yếu. Ví dụ: **Netflix = CF + content-based.**
- **Weighted hybrid**: cộng điểm các phương pháp theo trọng số.
- **Switching hybrid**: **đổi** phương pháp tuỳ tình huống (người dùng mới thì dùng popularity, người dùng cũ thì dùng CF).

### 5.3. Khó khăn và cách khắc phục
⭐ **Thách thức chính:**
- **Cold start**: người dùng mới hoặc item mới, chưa có dữ liệu.
- **Data sparsity**: ma trận người dùng × phim hầu như trống (Netflix chỉ khoảng 1,2% ô có dữ liệu).
- **Scalability**: 100.000 người dùng đã cần khoảng 5 tỷ phép so sánh từng cặp.
- **Privacy**: quyền riêng tư.
- **Bias & diversity**: thiên lệch, thiếu đa dạng.

**Giảm khối lượng tính toán:**
- Giảm chiều bằng **SVD / Matrix Factorization**.
- Tính trước rồi cập nhật định kỳ.
- **Gom cụm** (clustering) rồi chỉ so trong cụm.

**Các kỹ thuật hiện đại** (mỗi bước sửa một điểm yếu của bước trước):

| Thời kỳ | Kỹ thuật | Sửa được gì |
|---|---|---|
| 1990s–2000s | CF dựa trên độ tương đồng | Học từ đám đông |
| 2006–2009 | **Matrix Factorization** | **Sparsity, scalability** |
| 2016+ | Deep learning, **Sequential** (theo chuỗi) | Sở thích thay đổi theo thời gian |
| 2019+ | Knowledge Graph, GNN | Sparsity và **giải thích được** ("vì bạn thích Inception, cũng của Nolan") |
| 2023+ | LLM, generative | Cold-start, hội thoại, giải thích |

- **Matrix Factorization** học các "sở thích ẩn". Ví dụ mỗi phim có độ "viễn tưởng" và độ "cảm xúc", mỗi người dùng có khẩu vị tương ứng; ghép hai thứ lại thì đoán được điểm.
- ⚠️ **Rủi ro của LLM:** gợi ý phim **không có trong kho** (bịa ra). Cách khắc phục: bắt LLM chỉ chọn từ catalog thật.

⭐ **Một RS thực tế chạy qua 3 tầng** (như tuyển dụng):
1. **Candidate generation** (vòng hồ sơ): từ hàng triệu item lọc nhanh còn vài trăm.
2. **Ranking** (phỏng vấn): chấm kỹ, xếp hạng còn vài chục.
3. **Re-ranking** (vòng cuối): điều chỉnh cho đa dạng, mới, đúng luật.

Sau đó hiển thị cho người dùng, rồi người dùng click, xem, và dữ liệu đó quay lại huấn luyện mô hình (feedback loop).

### 5.4. ⭐ Đánh giá RS
- **Offline** (trên dữ liệu có sẵn): chia tập train/test, đo **Precision, Recall, F1, MAE, MSE, NDCG**.
  - **NDCG** thưởng nhiều hơn khi phim đúng nằm **ở vị trí cao** trong danh sách. Phim An thích ở vị trí #1 thì điểm cao hơn khi nó nằm ở #3.
- **Online**: **A/B testing**. Một nửa người dùng dùng mô hình cũ, nửa còn lại dùng mô hình mới, rồi so tỉ lệ click, thời gian xem. **Offline rẻ; online là kết luận cuối cùng.**
- **"Chính xác chưa phải là tất cả"**, cần thêm:
  - **Diversity** (đa dạng): đừng hiện 10 phim viễn tưởng liên tiếp.
  - **Novelty** (mới lạ): thứ người dùng chưa từng nghe.
  - **Coverage** (độ phủ): bao nhiêu phần kho từng được gợi ý.
  - **Serendipity** (bất ngờ thú vị).
- ⚠️ **Popularity bias → filter bubble** (bong bóng lọc): phim hot được gợi ý nhiều → được click nhiều → càng được gợi ý → người dùng chỉ thấy một kiểu nội dung.

---

## Bài 6. Mô hình hoá nghiệp vụ (Business Modeling)

### 6.1. Lịch sử và phương pháp
⭐ **Dòng thời gian:**

| Năm | Mô hình |
|---|---|
| ~1899 | Gantt chart (biểu đồ tiến độ) |
| 1950s | PERT chart |
| **1970s** | **DFD** |
| **Giữa 1990s** | **UML** |
| **2000+** | **BPMN** (chỉ dùng cho quy trình nghiệp vụ) |

**SA/SD** là phương pháp **hướng chức năng**: xem hệ thống như một **hộp đen** rồi chia nhỏ dần.
- **SA** (Structured Analysis – phân tích): biến tài liệu yêu cầu (**SRS**) thành **DFD**, tức hệ thống **làm gì** theo góc nhìn người dùng.
- **SD** (Structured Design – thiết kế): biến các chức năng thành **các module**, vẽ bằng **structure chart**, tức **xây phần mềm** thế nào.

### 6.2. ⭐ DFD: Data Flow Diagram (Sơ đồ luồng dữ liệu)
DFD vẽ **dữ liệu chạy đi đâu, được xử lý ở đâu, lưu ở đâu**. Nó **không** vẽ thứ tự hay điều kiện.

> 📚 **Ví dụ thư viện:** Độc giả đưa *Thẻ + Sách* → **Kiểm tra mượn** → đọc **Quy định** → **Lập phiếu mượn** → ghi vào kho **Phiếu mượn** → trả *Thông báo được mượn* cho Độc giả.

**4 ký hiệu:**

| Thành phần | Là gì | Đặt tên | Ví dụ |
|---|---|---|---|
| **Process** (xử lý) | Một công việc biến đổi dữ liệu | **Động từ + bổ ngữ**, có số thứ tự | 1. Lập hoá đơn; 2. Kiểm tra tồn kho |
| **Data flow** (dòng dữ liệu) | Mũi tên, dữ liệu di chuyển | **Cụm danh từ** | Thông tin đặt hàng |
| **Data store** (kho dữ liệu) | Nơi lưu | **Danh từ** | Hoá đơn, Danh sách khách hàng |
| **External entity / Terminal** (tác nhân ngoài) | Người, tổ chức, hệ thống **bên ngoài** trao đổi dữ liệu với hệ thống | **Danh từ** | Khách hàng, Nhà cung cấp, Ngân hàng |

Có 2 bộ ký hiệu: **Gane & Sarson** và **DeMarco & Yourdon**.

⚠️ **Bẫy hay gặp:**
- Data flow **không thể hiện luồng điều khiển** ("nếu… thì…", "sau đó…").
- Mũi tên **đi vào** kho = **ghi, cập nhật**. Mũi tên **đi ra** khỏi kho = **đọc**.
- Mũi tên 2 đầu chỉ dùng khi vừa đọc vừa cập nhật **cùng một** bảng.
- Tác nhân ngoài **độc lập** với hệ thống: hệ thống không điều khiển được nó.

### 6.3. ⭐ 7 quy tắc phân rã (T1–T7)
"Phân rã" là chẻ một khối lớn thành các khối nhỏ hơn.

| Quy tắc | Làm gì | Ví dụ |
|---|---|---|
| **T1** | 1 process tách thành nhiều process, nối bằng **data flow** | "Bán hàng" thành "Lập hoá đơn" → "Thu tiền" |
| **T2** | 1 process tách thành nhiều process, nối bằng **data store** (hai bước **khác thời điểm**) | "Nhận đơn" → lưu **Đơn hàng** → hôm sau "Giao hàng" đọc ra |
| **T3** | Tách thành các process **không nối nhau** | "Quản lý thư viện" thành "Cho mượn" và "Nhập sách" |
| **T4** | Tách 1 data flow thành nhiều data flow | "Thông tin mượn" thành "Thẻ" + "Mã sách" |
| **T5** | Tinh chỉnh data flow | |
| **T6** | Tách 1 data store thành nhiều store | "Hồ sơ" thành "Độc giả" + "Sách" |
| **T7** | Tạo data store mới sinh ra từ store cũ | |

⭐ **3 chiến lược phân tích:** **Top-down** (trên xuống), **Bottom-up** (dưới lên), **Inside-out** (từ trong ra).

⭐ **Top-down:** từ tổng quát, chẻ dần ra chi tiết.
- Tiêu chí khi chẻ: **tính độc lập**, nghĩa là các mảnh sau khi chẻ **càng ít dính nhau càng tốt**.
- **3 bước:**
  1. Vẽ **context diagram** (sơ đồ ngữ cảnh = **DFD mức 0**): cả hệ thống là **một hình tròn** ở giữa, xung quanh là các tác nhân ngoài và các mũi tên vào/ra.
  2. Áp các quy tắc T1–T7, chẻ nhiều lần.
  3. Kiểm tra, bổ sung data store và data flow còn thiếu.

### 6.4. Thiết kế xử lý (Structured Design)
**Bước 1. Chia hệ thống thành các phần nhỏ dễ quản lý**
- ⭐ **Cohesion** (độ kết dính bên trong) **càng cao càng tốt** và **Coupling** (độ phụ thuộc giữa các phần) **càng lỏng càng tốt**.
- Ví dụ đời thường: mỗi phòng ban nên làm trọn một mảng việc (cohesion cao) và ít phải chạy qua phòng khác xin chữ ký (coupling lỏng).
- Gom nhóm theo:
  - **Thực thể**: mọi xử lý về KHÁCH_HÀNG một nhóm.
  - **Sự kiện giao dịch**: mọi thứ xảy ra khi "khách đặt hàng".
  - **Vai trò người dùng**: mọi việc của thủ thư.

**Bước 2. Xây mô hình thiết kế xử lý**
- Tách việc **thủ công** và việc **tự động**. Ví dụ: "Lập phiếu đặt" do máy làm (tự động); "Bộ phận sản xuất ký xác nhận" do người làm (thủ công).
- Xác định **vai trò** của từng xử lý: tiếp nhận yêu cầu hay xử lý yêu cầu.

**Bước 3. Xây kiến trúc phần mềm**
- Vẽ **structure chart**: module "sếp" ("Boss") gọi các module con.
- **Module** = một đơn vị chức năng: hàm, class, form, menu…
- Chỉ dựa trên phần **tự động**. Vẽ sơ đồ tổng quát trước, chi tiết sau.

**Thiết kế 1 lớp và 3 lớp** (ví dụ chức năng Mượn sách):
- **1 lớp**: một Class Form làm hết, từ nhập thẻ, kiểm tra đến đọc/ghi CSDL.
- **3 lớp**: tách riêng **Giao diện** (form) → **Xử lý nghiệp vụ** (kiểm tra thẻ, kiểm tra sách) → **Truy cập dữ liệu** (đọc thẻ, ghi phiếu mượn vào CSDL).
- Ví dụ quán ăn: bồi bàn (giao diện), đầu bếp (xử lý), thủ kho (dữ liệu).

---

## Bài 7. Đặc tả xử lý và Thiết kế CSDL

⭐ **Process Specification** là "bản mô tả chi tiết" cho từng hình tròn trong DFD. Gồm:
- **Process ID & Name**: phải khớp DFD (ví dụ "2.0 – Kiểm tra tồn kho").
- **Inputs / Outputs**: các mũi tên vào/ra, phải khớp DFD.
- **Processing Logic**: mô tả cách xử lý bằng một trong hai cách:

| Cách | Khi nào dùng | Ví dụ |
|---|---|---|
| **Pseudocode** (mã giả) | Việc **tuần tự**, điều kiện đơn giản, tính toán, vòng lặp | NẾU tồn kho < số lượng đặt THÌ báo hết hàng, NGƯỢC LẠI giữ hàng và lập đơn |
| **Decision Table** (bảng quyết định) | **Nhiều điều kiện kết hợp**, luật phức tạp | Chiết khấu theo: có phải VIP? đơn ≥ 500k? có mã giảm giá? (ra 20% / 15% / 10% / 0%) |

⭐ **Thiết kế CSDL từ DFD (3 bước):**
1. Nhìn các **data store** trong DFD → tìm **thực thể** và **thuộc tính**. Ví dụ store "Phiếu mượn" → thực thể PHIẾU_MƯỢN (mã phiếu, ngày mượn…).
2. Vẽ **ERD** (Entity Relationship Diagram): các mối quan hệ, **bản số** (1–n, n–n), ràng buộc.
3. Chuyển sang **lược đồ quan hệ**: bảng, **khoá chính**, **khoá ngoại**, chuẩn hoá.

---

## Phụ lục: chủ đề có trong đề cương nhưng chưa có slide
Phần này viết theo giáo trình O'Brien, chỉ để bạn khỏi bất ngờ:
- **SDLC** (System Development Life Cycle – vòng đời phát triển hệ thống): Khảo sát → Phân tích → Thiết kế → Triển khai → Bảo trì.
- **Zachman Framework**: một bảng để phân loại kiến trúc doanh nghiệp. Các cột trả lời What, How, Where, Who, When, Why; các hàng là góc nhìn của từng vai trò.
- **E-commerce:** B2C (Shopee bán cho bạn), B2B (doanh nghiệp bán cho doanh nghiệp), C2C (Chợ Tốt).
- **Đạo đức nghề nghiệp:** quyền riêng tư, bảo mật, sở hữu trí tuệ, trách nhiệm.

---

## 20 câu "nhớ là ăn điểm" (đọc lại trước giờ thi)
1. Hệ thống có Input – Processing – Output. Cybernetic thêm **Feedback + Control** (như máy lạnh tự chỉnh nhiệt).
2. IS có 5 nguồn lực: People, Hardware, Software (gồm **procedures**), Data, Network.
3. Hỗ trợ tác nghiệp: TPS, PCS, ECS. Hỗ trợ quản lý: MIS, DSS, EIS.
4. **Batch** = gom rồi xử lý sau (séc ban đêm). **Online** = xử lý ngay (ATM).
5. **Efficiency** = làm đúng cách (tiết kiệm). **Effectiveness** = làm đúng việc (đạt mục tiêu).
6. CRM = khách hàng. ERP = nội bộ. SCM = **liên doanh nghiệp**. ECS = Communicate, Coordinate, Collaborate.
7. **Cross-sell** = mua kèm (thêm khoai tây chiên). **Up-sell** = mua bản xịn hơn (lên size L).
8. DSS phục vụ quyết định **bán cấu trúc**; tương tác, ad hoc, dùng mô hình. MIS = báo cáo **cố định, định sẵn**.
9. Time – Content – Form; "**Currency**" = độ mới, thuộc chiều **Time**.
10. 5 loại DSS: Communication (Teams), Data (Power BI), Document (SharePoint), Knowledge (Watson), Model (Excel).
11. **What-if** = đổi đầu vào xem kết quả. **Goal Seek** = có mục tiêu, tìm đầu vào.
12. **Explicit** = viết ra được. **Tacit** = nằm trong đầu, khó viết ra.
13. Expert system = knowledge base (facts + heuristics) + inference engine; lĩnh vực hẹp; **không tự học**.
14. BI = data-driven DSS. 4 thành phần: **DW, Analytics, BPM, UI**.
15. DW theo Inmon: **Subject-oriented, Integrated, Time-variant, Nonvolatile**. Operational và decision support data khác nhau ở **time span, granularity, dimensionality**.
16. Single version of the truth nhờ **metadata**. Giữ lịch sử thuộc tính nhờ **SCD**. Gộp nhiều nguồn nhờ **ETL**. Đào sâu nhờ **drill-down**.
17. **Search = pull** (biết mình muốn gì). **Recommendation = push** (chưa biết).
18. **Content-based**: "giống món bạn thích"; không bị item cold-start nhưng kém đa dạng. **CF**: "người giống bạn thích gì"; bị sparsity, cold-start.
19. Đánh giá RS: offline (precision, recall, **NDCG** coi trọng vị trí) và online (**A/B testing**). Popularity bias dẫn tới filter bubble.
20. DFD: process đặt bằng **động từ + bổ ngữ**; flow, store, entity đặt bằng **danh từ**. Top-down bắt đầu từ **context diagram**. **Cohesion cao, coupling lỏng**.
