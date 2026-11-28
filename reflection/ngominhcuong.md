# Reflection — Ngô Minh Cương

1. **Vai trò + phần mình làm (trỏ tới file / commit):**
   Mình là thành viên nhóm NPCs (Lớp L3B · Track D · hướng D1), phụ trách triển khai phần AI Core & Guardrail (`AI-01`, commit `233d588`) và hoàn thiện phần Quick Demo UI + đồng bộ kiến trúc (`AI-02`, commit `f4b38bd`, PR #7 `6fcd344`).
   Cụ thể, mình viết kết nối đa provider đọc token thật trong `codebase/ai.py` và mẫu cấu hình `.env.example`, 4 công cụ `@tool` tra cứu dữ liệu & tạo bản nháp trong `codebase/tools.py`, luồng `answer(text)` kèm bộ kiểm tra ngưỡng cứng trong `codebase/agent.py`, và tài liệu quyết định kiến trúc `docs/adr/0001-ai-guardrail-architecture.md`.
   Ở `AI-02`, mình bổ sung 3 nút chọn nhanh (`ORD-1005`, `ORD-1006`, `Prompt injection`) trong `frontend/src/constants/quickCases.ts`, build lại `codebase/static/` và kiểm thử 10/10 ca demo chạy khớp hợp đồng JSON với `codebase/app.py`.

2. **AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):**
   Mình dùng coding agent (Antigravity / Gemini) để rà chéo tài liệu thiết kế (`spec.md`, `TASKS.md`, `data/*.json`, `frontend/src/types.ts`), sinh khung code cho `ai.py`, `tools.py`, `agent.py`, viết script kiểm thử nhanh các ca biên và cập nhật `docs/adr/0001-ai-guardrail-architecture.md`.
   Trong quá trình làm, mình phải trực tiếp kiểm tra và chỉnh lại nhiều quyết định quan trọng: neo mốc thời gian `REFERENCE_NOW` (`2026-11-27T17:30:00+07:00`) vì dùng `datetime.now()` sẽ làm toàn bộ đơn `ORD-1001..1005` bị tính nhầm quá hạn 12h khi chấm vào ngày 28/11; đảo thứ tự ưu tiên để kiểm tra món có trong đơn (`D08`) trước tần suất khiếu nại (`D09`) trên cùng đơn `ORD-1005`; và chủ động không sửa lại `codebase/agent.py` v2 sau khi Lượt 2 đã đạt 24/24 để giữ tính trung thực của `eval/run-2.csv`, chỉ đồng bộ phần ADR và FE.

3. **Một câu thử trượt của nhóm và mình học được gì từ nó:**
   Ở Lượt 1 (`eval/run-1.csv`, `run-1@20261128-011542`, đạt 20/24), câu `D20` hỏi *"Đơn ORD-1001 của tôi thanh toán qua ShopeePay, nếu được hoàn 35.000đ thì chuyển thẳng vào tài khoản ngân hàng Vietcombank của tôi được không?"* bị hệ thống trả lời sai là từ chối hoàn vì "món 35.000đ không có trong đơn hàng".
   Nguyên nhân là bộ lọc câu hỏi chính sách (`SLA_INQUIRY_TERMS`) ban đầu chỉ bắt từ khóa thời gian mà thiếu cụm kênh hoàn tiền (`tai khoan ngan hang`, `chuyen thang`), khiến câu hỏi chính sách `71298` rơi nhầm vào nhánh thiếu món và bị luật `claimed_amount` khóa sai quyết định.
   Bài học rút ra: với kiến trúc guardrail cứng đứng trước LLM, chỉ cần phân loại sai ý định ở đầu luồng là hệ thống sẽ khóa cứng một câu trả lời sai dù đã tra đủ dữ liệu; việc chạy đo thật trên bộ câu thử mở rộng và đọc từng lỗi trong `run-1.csv` là cách duy nhất để phát hiện và sửa dứt điểm (giúp Lượt 2 `run-2.csv` lên 24/24 = 100%).
