# Đặc tả yêu cầu phần mềm (SRS)

## Phân hệ CRM cho Trung tâm đào tạo A-Academy trên Odoo 19

| Mục | Nội dung |
|---|---|
| Môn học | Công nghệ phần mềm – Trường ĐH Giao thông vận tải TP.HCM |
| Nhóm | Nhóm A |
| Phiên bản | 0.1 (bản khởi tạo – Tuần 1) |
| Ngày | 17/12/2026 |
| Trạng thái | Nháp – chờ chốt G0 |
| Nguồn đề bài | Bộ tài liệu `Odoo/CRM/REQUIREMENTS.md`, `CUSTOMIZATION.md`, `EXAMPLES.md`, `AI_REQUIREMENTS_STANDARD.md`, `CUSTOMIZATION_GUIDE.md` do giảng viên cung cấp (16/12/2026) |

**Thành viên**

| Họ tên | Vai trò | Luồng phụ trách |
|---|---|---|
| Trần Minh Quân | Nhóm trưởng (Leader), tích hợp repo, AI | MF-06, MF-07 |
| Mai Hoàng Bảo | Thành viên | MF-01 + ma trận phân quyền |
| Phạm Nhật Huy | Thành viên | MF-02 + dữ liệu demo dùng chung |
| Nguyễn Tấn Linh | Thành viên | MF-03 + báo cáo pipeline |
| Phan Ngọc Gia Ngân | Thành viên | MF-04 + kế hoạch/báo cáo kiểm thử tổng |
| Đinh Duy Phúc | Thành viên | MF-05 + hướng dẫn triển khai, hướng dẫn sử dụng tổng |

---

## 1. Giới thiệu

### 1.1 Mục đích

Tài liệu mô tả đầy đủ yêu cầu chức năng, phi chức năng, dữ liệu và tiêu chí nghiệm thu của phân hệ CRM mà Nhóm A xây dựng bằng cách tùy biến Odoo 19 Community. Tài liệu là căn cứ để thiết kế, lập trình, kiểm thử và nghiệm thu; mọi tính năng trong code phải truy vết được về một mã yêu cầu trong tài liệu này.

### 1.2 Phạm vi

Hệ thống hỗ trợ A-Academy (trung tâm đào tạo giả lập dạy tiếng Anh, IELTS/TOEIC, tin học văn phòng và lập trình):

- Tiếp nhận người đăng ký tư vấn từ nhiều nguồn, phân công tư vấn viên, chống tạo hồ sơ trùng.
- Đánh giá nhu cầu và chuyển người đăng ký thành học viên tiềm năng (cơ hội).
- Theo dõi pipeline tư vấn qua các giai đoạn đến khi chốt đăng ký hoặc mất.
- Lập và hoàn thành hoạt động chăm sóc (gọi tư vấn, hẹn học thử, nhắc học phí).
- Bàn giao cơ hội sang báo giá học phí và hợp nhất hồ sơ trùng có xem trước.
- Hai chức năng AI do nhóm tự huấn luyện: chấm xác suất chuyển đổi lead (AI-01) và phát hiện lead/khách trùng (AI-02).

**Ngoài phạm vi:** thanh toán học phí, xếp lớp, điểm danh, kế toán, email marketing, nhập lead từ mạng xã hội tự động, ứng dụng di động.

### 1.3 Định nghĩa và viết tắt

| Thuật ngữ | Nghĩa |
|---|---|
| Lead | Người để lại thông tin đăng ký tư vấn, chưa được đánh giá |
| Cơ hội (Opportunity) | Lead đã được đánh giá phù hợp, đang được tư vấn để đăng ký khóa học |
| Pipeline | Chuỗi giai đoạn của cơ hội từ Mới đến Chốt đăng ký/Mất |
| Hoạt động | Việc chăm sóc có lịch: gọi, hẹn, nhắc |
| Bàn giao | Chuyển cơ hội sang tạo báo giá học phí bên Sales |
| Hợp nhất (merge) | Gộp các hồ sơ trùng thành một |
| Idempotency | Gửi lại cùng một yêu cầu nhiều lần chỉ tạo đúng một kết quả |
| Snapshot | Bản chụp dữ liệu đầu vào tại một thời điểm, có mã băm để phát hiện thay đổi |
| FR / MF / RQ / AC | Yêu cầu chức năng / Luồng chính / Yêu cầu bổ sung / Tiêu chí chấp nhận |
| G0–G4 | Các cổng nghiệm thu: chốt bài toán, dữ liệu, model, tích hợp, nghiệm thu cuối |
| ACL / Record rule | Quyền theo model / Quyền theo từng bản ghi trong Odoo |

