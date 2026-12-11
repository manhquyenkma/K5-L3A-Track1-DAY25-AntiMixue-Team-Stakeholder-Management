# Bài 3 · Thiết kế AI team — Dự án P-113 ScreeningAI

- **Giai đoạn dự án:** Đang thử nghiệm (MVP hoàn thiện 6 luồng chức năng & eval nội bộ, chuẩn bị chạy pilot với người dùng thật).
- **Kiến trúc:** **Tập trung (Centralized)** — **Lý do:**
  1. **Nhu cầu phối hợp:** 4 kỹ sư hiện tại cùng sở hữu một hệ thống liên thông chặt giữa Vòng 1 (JD/CV parser), HITL Maker–Checker (Flow 5) và Vòng 2 (PII Vault, worker phỏng vấn, tính Gross/Net) qua chung PostgreSQL schema và state machine, nên ngồi chung một đội giúp tránh lệch API contract và prompt.
  2. **Lợi ích của mô hình:** Dùng chung hạ tầng bảo mật (AES-256-GCM PII Vault), bộ eval tự động (`eval/screening`, `eval/interview_round2`, `cost_performance`) và chia sẻ kinh nghiệm guardrail chống prompt injection/hallucination.
  3. **Hạn chế cần quản lý:** Cả 4 thành viên đều thiên về kỹ thuật (dev) nên dễ thiết kế theo giả định nội bộ thay vì nhịp làm việc thật của Recruiter/HR, đồng thời thiếu đầu mối chuyên trách vận hành deploy/worker. Nhóm kiểm soát bằng cách gắn 1 thành viên kiêm vai trò triển khai sát với người dùng trong pilot.
- **Loại team theo Team Topologies:** **Stream-aligned team** — **Phù hợp vì:** P-113 phục vụ trọn vẹn một dòng giá trị tuyển dụng duy nhất cho HR, đòi hỏi vòng lặp phản hồi nhanh từ pilot để chỉnh cả prompt, guardrail lẫn giao diện mà không qua nhiều tầng bàn giao. **Mục tiêu team sở hữu:**
  - *Đầu ra:* Danh sách shortlist CV ẩn danh có trích dẫn XAI xác thực, kế hoạch phỏng vấn Vòng 2 cá nhân hóa và phiếu lương Gross/Net chính xác.
  - *Phạm vi trách nhiệm:* Toàn bộ luồng từ lúc nhận JD/CV đến khi HR chốt Final Gate, mở PII có audit log và xuất phiếu phỏng vấn an toàn (0% rò rỉ PII).

## Sơ đồ và vai trò

```mermaid
flowchart LR
    PM["Kỹ sư triển khai / AI Product Ops · THIẾU (cần ngay)"] --> UX["Luồng Recruiter & HR Pilot"]
    FE["Fullstack / HITL & XAI (Quyền) · CÓ"] --> UX
    AI1["AI & Eval Vòng 1 (Thành) · CÓ"] --> Core["Lõi chấm CV & Prompt Guardrails"]
    BE["Backend / DB / Auth & Admin (Tùng) · CÓ"] --> Core
    AI2["AI Workflow & Vòng 2 (Minh) · CÓ"] --> Worker["PII Vault & Worker Vòng 2"]
    Core --> Worker
    Worker --> UX
    DevOps["DevOps / MLOps · THIẾU (1-3 tháng)"] --> Worker
    HRAdv["Cố vấn HR & Pháp chế dữ liệu · THIẾU (3-6 tháng)"] --> Core
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| **Backend / DB / Auth & Admin** *(Tùng)* | Có | Cần có *(mở rộng)* | Quản trị PostgreSQL, RBAC/Auth, Admin Console (AI Costs/RAG), upload & xử lý batch CV. |
| **AI Engineer / Eval & Guardrails Vòng 1** *(Thành)* | Có | Cần có | Tối ưu bóc JD, chấm CV Stage 1–2, duy trì bộ eval Vòng 1 và telemetry chi phí/hiệu năng. |
| **Fullstack / HITL & XAI** *(Quyền)* | Có | Cần có | Phát triển UI/API Shortlist ẩn danh, Maker–Checker Final Gate, đối chiếu XAI song song. |
| **AI Workflow & Vòng 2** *(Minh)* | Có | Cần có | Vận hành PII Vault AES-GCM + audit, outbox worker sinh kế hoạch Vòng 2, tính lương `Decimal` & xuất PDF. |
| **Kỹ sư triển khai / AI Product Ops** | **Thiếu** | Cần có | Làm việc trực tiếp với Recruiter/HR trong pilot, thu thập phản hồi thật, mở rộng golden dataset và lọc case lỗi thực tế. |
| **DevOps / MLOps** | **Thiếu** | Cần có | Đóng gói `interview_worker` vào Docker Compose, quản lý CI/CD, R2/MinIO, Live URL và cảnh báo lỗi runtime. |
| **Cố vấn nghiệp vụ HR & DPO** | **Thiếu** | Cần có *(bán thời gian)* | Thẩm định quy định bảo vệ dữ liệu cá nhân (PII), chuẩn hóa tiêu chí đánh giá ứng viên và chính sách lương/thuế theo năm. |
| **Kỹ sư Document/OCR chuyên sâu** | Tạm đủ cho PDF text | Cần bổ sung nếu mở rộng | Xử lý OCR cho CV scan thiếu text layer (`CV_NO_TEXT_LAYER`, từng chiếm 49/150 file trong môi trường dev). |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| **1** | **Kỹ sư triển khai / AI Product Ops** *(gắn với Recruiter & HR)* | **Hợp tác nội bộ** *(cử 1 thành viên kiêm nhiệm + phối hợp đầu mối HR đơn vị pilot)* | Nút thắt lớn nhất hiện tại là đưa MVP vào pilot thật (`Deliverables` chưa có phản hồi thực tế, cần người đo tỉ lệ đồng thuận HITL và kiểm chứng lỗi CV/JD thực tế). |
| **2** | **Kỹ sư DevOps / Hạ tầng vận hành** | **Thuê ngoài / Hợp tác kỹ thuật** *(trong 1–3 tháng tới)* | Nhóm chưa có Live URL deploy ổn định, `docker-compose.yml` thiếu `interview_worker`, và telemetry dev ghi nhận 49,6% job Vòng 2 lỗi do cấu hình LLM/timeout/lease — cần chuẩn hóa hạ tầng trước khi mở rộng người dùng. |
| **3** | **Cố vấn nghiệp vụ Nhân sự & Pháp chế (HR / DPO Advisor)** | **Hợp tác bán thời gian** *(trong 3–6 tháng tới)* | Khi mở rộng ra nhiều doanh nghiệp/ngành ngoài pilot đầu tiên, cần chuyên gia rà soát tuân thủ dữ liệu cá nhân (PII Vault), tránh thiên kiến tuyển dụng và cập nhật quy định lương/thuế. |
