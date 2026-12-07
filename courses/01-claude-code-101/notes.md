# 01 · Claude Code 101

- Nguồn: https://anthropic.skilljar.com/claude-code-101 (bản Coursera: https://www.coursera.org/learn/claude-code-101)
- Ngày học: 2026-12-07
- Trạng thái: 🟨 (khung từ curriculum công khai + docs Claude Code; chờ Tom bổ sung ghi chú riêng khi học)

Khoá ~2h, 4 module. Phần lớn là nền tảng; note dưới chỉ giữ phần có giá trị vận hành cho AI-native SDLC.

## Ghi chép theo module

### Module 1: What is Claude Code / How it works
- **Agentic loop:** gather context → act (tool call) → verify → lặp đến khi xong hoặc cần người. Khác chat tool ở chỗ model tự chọn tool, tự đọc output, tự sửa. Hệ quả: chất lượng phụ thuộc vào *khả năng tự verify* (test, lint, typecheck chạy được) nhiều hơn prompt.
- **Context window là tài nguyên khan hiếm nhất.** Mọi thứ cùng ở trong một window: system prompt, CLAUDE.md, tool definitions (kể cả MCP), file đã đọc, tool output. Output dài (log, test fail dump) ăn context nhanh hơn code.
- **Tools + permissions:** Read/Grep/Glob (read-only, không hỏi), Edit/Write, Bash, WebFetch, MCP tools. Mỗi tool có permission riêng; read-only mặc định cho phép, ghi file và Bash phải được duyệt trừ khi có rule allow.

### Module 2: Install & first prompt
- Surfaces: terminal CLI, VS Code / JetBrains extension, Claude Desktop, web (cloud session). Cùng engine, khác nơi chạy: web/cloud chạy trong container tạm → phù hợp task async, không phù hợp task cần secret/local service.
- **Permission modes** (Shift+Tab để cycle):
  - `default`: hỏi trước khi Edit/Bash.
  - `acceptEdits` (auto-accept): tự sửa file, Bash vẫn hỏi.
  - `plan`: chỉ đọc + đề xuất plan, không sửa gì cho tới khi duyệt plan.
  - `bypassPermissions`: bỏ hết hỏi, chỉ dùng trong sandbox/container cô lập.
- Rule allow/deny/ask khai báo trong `settings.json` (`permissions.allow`, `permissions.deny`), dạng `Bash(npm run test:*)`, `Edit(src/**)`, `Read(./.env)`. Thứ tự ưu tiên: managed (org) > CLI args > `.claude/settings.local.json` > `.claude/settings.json` (commit) > `~/.claude/settings.json`. Deny thắng allow.

### Module 3: Daily workflows
- **Explore → Plan → Code → Commit:**
  1. Explore: cho đọc file liên quan, cấm code ("đừng sửa gì").
  2. Plan: Plan Mode, yêu cầu plan có danh sách file sẽ đổi + cách verify. Đây là điểm review rẻ nhất.
  3. Code: implement theo plan, tự chạy test để verify.
  4. Commit: để Claude viết commit message / mở PR.
  → Đây chính là khung của `intent.md → spec.md → implement` trong lộ trình; Plan Mode là Approval Gate tự nhiên đầu tiên.
- **Context management:**
  - `/context`: xem breakdown token (system, tools, MCP, memory files, messages). Dùng để phát hiện MCP server hoặc CLAUDE.md quá nặng.
  - `/compact [hướng dẫn]`: tóm tắt hội thoại, giữ lại phần chỉ định (vd. "giữ quyết định kiến trúc và danh sách file đã sửa"). Auto-compact chạy khi gần đầy; chất lượng giảm sau nhiều lần compact.
  - `/clear`: reset hẳn. Dùng giữa 2 task không liên quan; rẻ và sạch hơn compact.
  - Esc để dừng giữa chừng, Esc Esc / `/rewind` để quay lại checkpoint (code + hội thoại).
  - Nguyên tắc: một task một session; trạng thái cần giữ qua session thì ghi ra file (spec, plan, TODO), không dựa vào memory hội thoại.