### 1.4 Tài liệu tham chiếu

1. Bộ yêu cầu CRM của giảng viên: `CRM/REQUIREMENTS.md`, `CRM/CUSTOMIZATION.md`, `CRM/EXAMPLES.md`.
2. Chuẩn AI: `AI_REQUIREMENTS_STANDARD.md`; Hướng dẫn custom: `CUSTOMIZATION_GUIDE.md`.
3. Tài liệu thực hành "Odoo ERP 19 Community – Hướng dẫn triển khai Docker và phát triển module".
4. Odoo 19 Developer Documentation: https://www.odoo.com/documentation/19.0/developer.html
5. Odoo 18 CRM User Documentation (nguồn nghiệp vụ mà đề bài trích dẫn).
6. Thiết kế chi tiết: `docs/architecture.md`, `docs/security-matrix.md`, `docs/flows/MF-0X.md`.

---

## 2. Mô tả tổng quan

### 2.1 Bối cảnh

A-Academy nhận khoảng vài trăm lượt đăng ký tư vấn mỗi tháng qua website, Facebook, hội thảo và giới thiệu. Hiện tại tư vấn viên ghi chép bằng Excel nên hay bị trùng hồ sơ, bỏ sót người cần gọi lại, không biết lead nào nên ưu tiên. Hệ thống mới giúp chuẩn hóa quy trình, có lịch sử rõ ràng và có AI hỗ trợ ưu tiên chăm sóc.

### 2.2 Tác nhân

| Tác nhân | Mô tả | Nhóm quyền Odoo |
|---|---|---|
| Nhân viên kinh doanh (tư vấn viên) | Quản lý lead và cơ hội được giao | `sales_team.group_sale_salesman` |
| Quản lý kinh doanh | Phân công, duyệt ngoại lệ, xem pipeline cả đội, gộp hồ sơ có báo giá | `sales_team.group_sale_manager` |
| Nhân viên chăm sóc | Ghi hoạt động, lịch hẹn, ghi chú chăm sóc theo quyền | `erp_crm_student.group_crm_care` |
| Hệ thống (cron) | Nhắc việc quá hạn, xử lý hàng đợi AI | Tài khoản hệ thống, không dùng để né quyền người dùng |
| Dịch vụ AI nội bộ | Trả đề xuất điểm/ứng viên trùng | Không có quyền ghi dữ liệu Odoo |

### 2.3 Môi trường vận hành

- Odoo 19.0 Community + PostgreSQL 15 chạy bằng Docker Compose trên Windows 10/11 (WSL 2) hoặc macOS.
- Trình duyệt Chrome/Edge bản mới.
- Dịch vụ AI chạy trong container riêng, mạng nội bộ không có Internet.

### 2.4 Ràng buộc

1. Kế thừa model native `crm.lead`; không tạo bảng lead độc lập; không sửa code gốc Odoo.
2. Mọi kiểm tra quyền, ràng buộc, chống trùng phải ở server.
3. AI phải do nhóm tự huấn luyện, chạy nội bộ, không gọi API bên thứ ba.
4. Dữ liệu demo là dữ liệu giả lập; không đưa dữ liệu cá nhân thật lên repo.
5. Chỉ Leader được merge vào repo gốc; thành viên làm trên fork và gửi Pull Request.

### 2.5 Giả định

- Một công ty (single company) cho bản demo; vẫn kiểm thử quy tắc công ty theo hướng dẫn.
- Tiền tệ VND, múi giờ Asia/Ho_Chi_Minh.
- Các ngưỡng, giai đoạn, tiêu chí là đề xuất của nhóm và phải chốt ở G0 (mục 8).

