# Day 25 · Team & Stakeholder Management

**Lab K5 về quản lý stakeholder và tổ chức đội ngũ AI.** Nhóm sử dụng dự án của mình để xác định ai quyết định, ai dùng sản phẩm, ai chịu trách nhiệm khi AI gặp sự cố và team cần bổ sung vai trò nào.

> Nhóm commit **mọi file hoặc ảnh sản phẩm vào repo trên GitHub**, sau đó **mỗi cá nhân nộp link repo trên LMS**. Buổi này không yêu cầu trình bày. Quy cách từng bài có trong bảng bên dưới.

**Hình thức: bài nhóm.** Trưởng nhóm fork repo đề bài về GitHub và dùng fork đó cho cả nhóm. Điền đầy đủ thành viên và phần việc trong [TEAM.md](TEAM.md).

**Quy mô nhóm gợi ý** · Nếu lập nhóm mới, nên có **3–5 người**. Với 4 người, nhóm có thể chia đầu việc theo bốn checkpoint rồi cùng rà bài. Nếu đã có nhóm dự án, tiếp tục làm cùng nhóm đó. Đây là gợi ý tổ chức cho buổi lab.

## Mục tiêu

- Phân loại stakeholder theo mức ảnh hưởng và quan tâm, rồi chọn cách làm việc phù hợp với từng người quan trọng.
- Đề xuất một quyết định bằng pitch kết luận trước và phân rõ trách nhiệm bằng RACI.
- Chọn cấu trúc đội ngũ phù hợp với giai đoạn dự án và xếp thứ tự bổ sung ba vị trí.
- Dùng điểm Team Health để chốt 2–3 việc cải thiện trong 30 ngày.

## Chuẩn bị dự án của nhóm

| Thông tin | Nhóm điền |
| --- | --- |
| Tên nhóm | AntiMixue |
| Dự án và việc AI hỗ trợ | **P-113 ScreeningAI (BO-01)**: AI Agent bóc tách tiêu chí JD, sàng lọc CV ẩn danh có giải thích (XAI) theo quy trình duyệt con người (HITL Maker–Checker) và sinh kế hoạch phỏng vấn Vòng 2 cá nhân hóa. |
| Người dùng trực tiếp và người có quyền quyết định | **Người dùng trực tiếp:** Recruiter (Maker) và HR Manager (Checker). **Người có quyền quyết định:** HR Manager (chốt shortlist/mở PII), Trưởng bộ phận Nhân sự / HR Director (duyệt triển khai chính thức), Phụ trách Bảo mật/DPO (duyệt tuân thủ dữ liệu ứng viên). |
| Giai đoạn hiện tại | Đang thử nghiệm (MVP đã hoàn thành các luồng chính & bộ eval Vòng 1–2, chuẩn bị chạy pilot với người dùng thật). |
| Vấn đề cần xử lý tiếp | Chốt phạm vi chạy pilot có kiểm soát với HR, khắc phục lỗi sinh kế hoạch khi CV có cảnh báo bất thường (TC12), xử lý tỉ lệ CV scan thiếu lớp text (`CV_NO_TEXT_LAYER`: 49/150 file ở môi trường dev) và hoàn tất deploy/worker Vòng 2. |
| Thành viên và đóng góp | [Thông tin nhóm](TEAM.md) |

Ghi số liệu đã đo kèm nguồn hoặc bối cảnh đo. Với điều chưa biết, ghi giả định và cách xác minh. Mở [hướng dẫn thực hành](docs/huong-dan-thuc-hanh.md) để làm từng bước và dùng [bài mẫu xuyên suốt](docs/vi-du-xuyen-suot.md) khi cần xem một đầu ra đã điền.

## Lịch thực hành và sản phẩm

Setup lúc **11:00 trưa, giờ Việt Nam (UTC+7)**. Bốn bài chính chạy từ 11:05 đến 12:35, sau đó có 10 phút tổng kết. [Xem lịch chi tiết từng bước](CHECKPOINTS.md)