- **Code review:** cho Claude review diff/PR với checklist cụ thể; `/review`, `/security-review`; tích hợp GitHub (`/install-github-app`, mention `@claude` trên PR). Review bởi một session/context *khác* với session đã viết code để tránh tự xác nhận.

### Module 4: Customizing Claude Code
- **CLAUDE.md** (memory, load mỗi session):
  - Vị trí: `~/.claude/CLAUDE.md` (cá nhân, mọi project) · `./CLAUDE.md` (team, commit) · `./CLAUDE.local.md` (cá nhân, gitignore) · `<subdir>/CLAUDE.md` (load khi Claude làm việc trong subdir đó).
  - Import file khác bằng `@path/to/file`. `/init` sinh bản đầu, `/memory` để sửa.
  - Nên chứa: commands (build/test/lint, chạy 1 test), kiến trúc & ranh giới module, convention không suy ra được từ code, những điều *cấm*. Không nên chứa: thứ linter đã enforce, tài liệu dài (link/`@import` thay vì paste).
  - Ngắn và cụ thể. Mỗi dòng tốn token *mọi* session; rule mơ hồ bị bỏ qua.
- **Subagents** (`.claude/agents/<name>.md`, frontmatter `name`, `description`, `tools`, `model`): chạy trong context riêng, chỉ trả summary về main → giữ main context sạch. Hợp cho task đọc nhiều/trả ít (research, review, chạy test và tóm tắt lỗi). `description` quyết định khi nào main agent tự delegate.
- **Skills** (`.claude/skills/<name>/SKILL.md`): đóng gói quy trình + script + tài liệu; chỉ `name`/`description` nằm sẵn trong context, nội dung load khi cần (progressive disclosure) → rẻ hơn nhồi vào CLAUDE.md.
- **MCP:** `claude mcp add ...`; scope `local` / `project` (`.mcp.json`, commit) / `user`. Mỗi server thêm tool definitions vào context và mở thêm bề mặt quyền.
- **Hooks** (khai báo trong `settings.json` → `hooks`): lệnh shell chạy *deterministic* tại các event: `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `Stop`, `SubagentStop`, `Notification`, `SessionStart`, `PreCompact`. Matcher theo tên tool (vd. `Edit|Write`, `Bash`). `PreToolUse` exit code 2 = chặn và trả stderr về cho Claude.
  - Ví dụ khoá dạy: format sau mỗi Edit (`PostToolUse`), chặn lệnh nguy hiểm (`PreToolUse` trên `Bash`), notification khi chờ input.
  - Khác biệt cốt lõi: CLAUDE.md là *gợi ý* (model có thể bỏ qua), hook là *bắt buộc*. Rule nào không được phép vi phạm thì phải là hook hoặc permission deny.

## Câu hỏi mở / cần thử trên labs/
- [ ] Đo `/context` của lab sau khi thêm CLAUDE.md + 1–2 MCP server: baseline token bao nhiêu trước khi gõ prompt đầu?
- [ ] Plan Mode có đủ làm Approval Gate cho spec, hay cần lưu plan ra `spec.md` và gate bằng trạng thái `Approved` trong file (đã ghi trong `kit/templates/CLAUDE.md`)? Thử cả hai trên 1 feature.
- [ ] Permission baseline cho team: bộ `allow`/`deny` tối thiểu trong `.claude/settings.json` để chạy `acceptEdits` mà không cần `bypassPermissions`.
- [ ] Hook `PostToolUse` format/lint: chạy trên toàn repo hay chỉ file vừa sửa? Đo latency mỗi Edit.
- [ ] Hook `Stop` chạy test: kiểm tra có tạo vòng lặp (Stop → fail → Claude sửa → Stop...) không, cần guard `stop_hook_active`.
- [ ] Review bằng subagent riêng vs `/review` trong cùng session: so số bug bắt được trên cùng một diff.
