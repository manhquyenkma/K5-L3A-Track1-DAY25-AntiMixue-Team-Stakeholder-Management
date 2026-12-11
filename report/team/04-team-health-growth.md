# Bài 4 · Team Health & Growth Plan — Dự án P-113 ScreeningAI

> **Nguồn dữ liệu:** Tổng hợp từ [phiếu điểm cá nhân](../working/04-diem-ca-nhan.md) của nhóm **AntiMixue** (1 thành viên thực hiện Lab Day 25 trên dự án **P-113 ScreeningAI**) kết hợp với các báo cáo eval và checklist thực tế trong repo `P-113`.

## Hiện trạng

| Khía cạnh | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | ---: | --- | --- |
| **Chất lượng AI** | 4,0 | 4–4 | Eval Vòng 1 đạt **17/17 ngưỡng** (`pii_leak_rate 0%`, `grounding 98.2%`), nhưng Eval Vòng 2 mới đạt **11/12** (`TC12` lỗi 0/3 do prompt trích câu cảnh báo) và telemetry dev ghi nhận **49/150 file** lỗi `CV_NO_TEXT_LAYER` (trong tổng số 50/150 file lỗi = 33,3%). |
| **Tiến độ** | 3,0 | 3–3 | 6 luồng code chính và bộ eval đã hoàn thành, nhưng `Deliverables Checklist` trong `P-113/README.md` còn trống **Live URL, Video Demo, Pitch Deck, `JOURNAL.md`, `WORKLOG.md`**. |
| **Tinh thần team** | 4,0 | 4–4 | Đội ngũ kỹ thuật P-113 (4 thành viên) phối hợp tốt qua các nhánh riêng (`tungdev`, `thanhDev`, `quyendev`, `minhdev`) và chủ động tách scope code để tránh xung đột khi merge. |
| **Tốc độ ra sản phẩm** | 2,0 | 2–2 | Tính năng local chạy nhanh, nhưng đưa bản sửa tới tay người dùng thử còn chậm: `docker-compose.yml` chưa có `interview_worker`, telemetry dev có **49,6% job Vòng 2 lỗi** do cấu hình `.env` / timeout và chưa có Live URL. |

**Chỗ điểm lệch nhiều nhất và điều rút ra:** Vì nhóm AntiMixue thực hiện Day 25 với 1 thành viên nên không có chênh lệch giữa nhiều người chấm trong cùng một khía cạnh; khoảng cách lớn nhất nằm giữa **Chất lượng AI / Tinh thần team (4/5)** và **Tốc độ ra sản phẩm (2/5)** (chênh **2 điểm**). Đối chiếu thực tế cho thấy độ vênh lớn giữa tốc độ phát triển/test trên máy dev với khả năng đưa sản phẩm đến tay người dùng thật (thiếu service worker trong Docker Compose, thiếu validate biến `INTERVIEW_LLM_*` lúc khởi động và chưa có Live URL staging). Do đó cần chuyển trọng tâm 30 ngày tới từ thêm tính năng sang ổn định triển khai và chạy pilot với HR thật.

## Kế hoạch 30 ngày

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| **1. Ổn định triển khai & worker Vòng 2** *(nâng Tốc độ ra sản phẩm)* | Đưa `interview_worker` vào `docker-compose.yml`, thêm kiểm tra hợp lệ `INTERVIEW_LLM_*` khi khởi động app và deploy bản staging có Live URL. | **Tùng & Minh** *(đội kỹ thuật P-113)* | Có Live URL hoạt động ổn định cả Vòng 1 + Vòng 2; tỉ lệ job Vòng 2 thành công trên staging đạt **≥ 95%** trong 7 ngày thử nghiệm. |
| **2. Khắc phục lỗi TC12 & hỗ trợ CV scan** *(nâng Chất lượng AI)* | Áp dụng bản sửa prompt `prompts/interview_planner.md` cho hồ sơ có cảnh báo (`TC12`); thêm cảnh báo rõ trên UI và tách danh sách file `CV_NO_TEXT_LAYER`. | **Thành & Minh** *(đội kỹ thuật P-113)* | Chạy lại `eval/interview_round2` đạt **12/12 PASS** cả 3 lượt; UI hiển thị cảnh báo rõ để Recruiter xử lý thủ công file scan không bị sót. |
| **3. Pilot với người dùng thật & khóa bộ bàn giao** *(đẩy Tiến độ)* | Tổ chức dùng thử theo `docs/huong-dan-dung-thu-va-xin-feedback.docx` với 3–5 Recruiter/HR mẫu; hoàn thiện `WORKLOG.md`, `JOURNAL.md`, Pitch Deck và Video Demo. | **Nguyễn Mạnh Quyền** *(cùng đội P-113)* | Thu được tối thiểu **3 phiếu phản hồi thực tế** (gồm tỉ lệ đồng thuận HITL & thời gian duyệt) và hoàn thành **100% Deliverables Checklist** của `P-113`. |

- **Một năng lực cần nâng cho một vai trò:** **Fullstack / HITL Lead (Nguyễn Mạnh Quyền)** trên trục **Business** — nâng từ **L1 (AI Literate)** lên **L2 (AI Practitioner)** thông qua hoạt động thiết kế bộ chỉ số đo giá trị nghiệp vụ cho pilot (thời gian sàng lọc thực tế/đợt, tỉ lệ HR Manager đồng ý với đề xuất của Recruiter/AI) và trực tiếp phỏng vấn thu thập phản hồi người dùng thử.
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Hỗ trợ DevOps / AI Product Ops (kiêm nhiệm hoặc cố vấn kỹ thuật trong 30 ngày)** — vì đội phát triển P-113 hiện toàn kỹ sư code tính năng, đang thiếu đầu mối chuyên trách đóng gói staging/Live URL, giám sát worker Vòng 2 và điều phối phản hồi từ người dùng thử HR.
