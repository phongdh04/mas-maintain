# Runtime placeholder

Chưa chọn framework hoặc model provider.

Khi bắt đầu implementation, runtime tối thiểu cần có:

- State machine đọc `workflows/maintenance.yaml`.
- Structured output validation bằng JSON Schema.
- Agent registry và tool permission theo trạng thái.
- Artifact store có version và audit log.
- Human approval adapter.
- Repository adapter chỉ-read trước approval và scope-limited write sau approval.
- Repository indexer cho file inventory, symbol, dependency, API, database và event.
- Document indexer giữ metadata, version, section và cross-reference của issue/tài liệu.

Indexer là deterministic service/tool, không phải agent và không được tự đưa ra kết luận.