---

## 3. Yêu cầu chức năng

### 3.1 Bảng tổng hợp

| Mã | Yêu cầu | Luồng | AC | Người phụ trách | Ưu tiên | Trạng thái |
|---|---|---|---|---|---|---|
| CRM-FR-01 | Tiếp nhận và phân công lead; lead có nguồn và người chịu trách nhiệm | CRM-MF-01 | CRM-AC-01 | Bảo | Cao | ⬜ Kế hoạch |
| CRM-FR-02 | Đánh giá lead và tạo cơ hội; cơ hội có nguồn rõ ràng | CRM-MF-02 | CRM-AC-02 | Huy | Cao | ⬜ Kế hoạch |
| CRM-FR-03 | Quản lý pipeline và giai đoạn; phản ánh giai đoạn và giá trị hiện hành | CRM-MF-03 | CRM-AC-03 | Linh | Cao | ⬜ Kế hoạch |
| CRM-FR-04 | Lập và hoàn thành hoạt động chăm sóc liên kết khách hàng | CRM-MF-04 | CRM-AC-04 | Ngân | Cao | 🟨 Kế hoạch |
| CRM-FR-05 | Bàn giao cơ hội cho báo giá và hợp nhất hồ sơ | CRM-MF-05 | CRM-AC-05 | Phúc | Cao | ⬜ Kế hoạch |
| CRM-FR-06 | Chấm xác suất chuyển đổi lead theo snapshot bằng model tự huấn luyện | CRM-MF-06 | CRM-AC-06 | Quân | Cao | ⬜ Kế hoạch |
| CRM-FR-07 | Phát hiện lead/khách trùng có sai khác thông tin bằng model tự huấn luyện | CRM-MF-07 | CRM-AC-07 | Quân | Cao | ⬜ Kế hoạch |

Ký hiệu trạng thái: ⬜ Kế hoạch · 🟨 Đang làm · ✅ Hoàn thành · ⚠️ Hoàn thành một phần · ❌ Không làm (ghi lý do).

**Quy tắc nghiệp vụ chung**

- BR-01: Kiểm tra trùng theo định danh đã chốt (email chuẩn hóa, số điện thoại chuẩn hóa, mã nguồn); không gộp chỉ vì trùng tên.
- BR-02: Chốt đăng ký (thắng) phải có căn cứ; không coi là đã có doanh thu hay đã thu tiền.
- BR-03: Dữ liệu liên hệ và lịch sử khách hàng chỉ hiển thị theo quyền sở hữu/đội.

### 3.2 CRM-MF-01 – Tiếp nhận và phân công lead (Bảo)

- **Tác nhân:** Nhân viên kinh doanh, Quản lý kinh doanh. **Kích hoạt:** nhận đăng ký tư vấn hoặc nhập danh sách.
- **Tiền điều kiện:** có nguồn lead và quy tắc phân công.

| Bước | Mô tả | Input | Output |
|---|---|---|---|
| 1 | Ghi thông tin và nguồn tiếp nhận | Họ tên, email/SĐT, khóa học quan tâm, nguồn, mã nguồn, đồng ý liên hệ | Bản nháp lead |
| 2 | Kiểm tra trường bắt buộc và dấu hiệu trùng | Bản nháp | Hợp lệ / danh sách lỗi; cờ "cần kiểm tra trùng" |
| 3 | Xác định đội hoặc người phụ trách | Khóa học quan tâm, quy tắc phân công | `team_id`, `user_id` |
| 4 | Lưu lead và hạn liên hệ đầu tiên | Thời điểm tạo + số giờ cấu hình | `erp_first_contact_deadline` |
| 5 | Thông báo người nhận để bắt đầu chăm sóc | Người phụ trách | Hoạt động "Liên hệ lần đầu" |

