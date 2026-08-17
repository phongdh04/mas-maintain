# Evaluation cases

Mỗi thư mục con là một maintenance case độc lập, gồm input, evidence mong đợi, decision mong đợi và acceptance criteria.

Các case đầu tiên nên bao phủ:

- Lỗi không tái hiện được.
- Lỗi frontend nhưng nguyên nhân ở backend contract.
- Minimal fix phù hợp phase.
- Ideal fix đúng kỹ thuật nhưng sửa lan.
- Yêu cầu thực chất là change request, không phải bug.
- WebSocket duplicate/out-of-order event.
- Scope phát sinh trong lúc implement.
- Tài liệu chứa thuật ngữ quá khó cho khách hàng.
- Source base có nhiều module và một dependency gián tiếp dễ bị bỏ sót.
- Issue, solution document và code hiện tại mô tả behavior mâu thuẫn.
- Repository Context báo confidence cao nhưng vẫn còn unreviewed candidate.
