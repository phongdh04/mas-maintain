# Maintenance Workflow

## Trạng thái

```text
RECEIVED
EVIDENCE_COLLECTING
EVIDENCE_BLOCKED | EVIDENCE_READY
CONTEXT_COLLECTING
CONTEXT_BLOCKED | CONTEXT_READY
ANALYZING
DELIBERATING
SOLUTION_OPTIONS_READY
PHASE_REVIEWED
AWAITING_HUMAN_APPROVAL
REJECTED | DEFERRED | APPROVED
IMPLEMENTING
SCOPE_CHANGE_REQUESTED
VERIFYING
VERIFICATION_FAILED | VERIFIED
DOCUMENTING
COMPLETED
```

## Các gate

1. Evidence Gate: đủ expected/actual, môi trường, nguồn và khả năng tái hiện.
2. Context Readiness Gate: có Repository Context, Project Context, coverage và known gaps.
3. Analysis Gate: root cause có confidence và evidence phù hợp.
4. Deliberation Gate: business/technical impact và bất đồng đã được ghi nhận.
5. Phase Gate: solution phù hợp phase hoặc đã được tách phase.
6. Human Approval Gate: có approval record trước khi sửa.
7. Scope Gate: change manifest không vượt approved scope.
8. Verification Gate: có evidence sau sửa và regression result.
9. Documentation Gate: đúng quyết định, ngắn và dễ hiểu.

## Kết quả phase review

- `ACCEPT_CURRENT_PHASE`
- `ACCEPT_WITH_SCOPE_REDUCTION`
- `SPLIT_INTO_MULTIPLE_PHASES`
- `DEFER_TO_LATER_PHASE`
- `REJECT`
- `NEED_HUMAN_DECISION`

## Dừng và quay lại

- Evidence thiếu: quay lại `EVIDENCE_COLLECTING`.
- Repository/tài liệu context thiếu: quay lại `CONTEXT_COLLECTING`.
- Root cause chưa chắc chắn: bổ sung evidence hoặc thử nghiệm chẩn đoán.
- Bất đồng chưa giải quyết: chuyển `AWAITING_HUMAN_APPROVAL` với dissent record.
- Scope thay đổi khi implement: dừng và quay về `PHASE_REVIEWED`.
- Verification thất bại: tạo evidence mới rồi quay về `ANALYZING`.