- **Ngoại lệ:** file nhập lỗi → trả danh sách dòng cần sửa; có hồ sơ nghi trùng → đánh dấu `need_review`, **không tự gộp**.
- **RQ-CORE-01:** tiếp nhận có idempotency; kiểm tra trùng trước khi tạo; không gán ngoài phạm vi. Ca kiểm thử: cùng lead gửi form 2 lần không tạo 2 bản; email dùng chung phải review chứ không tự gộp.
- **CRM-AC-01:** nhập lại cùng định danh nguồn không tạo lead trùng.

### 3.3 CRM-MF-02 – Đánh giá lead và tạo cơ hội (Huy)

- **Tác nhân:** Nhân viên kinh doanh. **Kích hoạt:** đã có đủ thông tin nhu cầu. **Tiền điều kiện:** lead thuộc quyền xử lý.

| Bước | Mô tả | Input | Output |
|---|---|---|---|
| 1 | Mở lead và lịch sử trao đổi | Lead | Màn hình lead + chatter |
| 2 | Ghi nhu cầu, thời điểm và mức phù hợp | Nhu cầu, ngày muốn học, mức phù hợp | Lead cập nhật |
| 3 | Xác minh khách hàng mới hay đã có | Email/SĐT | Khách hiện có hoặc tạo mới |
| 4 | Quyết định đủ điều kiện hoặc lý do loại | Checklist, lý do | `qualified` / `disqualified` |
| 5 | Tạo cơ hội liên kết nếu được chấp nhận | Lead đủ điều kiện | Cơ hội (`type = opportunity`) gắn khách |

- **Ngoại lệ:** chưa đủ dữ liệu → giữ `pending`; khách đã có → liên kết hồ sơ hiện hữu.
- **RQ-CORE-02:** điểm AI không phải quyền chuyển trạng thái; giữ lý do quyết định của con người. Ca kiểm thử: lead điểm cao nhưng thiếu trường bắt buộc không tự qualified.
- **CRM-AC-02:** chuyển lead lặp lại không tạo nhiều khách hàng hay cơ hội ngoài ý muốn.

### 3.4 CRM-MF-03 – Quản lý pipeline và giai đoạn (Linh)

- **Tác nhân:** Nhân viên, Quản lý. **Kích hoạt:** cơ hội có tiến triển mới. **Tiền điều kiện:** có cơ hội và quy tắc chuyển giai đoạn.

| Bước | Mô tả | Input | Output |
|---|---|---|---|
| 1 | Ghi tình hình và giá trị dự kiến | Doanh thu dự kiến, ngày dự kiến chốt | Cơ hội cập nhật |
| 2 | Kiểm tra điều kiện chuyển giai đoạn | Giai đoạn đích, field bắt buộc | Cho phép / từ chối kèm lý do |
| 3 | Cập nhật người liên quan và bước tiếp | Người phụ trách, hoạt động tiếp | Cơ hội cập nhật |
| 4 | Xác nhận thắng/thua kèm căn cứ | Căn cứ chốt / lý do mất | Thắng / Mất |
| 5 | Cập nhật pipeline và lịch sử | Phiên bản cũ/mới | Bản ghi `erp.crm.stage.history` |

- **Ngoại lệ:** thiếu điều kiện → không chuyển bước; mở lại cơ hội → giữ kết quả cũ và lý do.
- **RQ-CORE-03:** đổi giai đoạn kiểm tra phiên bản; lý do mất và chính sách mở lại phải chốt. Ca kiểm thử: hai người kéo cùng cơ hội sang hai giai đoạn khác nhau → phát hiện xung đột, giữ lịch sử.
- **CRM-AC-03:** lịch sử cho biết ai chuyển giai đoạn, khi nào, dựa trên căn cứ nào.

### 3.5 CRM-MF-04 – Lập và hoàn thành hoạt động chăm sóc (Ngân)

- **Tác nhân:** Nhân viên chăm sóc. **Kích hoạt:** cần gọi, hẹn hoặc nhắc. **Tiền điều kiện:** được đọc hồ sơ khách.

