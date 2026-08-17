# Product Vision

## Vấn đề

Trong bảo trì phần mềm, một phương án sửa có thể đúng về kỹ thuật nhưng gây ảnh hưởng nghiệp vụ, sửa lan hoặc không phù hợp phase hiện tại. Việc thiếu evidence và thiếu ranh giới quyết định làm tăng nguy cơ regression và khiến tài liệu gửi khách hàng khó hiểu.

## Mục tiêu

MAS Code Flow hỗ trợ team:

- Chứng minh lỗi trước khi đề xuất sửa.
- Lập bản đồ source base và tài liệu dự án trước khi phân tích solution.
- Đánh giá đồng thời ảnh hưởng nghiệp vụ và kỹ thuật.
- Cho Business Impact Analyst và Solution Architect phản biện có cấu trúc.
- Kiểm tra solution theo phase, scope, compatibility và rollback.
- Chỉ cho phép sửa code sau khi con người phê duyệt.
- Tạo tài liệu ngắn, đúng sự thật và dễ hiểu cho khách hàng non-tech.

## Ngoài phạm vi MVP

- Tự động merge hoặc deploy production.
- Tự quyết định business rule khi chưa có nguồn xác nhận.
- Tự động hiện đại hóa Java/Vue 2 stack.
- Tự ý thay public API, database hoặc event contract.
- Thay thế hoàn toàn bước phê duyệt của con người.

## Chỉ số thành công ban đầu

- 100% thay đổi code có approval record.
- 100% kết luận root cause có evidence reference hoặc được đánh dấu là inference.
- 100% context package có coverage và known gaps.
- Không có thay đổi ngoài approved scope trong test cases.
- Người non-tech đọc tài liệu một lần và trả lời được sáu câu hỏi trong readability checklist.
