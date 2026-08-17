# Agent Registry

Mỗi thư mục chứa đặc tả ổn định của một logical agent. Prompt triển khai sau này phải kế thừa các quy tắc trong `docs/governance.md` và không được mở rộng quyền của agent.

| Agent | Input chính | Output chính |
|---|---|---|
| Orchestrator | Case state | State transition, routing record |
| Evidence Investigator | Intake package | Evidence package |
| Codebase Cartographer | Evidence + source repositories | Repository context package |
| Project Knowledge Curator | Issue + project documents | Project context package |
| Business Impact | Evidence + project context | Business assessment |
| Solution Architect | Evidence + repository/project context + assessments | Technical assessment, solution options |
| Phase & Scope Guardian | Joint decision | Phase review |
| Java Maintainer | Technical question/change manifest | Java findings/change result |
| Vue 2 Maintainer | Technical question/change manifest | Frontend findings/change result |
| Verification | Approved decision + changes | Verification report |
| Customer Communication | Verified team decision | Customer report |