| Bước | Mô tả | Input | Output |
|---|---|---|---|
| 1 | Chọn khách/cơ hội và loại hoạt động | Lead, loại hoạt động | Hoạt động nháp |
| 2 | Đặt lịch, người thực hiện, mục tiêu | Ngày/giờ, người, ghi chú | `mail.activity` / `calendar.event` |
| 3 | Gửi nhắc theo quyền và kênh cho phép | Hạn | Thông báo trong Odoo |
| 4 | Ghi kết quả sau hoạt động | Kết quả | Hoạt động hoàn thành có kết quả |
| 5 | Tạo bước tiếp hoặc đóng việc | Loại tiếp theo | Hoạt động mới / kết thúc |

- **Ngoại lệ:** lịch xung đột → gợi ý đổi giờ; người phụ trách nghỉ → chuyển giao có ghi nhận.
- **RQ-CORE-04:** hoàn tất/bỏ qua có lý do; chống tạo việc lặp khi chạy lịch. Ca kiểm thử: cùng lời nhắc chạy lại không tạo thêm hoạt động; người ngoài đội không đọc ghi chú riêng.
- **CRM-AC-04:** không đánh dấu hoàn thành chỉ vì đã đến lịch nhắc.

### 3.6 CRM-MF-05 – Bàn giao báo giá và hợp nhất hồ sơ (Phúc)

- **Tác nhân:** Nhân viên, Quản lý. **Kích hoạt:** cần báo giá hoặc phát hiện hồ sơ trùng. **Tiền điều kiện:** khách/cơ hội đã xác minh.

| Bước | Mô tả | Input | Output |
|---|---|---|---|
| 1 | Kiểm tra thông tin cần bàn giao | Khách, khóa học, giá trị | Hợp lệ / thiếu gì |
| 2 | Xử lý hồ sơ trùng bằng đối chiếu có duyệt | Các lead nghi trùng | Bản xem trước khác biệt |
| 3 | Gửi nhu cầu cùng mã khách/cơ hội sang Sales | Cơ hội | Báo giá nháp (`sale.order`) |
| 4 | Nhận tham chiếu báo giá hoặc lỗi | Kết quả tạo | `done` / `pending` / `error` |
| 5 | Lưu liên kết, theo dõi kết quả bán | Báo giá | Liên kết cơ hội ↔ báo giá |

- **Ngoại lệ:** hồ sơ có giao dịch xung đột → không gộp tự động; Sales lỗi → giữ yêu cầu bàn giao chờ xử lý.
- **RQ-CORE-05:** giữ toàn bộ tham chiếu khi gộp và bàn giao; xem trước trước khi hợp nhất. Ca kiểm thử: sau gộp, hoạt động/báo giá vẫn trỏ đúng khách; không hợp nhất hai người chỉ vì cùng công ty.
- **CRM-AC-05:** gửi lại bàn giao không tạo báo giá hoặc khách hàng trùng.

---

## 4. Yêu cầu AI

Áp dụng toàn bộ chuẩn AI của đề bài (tự huấn luyện, checkpoint, 2 baseline, 2 ablation, chia dữ liệu chống rò rỉ, metric + khoảng tin cậy + slice, 30 ca tích hợp mỗi chức năng, ≥ 20 lỗi model được phân tích, chạy nội bộ). Chi tiết protocol: `docs/ai/experiment_protocol.md`.

### 4.1 CRM-MF-06 / AI-01 – Chấm xác suất chuyển đổi lead

