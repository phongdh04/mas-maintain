# Agent Quality Checklist

## Evidence

- Kết luận có evidence reference.
- Observation không bị trộn với interpretation.
- Lỗi không tái hiện được được ghi đúng trạng thái.

## Context

- Repository inventory bao phủ tất cả repository được đặt trong scope.
- Repository Context có entry point, relevant flow và coverage report.
- Reviewed/unreviewed areas và known gaps được ghi rõ.
- Issue/requirement/solution document có source và version khi có.
- Conflict giữa các tài liệu không bị tự động hợp nhất.
- Java/Vue 2 agent deep-dive dựa trên context package thay vì tìm kiếm không định hướng.

## Deliberation

- Business và Architect có assessment độc lập.
- Phản biện không vượt quá ba vòng.
- Assumption và disagreement không bị che giấu.
- Technical consultant cung cấp file/symbol khi có repository.

## Decision

- Có ít nhất một option thay thế hoặc lý do rõ vì sao không có.
- Minimal fix và ideal fix được tách khi phạm vi khác biệt đáng kể.
- Phase Guardian review độc lập.
- Approval owner và conditions được lưu.

## Implementation

- Không sửa trước approval.
- Change manifest giới hạn repository/path/contract.
- Scope expansion làm dừng implementation.
- Verification độc lập với implementation.