| Mốc | Bài và cách làm | Sản phẩm nộp | Điểm |
| --- | --- | --- | ---: |
| 11:05–11:25 | [1. Stakeholder](report/team/01-stakeholder.md) · 5 phút cá nhân, 15 phút nhóm | 1 ảnh hoặc 1 trang gồm ma trận bốn nhóm và chiến lược cho người quan trọng | 20 |
| 11:25–11:55 | [2. Pitch + RACI](report/team/02-pitch-raci.md) · 15 phút nhóm, 5 phút cá nhân, 10 phút nhóm | Mối lo, pitch chính tối đa nửa trang, phản biện và câu trả lời, RACI 5–6 dòng | 25 |
| 11:55–12:15 | [3. Thiết kế AI team](report/team/03-ai-team.md) · 20 phút nhóm | 1 trang hoặc 1 slide gồm sơ đồ team và thứ tự bổ sung ba vị trí | 25 |
| 12:15–12:35 | [4. Team Health & Growth Plan](report/team/04-team-health-growth.md) · 5 phút cá nhân, 10 phút nhóm, 5 phút viết | 1 trang gồm hiện trạng, 2–3 điều cần cải thiện và việc làm trong 30 ngày | 20 |
| Cả buổi | Tham gia và đóng góp, gồm bài tập nhỏ | Theo hoạt động trong buổi | 10 |
| | **Tổng** | | **100** |

## Làm theo thứ tự

1. **Lập bản đồ stakeholder.** Mỗi người liệt kê ít nhất sáu stakeholder. Nhóm thống nhất vị trí trong ma trận, thái độ và được/mất. Chọn hai Champion và hai người thận trọng hoặc Blocker nếu xác định được. Ghi mối lo, hành động và thời điểm cho từng người ưu tiên.
2. **Chốt một đề xuất và người chịu trách nhiệm.** Chọn một stakeholder chính rồi viết theo thứ tự kết luận → lý do → bằng chứng → việc cần quyết định. Chuẩn bị một câu trả lời phản biện. Mỗi người viết thêm một pitch ba câu cho stakeholder khác. RACI phải có dòng tạm dừng hệ thống và xin quyết định dùng chính thức, mỗi dòng đúng một A và ít nhất một R.
3. **Vẽ đội ngũ quanh nhu cầu dự án.** Chọn tập trung, nhúng hoặc kết hợp. Nêu riêng loại team theo Team Topologies và mục tiêu team sở hữu. Ghi vai trò đã có, vai trò còn thiếu ở hiện tại và trong sáu tháng. Với ba vị trí ưu tiên, ghi cách bổ sung và lý do xếp thứ tự.
4. **Đổi điểm Team Health thành việc làm.** Mỗi thành viên chấm từ 1 đến 5 cho chất lượng AI, tiến độ, tinh thần team và tốc độ ra sản phẩm. Bàn chỗ lệch nhiều nhất rồi chọn một năng lực cần nâng cho một vai trò và một vị trí cần tuyển hoặc hỗ trợ. Chốt 2–3 việc trong 30 ngày.

## Tra cứu trong repo

| Cần làm gì | Mở ở đâu |
| --- | --- |
| Tra khái niệm, cách điền và câu hỏi tự kiểm | [Mục lục tài liệu](docs/README.md) |
| Xem bốn bài cùng áp dụng trên một tình huống | [Ví dụ agent tóm tắt báo cáo](docs/vi-du-xuyen-suot.md) |
| Canh thời gian từng bước | [CHECKPOINTS.md](CHECKPOINTS.md) |
| Ghi pitch hoặc điểm cá nhân trong lúc làm | [Pitch cá nhân](report/working/02-pitch-ca-nhan.md) · [Điểm Team Health](report/working/04-diem-ca-nhan.md) |
| Kiểm tra nguyên tắc, điểm và cách nộp | [RULES.md](RULES.md) · [RUBRIC.md](RUBRIC.md) · [SUBMISSION.md](SUBMISSION.md) |

## Nộp link GitHub trên LMS

Trưởng nhóm đặt tên fork theo mẫu `K5-<Level/Lop>-Track1-DAY25-<TenNhom>-Team-Stakeholder-Management`, rồi đẩy bài lên GitHub. **Mỗi cá nhân** tự dán link fork đó vào **Lab Submission của Day 25** trước **23:59 ngày làm lab, giờ Việt Nam (UTC+7)**; key coach có thể gia hạn tối đa 48 giờ. [Mẫu link và hướng dẫn nộp](SUBMISSION.md#nộp-trên-github-và-lms)

## Trước khi gửi

- [ ] Bài 1 có bốn ô ma trận và chiến lược với hành động cụ thể.
- [ ] Bài 2 có mối lo, pitch vừa giới hạn, phản biện và hai dòng RACI bắt buộc.
- [ ] Bài 3 có sơ đồ, khoảng trống vai trò và thứ tự ba vị trí.
- [ ] Bài 4 có bốn điểm Team Health và kế hoạch 30 ngày gói trong một trang.
- [ ] Mọi file hoặc ảnh sản phẩm đã nằm trong repo.
- [ ] Đã điền đầy đủ TEAM.md và đẩy commit cuối.
- [ ] Mỗi cá nhân đã tự nộp link fork của trưởng nhóm trên LMS trước hạn.