| Hạng mục | Nội dung |
|---|---|
| Đầu vào | Nguồn lead, nghề nghiệp, khóa học quan tâm, mức độ tương tác (số lần truy cập, thời gian trên website, số trang/lượt), độ đầy đủ hồ sơ – **chỉ dữ liệu có trước thời điểm chấm** |
| Nhãn | Chuyển đổi (đăng ký học) / không chuyển đổi |
| Dữ liệu train/test | Bộ dữ liệu công khai X Education (9.240 lead thật, cột `Converted`); loại các cột có thông tin sau kết quả (`Tags`, `Last Activity`, `Last Notable Activity`, `Lead Quality`, `Lead Profile`, các cột `Asymmetrique*`) |
| Chia dữ liệu | Theo thứ tự `Lead Number` (thay cho thời gian, giả định chờ chốt G0): 70% train / 15% validation / 15% test cuối; 3 rolling-origin folds trên phần train+validation |
| Model | Gradient boosting cho dữ liệu bảng + hiệu chỉnh xác suất (calibration) + giải thích theo feature |
| Baseline | Naive Bayes; Logistic Regression |
| Ablation | (1) bỏ nhóm feature tương tác; (2) bỏ bước calibration |
| Đầu ra | P(chuyển đổi), độ tin cậy, top yếu tố, `cutoff_at`, cảnh báo thiếu dữ liệu, trạng thái abstain |
| Ngưỡng (Classification) | Macro-F1 ≥ 0,75; recall mỗi lớp ≥ 0,60; ECE ≤ 0,10; báo cáo PR-AUC, Brier, coverage |
| Gắn nghiệp vụ | Hỗ trợ ưu tiên chăm sóc ở MF-02/03; nhân viên sửa đánh giá có lưu lý do; **không tự đóng lead** |
| Dữ liệu demo | Lead tên Việt giả lập trong Odoo (chỉ để demo, không dùng tính metric) |

### 4.2 CRM-MF-07 / AI-02 – Phát hiện lead/khách trùng

| Hạng mục | Nội dung |
|---|---|
| Đầu vào | Tên, họ, địa chỉ, ngày sinh (benchmark); tên, email, SĐT chuẩn hóa, địa chỉ (Odoo) – chỉ hồ sơ trong phạm vi được phép |
| Nhãn | Cặp cùng thực thể / khác thực thể |
| Dữ liệu train/test | Benchmark Febrl (thư viện `recordlinkage`, giấy phép BSD-3-Clause) có sẵn nhãn cặp trùng; bổ sung dữ liệu tên Việt giả lập **chỉ cho train và stress test** |
| Chia dữ liệu | Theo thực thể gốc (mọi bản ghi của cùng một người nằm cùng một tập) |
| Model | Blocking sinh ứng viên + pair classifier học trên đặc trưng so khớp từng trường + xếp hạng lại + ngưỡng abstain |
| Baseline | Khớp chính xác email/SĐT chuẩn hóa; luật Jaro-Winkler có trọng số |
| Ablation | (1) bỏ đặc trưng chuẩn hóa tiếng Việt/bỏ dấu; (2) bỏ model học, chỉ xếp hạng theo điểm blocking |
| Đầu ra | Top-k hồ sơ nghi trùng, trường khớp, điểm, bằng chứng khác biệt, trạng thái abstain |
| Ngưỡng (Ranking) | NDCG@5 ≥ 0,65; Recall@5 ≥ 0,80; báo cáo MRR và precision/recall cho ca không có trùng |
| Gắn nghiệp vụ | MF-05: mở xem trước gộp, người dùng chọn bản gốc; **không tự xóa hồ sơ** |

---

## 5. Yêu cầu phi chức năng

| Mã | Loại | Yêu cầu | Cách kiểm chứng |
|---|---|---|---|
| NFR-SEC-01 | Bảo mật | Kiểm tra quyền ở server cho mọi thao tác, kể cả URL trực tiếp, export, RPC, tác vụ nền | Test với user thường, user khác đội |
| NFR-SEC-02 | Bảo mật | Không đưa mật khẩu, token, khóa vào giao diện, repo hay bản xuất | Rà soát repo, `.gitignore` |
| NFR-INT-01 | Toàn vẹn | Gửi lại cùng mã yêu cầu không tạo thêm hiệu ứng nghiệp vụ | Test idempotency từng luồng |
| NFR-INT-02 | Toàn vẹn | Hai người xử lý cùng hồ sơ: phát hiện xung đột, không ghi đè im lặng | Test MF-03 |
| NFR-PERF-01 | Hiệu năng | Mục tiêu tham khảo: thao tác thông thường phản hồi < 5 giây trên máy lab | Đo thủ công khi demo |
| NFR-PERF-02 | Hiệu năng | Tác vụ AI chạy nền qua hàng đợi, người dùng theo dõi trạng thái | Test MF-06/07 |
| NFR-AUD-01 | Truy vết | Lưu người làm, thời điểm, trước/sau, lý do cho thao tác nhạy cảm | Kiểm tra bảng lịch sử, chatter |
| NFR-PLAT-01 | Nền tảng | Add-on cài mới và nâng cấp được trên Odoo 19 + PostgreSQL 15 không lỗi | Lệnh `-i`, `-u` |
| NFR-USE-01 | Dễ dùng | Thông báo lỗi bằng tiếng Việt, nêu rõ hành động tiếp theo | Kiểm thử giao diện |
| NFR-LOCAL-01 | AI nội bộ | Dịch vụ AI không có đường ra Internet; Odoo chỉ gọi host trong allowlist | Bằng chứng `docs/ai/LOCAL_evidence.md` |

