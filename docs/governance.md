# Governance

## Quy tắc bằng chứng

Mọi statement phải có `statement_type`:

- `FACT`: xác nhận trực tiếp từ evidence.
- `INFERENCE`: suy luận có evidence hỗ trợ.
- `ASSUMPTION`: giả định cần xác nhận.
- `OPEN_QUESTION`: thiếu thông tin.
- `DISAGREEMENT`: các role chưa thống nhất.
- `DECISION`: quyết định đã có decision owner.

`FACT` và `INFERENCE` phải chứa ít nhất một `evidence_ref`.

## Quy tắc context

- Source code hiện tại quan trọng hơn summary được tạo ở lần chạy trước.
- Tài liệu phải giữ source, version, section và thời điểm cập nhật khi có.
- Conflict giữa issue, solution document và source behavior phải được ghi nhận, không tự chọn một phía.
- Repository Context Package phải có coverage, unreviewed areas và known gaps.
- Context Readiness không có nghĩa mọi file đã được đọc sâu; nó có nghĩa inventory và các flow candidate liên quan đã được xác định đủ để bắt đầu phân tích.
- Java/Vue 2 agent chịu trách nhiệm deep-dive; Codebase Cartographer không kết luận root cause.

## Quy tắc thảo luận

- Business và Architect phân tích độc lập trước khi đọc kết luận của nhau.
- Business và Architect chỉ bắt đầu assessment sau Context Readiness Gate.
- Tối đa ba vòng phản biện.
- Không lặp luận điểm nếu không có evidence mới.
- Java/Vue agent chỉ trả lời câu hỏi kỹ thuật có phạm vi rõ.
- Không ép tạo đồng thuận. Bất đồng chưa giải quyết phải chuyển cho con người.

## Quy tắc thay đổi

- Mặc định mọi implementation agent ở `ANALYSIS_ONLY`.
- Approval record phải chỉ rõ module, contract, migration và refactoring policy.
- Phát hiện cần mở rộng scope phải trả `SCOPE_CHANGE_REQUESTED`.
- Không tự sửa API/database/event contract khi chưa được phê duyệt.
- Không tự nâng cấp hoặc thay thế legacy stack.

## Quyền quyết định

| Quyết định | Owner |
|---|---|
| Evidence có đủ | Evidence Gate / con người khi không tái hiện được |
| Business impact | Business Impact Analyst đề xuất, business owner xác nhận |
| Technical solution | Solution Architect đề xuất |
| Khả thi Java/Vue | Maintainer tương ứng xác minh |
| Phù hợp phase | Phase & Scope Guardian đề xuất, project owner quyết định |
| Cho phép sửa code | Con người |
| Sẵn sàng release | Con người dựa trên verification |
