# MAS Code Flow

Multi-agent system hỗ trợ bảo trì hệ thống theo nguyên tắc **evidence first, approval before code**.

Hệ thống tiếp nhận bug/change request, thu thập bằng chứng, cho các vai trò nghiệp vụ và kỹ thuật thảo luận phương án, kiểm tra độ phù hợp với phase dự án, rồi mới cho phép sửa code. Kết quả cuối cùng được chuyển thành tài liệu tiếng Việt ngắn và dễ hiểu cho khách hàng non-tech.

## Nguyên tắc bắt buộc

- Source code, log, ticket và tài liệu dự án là nguồn sự thật.
- Phân biệt `FACT`, `INFERENCE`, `ASSUMPTION`, `OPEN_QUESTION`, `DISAGREEMENT` và `DECISION`.
- Không sửa code trước khi qua Human Approval Gate.
- Java/Vue 2 agent mặc định chạy ở `ANALYSIS_ONLY`.
- Phương án tốt về kỹ thuật vẫn có thể bị hoãn nếu không phù hợp phase.
- Mọi thay đổi ngoài approved scope phải dừng và xin phê duyệt lại.
- Tài liệu khách hàng không được che giấu rủi ro hoặc tự phát minh thông tin.

## 11 logical agent

1. Workflow Orchestrator
2. Evidence Investigator
3. Codebase Cartographer
4. Project Knowledge Curator
5. Business Impact Analyst
6. Solution Architect
7. Phase & Scope Guardian
8. Senior Java Maintainer
9. Senior Vue 2 Maintainer
10. Verification Agent
11. Customer Communication Consultant

## Luồng chính

```text
Intake
  -> Evidence collection
  -> Evidence gate
  -> Repository and project context collection
  -> Context readiness gate
  -> Independent business/technical analysis
  -> Business-architecture deliberation
  -> Java/Vue 2 technical consultation
  -> Joint solution options
  -> Phase & scope review
  -> Human approval
  -> Implementation
  -> Verification
  -> Customer communication
```

## Cấu trúc

- `agents/`: nhiệm vụ, quyền hạn và output của từng agent.
- `docs/`: vision, kiến trúc, workflow và governance.
- `schemas/`: hợp đồng dữ liệu giữa các agent.
- `workflows/`: state machine độc lập framework.
- `templates/`: mẫu artifact và tài liệu khách hàng.
- `evaluations/`: checklist đánh giá chất lượng.
- `src/`: vị trí dành cho runtime sau khi chọn framework.
- `tests/cases/`: các case bảo trì dùng để đánh giá MAS.

## Trạng thái hiện tại

Đây là skeleton specification-first. Chưa có model provider, orchestrator runtime hoặc quyền sửa source repository.
# mas-maintain
# mas-maintain