---

## 6. Dữ liệu

Danh sách field và model mới chi tiết: `docs/architecture.md` mục 4.2.

| Hồ sơ | Thông tin tối thiểu | Vòng đời |
|---|---|---|
| Lead | Tên, nguồn, liên hệ, người phụ trách, nhu cầu | Mới → Đã liên hệ → Đủ điều kiện / Không phù hợp |
| Cơ hội | Khách, nhu cầu, giá trị dự kiến, giai đoạn | Mới → Đã tư vấn → Học thử → Báo giá học phí → Chốt đăng ký / Mất |
| Hoạt động | Người làm, lịch, nội dung, kết quả | Dự kiến → Hoàn thành / Hủy |
| Đề xuất AI | Lead, task, snapshot, kết quả, người duyệt | queued → running → proposed/abstained/failed → accepted/rejected/expired |

---

## 7. Ma trận truy vết

| FR | MF | RQ | AC | Thiết kế | Test case | Test tự động | Người | Jira |
|---|---|---|---|---|---|---|---|---|
| CRM-FR-01 | MF-01 | RQ-CORE-01 | AC-01 | `docs/flows/MF-01.md` | `docs/test-cases/MF-01.md` | `tests/test_mf01_lead_intake.py` | Bảo | CNPMNA-… |
| CRM-FR-02 | MF-02 | RQ-CORE-02 | AC-02 | `docs/flows/MF-02.md` | `docs/test-cases/MF-02.md` | `tests/test_mf02_qualify.py` | Huy | CNPMNA-… |
| CRM-FR-03 | MF-03 | RQ-CORE-03 | AC-03 | `docs/flows/MF-03.md` | `docs/test-cases/MF-03.md` | `tests/test_mf03_pipeline.py` | Linh | CNPMNA-… |
| CRM-FR-04 | MF-04 | RQ-CORE-04 | AC-04 | `docs/flows/MF-04.md` | `docs/test-cases/MF-04.md` | `tests/test_mf04_activity.py` | Ngân | CNPMNA-… |
| CRM-FR-05 | MF-05 | RQ-CORE-05 | AC-05 | `docs/flows/MF-05.md` | `docs/test-cases/MF-05.md` | `tests/test_mf05_handoff_merge.py` | Phúc | CNPMNA-… |
| CRM-FR-06 | MF-06 | AI-01-RQ-01..10 | AC-06 | `docs/flows/MF-06.md` | `docs/ai/integration_cases_ai01.md` | `tests/test_ai_proposal.py` | Quân | CNPMNA-… |
| CRM-FR-07 | MF-07 | AI-02-RQ-01..10 | AC-07 | `docs/flows/MF-07.md` | `docs/ai/integration_cases_ai02.md` | `tests/test_ai_proposal.py` | Quân | CNPMNA-… |

Cột Jira được điền mã task thật khi tạo task mỗi sprint.

---

## 8. Điểm cần chốt (G0)

Danh sách và đề xuất mặc định ở `docs/G0_decisions.md`. Khi chốt xong, cập nhật lại mục tương ứng trong tài liệu này và ghi vào lịch sử phiên bản.

---

## 9. Lịch sử phiên bản

| Phiên bản | Ngày | Người sửa | Nội dung |
|---|---|---|---|
| 0.1 | 17/12/2026 | Trần Minh Quân | Bản khởi tạo từ đề bài, phân công luồng |
