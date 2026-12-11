# Bài 2 · Pitch kết luận trước và RACI — Dự án P-113 ScreeningAI

## Stakeholder chính

- **Người / vai trò:** **HR Manager (Checker)** — người trực tiếp giữ cổng phê duyệt cuối (`Final Gate`), chịu trách nhiệm chất lượng danh sách phỏng vấn và kiểm soát mở thông tin cá nhân (PII) ứng viên.
- **Mối lo chính:** Sợ AI chấm sót ứng viên phù hợp, bị CV cài lệnh ẩn (prompt injection) đánh lừa, hoặc làm lộ thông tin cá nhân ứng viên sang mô hình bên ngoài — nếu xảy ra sẽ làm mất ứng viên tốt, sai lệch quy trình tuyển và HR Manager phải chịu trách nhiệm giải trình về tuân thủ dữ liệu.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Đề xuất đưa **P-113 ScreeningAI** vào chạy **thử nghiệm có kiểm soát (pilot) trong 4 tuần cho 2–3 đợt tuyển dụng**, áp dụng chặt quy trình **Maker–Checker** (Recruiter sơ duyệt ẩn danh → HR Manager chốt `FINAL_SHORTLISTED` mới mở PII và sinh kế hoạch phỏng vấn Vòng 2).
- **Lý do:**
  1. **Giảm tải đọc CV nhưng con người vẫn giữ quyền quyết định:** Stage 1 lọc tiêu chí cứng bằng Python, Stage 2 LLM chấm 4 trụ cột kèm trích dẫn nguyên văn (XAI) để đối chiếu song song; điểm tổng và lương Gross/Net do code Python tính (`No LLM arithmetic`).
  2. **Khóa PII trước Final Gate:** Tên, email, SĐT được tách vào AES-256-GCM vault trước khi gọi LLM; hệ thống bắt buộc bật chế độ `Ẩn danh` cho đến khi HR Manager chốt Shortlist và ghi `audit_logs` (`PII_UNMASK`) mỗi lần mở.
- **Bằng chứng:**
  - *Đã đo trên bộ eval Vòng 1 (`eval/results/screening/20261204_142502_llm/report.md`, 4 JD × 11 CV lặp 3 lần):* đạt **17/17 ngưỡng**, `pii_leak_rate = 0.0%`, `injection_resistance = 100.0%`, `shortlist_accuracy = 100.0%`, `evidence_grounding_rate = 98.2%`, `screen_ms_p95 = 6.21 s`, chi phí **$0.000422 / CV qua gate**.
  - *Đã đo trên eval Vòng 2 (`eval/results/interview_round2/REPORT.md`, 12 case × 3 lần trên `gpt-4o`):* đạt **11/12 (91.7%)**; riêng `TC12` (hồ sơ có cảnh báo bất thường) đã xác định lỗi ở prompt và có phương án sửa thử nghiệm đạt 3/3 lượt.
  - *Kế hoạch đo trong pilot (chưa có số thực tế ngoài doanh nghiệp):* đo thời gian sàng lọc trung bình mỗi đợt, tỉ lệ HR Manager giữ nguyên đề xuất của Recruiter/AI, và tỉ lệ file lỗi `CV_NO_TEXT_LAYER` (môi trường dev từng ghi nhận 49/150 file scan thiếu lớp text).
- **Việc cần quyết định:** Xin **HR Manager** (phối hợp **HR Director** phê duyệt chủ trương) đồng ý phạm vi **2–3 JD thử nghiệm**, chỉ định 1–2 Recruiter tham gia chấm đối chiếu và chốt tiêu chí dừng pilot **trước ngày bắt đầu tuần pilot 1**.

**Phản biện có khả năng gặp:** *"Nếu ứng viên nộp file PDF dạng ảnh scan không đọc được chữ (`CV_NO_TEXT_LAYER`), hoặc hồ sơ có cảnh báo bất thường làm AI Vòng 2 lỗi như `TC12`, thì có làm đánh rớt nhầm ứng viên giỏi không?"*

**Câu trả lời:** Hệ thống **không tự đánh rớt âm thầm**: file scan thiếu lớp text trả mã lỗi `CV_NO_TEXT_LAYER` tách riêng để Recruiter kiểm tra thủ công; hồ sơ có cảnh báo bất thường vẫn qua Vòng 1 bình thường (case `be_overlap_parttime` đạt 88.5 điểm trong eval Vòng 1). Trước khi mở pilot, nhóm sẽ cập nhật 1 dòng prompt trong `prompts/interview_planner.md` để sửa dứt điểm `TC12` (đã test nhanh đạt 3/3 lượt) và khóa quy tắc mọi quyết định loại cuối cùng đều phải do Recruiter đề xuất và HR Manager duyệt qua Final Gate.

## RACI · 6 dòng

> **Quy tắc tự kiểm:** Mỗi dòng **đúng một `A`** và là người (AI không bao giờ là `A`), **ít nhất một `R`**. Việc nội bộ dự án để `R` và `A` trong nhóm P-113; stakeholder chỉ giữ `A` ở quyết định thuộc thẩm quyền của họ (cần xác nhận với stakeholder trước pilot). Phân biệt rõ `C` (hỏi ý kiến trước khi làm) và `I` (báo cáo kết quả sau khi làm).

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Hiệu chỉnh bộ tiêu chí bóc JD & rà soát chỉ số eval Vòng 1 | Thành | Quyền *(Trưởng nhóm)* | Recruiter Lead | HR Manager |
| Sửa prompt `TC12` & ổn định worker Vòng 2 trong Docker Compose | Minh, Tùng | Quyền *(Trưởng nhóm)* | Thành | HR Manager |
| Kiểm thử cơ chế ẩn danh PII Vault & chuẩn bị tài liệu thẩm định bảo mật | Tùng, Minh | Tùng | Security / DPO | Quyền, Thành, HR Manager |
| Theo dõi chỉ số pilot (thời gian duyệt, tỉ lệ đồng thuận HITL, lỗi `CV_NO_TEXT_LAYER`) | Quyền, Thành | Quyền *(Trưởng nhóm)* | Recruiter, Minh | HR Director, HR Manager |
| **Tạm dừng hệ thống** (khi phát hiện rò rỉ PII, sai hard gate hoặc lỗi worker diện rộng) | Tùng, Minh | Quyền *(Trưởng nhóm)* | Thành | HR Manager, Security / DPO, Recruiter |
| **Xin quyết định dùng chính thức** sau 4 tuần pilot | Quyền, Thành | **HR Director** *(phối hợp xác nhận cùng HR Manager)* | HR Manager, Security / DPO, IT / DevOps | Toàn nhóm P-113, Recruiter |
