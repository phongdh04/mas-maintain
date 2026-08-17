# Logical Architecture

## Thành phần

```mermaid
flowchart TD
    U[Task / Bug / Change Request] --> O[Workflow Orchestrator]
    O --> E[Evidence Investigator]
    E --> G1{Evidence Gate}
    G1 -->|Chưa đủ| E
    G1 -->|Đủ| R[Codebase Cartographer]
    G1 -->|Đủ| K[Project Knowledge Curator]
    R --> G0{Context Readiness Gate}
    K --> G0
    E --> G0
    G0 -->|Thiếu context| R
    G0 -->|Thiếu tài liệu| K
    G0 -->|Đủ| B[Business Impact Analyst]
    G0 -->|Đủ| S[Solution Architect]
    S <--> J[Senior Java Maintainer]
    S <--> F[Senior Vue 2 Maintainer]
    B <--> S
    B --> D[Joint Decision Package]
    S --> D
    D --> P[Phase & Scope Guardian]
    P --> G2{Human Approval}
    G2 -->|Từ chối / hoãn| O
    G2 -->|Chấp nhận| I[Approved Implementation]
    I --> J
    I --> F
    J --> V[Verification Agent]
    F --> V
    V --> C[Customer Communication Consultant]
```

## Blackboard state

Các agent không sở hữu trạng thái riêng biệt làm nguồn sự thật. Orchestrator quản lý một case state dùng chung, được kiểm soát bằng schema và phiên bản.

Artifact chính:

- Case record
- Evidence package
- Repository context package
- Project context package
- Context readiness report
- Business assessment
- Technical assessment
- Deliberation record
- Solution options
- Phase review
- Approval record
- Change manifest
- Verification report
- Customer report

## Quyền truy cập

| Giai đoạn | Java/Vue agent | Các agent còn lại |
|---|---|---|
| Trước approval | Chỉ đọc | Chỉ đọc |
| Sau approval | Chỉ sửa approved scope | Chỉ đọc |
| Khi phát hiện scope mới | Dừng sửa | Orchestrator mở lại review |

## Phân chia trách nhiệm đọc context

| Nguồn | Agent chịu trách nhiệm chính | Agent deep-dive/sử dụng |
|---|---|---|
| Log, screenshot, request/response | Evidence Investigator | Tất cả agent phân tích |
| Inventory và cấu trúc toàn repository | Codebase Cartographer | Architect, Java, Vue 2 |
| Java source chi tiết | Senior Java Maintainer | Solution Architect |
| Vue 2 source chi tiết | Senior Vue 2 Maintainer | Solution Architect |
| Issue, acceptance criteria và requirement | Project Knowledge Curator | Business, Architect |
| Solution document và ADR | Project Knowledge Curator | Architect, Phase Guardian |
| Phase/release plan | Project Knowledge Curator | Phase Guardian |

Codebase Cartographer lập bản đồ rộng; Java/Vue 2 agent đọc sâu phần liên quan. Không agent nào được tuyên bố “không bỏ sót” nếu chưa cung cấp coverage và known gaps.

## Ranh giới runtime

Runtime sau này cần tách năm lớp:

1. Orchestration: state machine, routing, retry và stopping condition.
2. Agent execution: prompt, tool policy và structured output.
3. Artifact store: version, audit log và evidence linkage.
4. Approval interface: hiển thị decision package và ghi nhận quyết định con người.
5. Indexing/retrieval: repository symbol/dependency index và document metadata/version index.
