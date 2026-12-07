# 01 · Claude Code 101 · Takeaways

Mỗi ý: insight → áp dụng vào đâu → trạng thái.

| # | Insight | Map sang artifact | Loại kiểm soát | Trạng thái |
|---|---|---|---|---|
| 1 | Explore → Plan → Code → Commit là khung chuẩn; Plan Mode là điểm review rẻ nhất | `kit/templates/CLAUDE.md` (mục Quy trình), `kit/templates/spec.md` | Approval Gate (duyệt plan/spec) | ⬜ thử trên `labs/` |
| 2 | CLAUDE.md ngắn, cụ thể: commands, ranh giới module, điều cấm. Chi tiết đẩy xuống subdir CLAUDE.md, `@import` hoặc skill | `kit/templates/CLAUDE.md` (bỏ marker v0 sau khi kiểm chứng) | Gợi ý (soft) | ⬜ thử |
| 3 | Rule không được phép vi phạm phải là hook hoặc permission deny, không phải dòng trong CLAUDE.md | `kit/hooks/hooks.json` | Hook (hard) | ⬜ thử, chặng 4 |
| 4 | Permission baseline commit trong `.claude/settings.json`: allow test/lint/build, deny đọc `.env*`, deny `git push --force`, `rm -rf` | Ứng viên mới: `kit/templates/settings.json` | Permission (hard) | ⬜ thử |
| 5 | `/clear` giữa task, `/compact <giữ gì>` khi task dài; state cần sống qua session phải ở file (spec, plan) | `kit/templates/CLAUDE.md` (mục Quy trình) | Quy ước | ⬜ thử |
| 6 | `/context` là công cụ đo chi phí: CLAUDE.md, MCP tools ăn token mọi session | `labs/` (đo baseline) | Eval thủ công | ⬜ thử |
| 7 | Subagent cho task đọc nhiều/trả ít; review nên ở context khác context đã viết code | `kit/agents/reviewer.md` (chặng 2) | Tự động | chưa áp dụng, chờ khoá 05 |
| 8 | Skill thay cho CLAUDE.md dài: chỉ description luôn trong context | `kit/skills/` (chặng 2) | Tự động | chưa áp dụng, chờ khoá 03–04 |
| 9 | Hook format sau Edit (`PostToolUse`), chặn Bash nguy hiểm (`PreToolUse`, exit 2), notify khi chờ input | `kit/hooks/hooks.json` | Hook (hard) | ⬜ thử trên `labs/` |
| 10 | MCP scope `project` (`.mcp.json`) để team dùng chung; mỗi server tăng context + bề mặt quyền | chặng 3 | Permission | chưa áp dụng, chờ khoá 06 |

## Ứng viên promote (courses → labs → kit)

Thứ tự đề xuất, sau khi lab có stack (khoá 02):
1. `kit/templates/CLAUDE.md`: chốt v1 từ ý 1, 2, 5.
2. `kit/templates/settings.json` (mới): permission baseline từ ý 4.
3. `kit/hooks/hooks.json`: 2 hook tối thiểu (format sau Edit, chặn Bash nguy hiểm) từ ý 3, 9. Có thể làm sớm trước chặng 4 vì rủi ro thấp.

## Rủi ro vận hành cần nhớ
- **`bypassPermissions` ngoài sandbox:** một prompt injection (từ file, web, MCP output) đủ để chạy lệnh tuỳ ý. Chỉ dùng trong container cô lập, không có credential thật.
- **Allow rule quá rộng:** `Bash(npm:*)` cho phép cả `npm publish`; `Bash(git:*)` cho phép `git push --force`. Viết allow theo lệnh cụ thể, deny theo pattern nguy hiểm.
- **CLAUDE.md phình to:** tốn token mọi session và rule bị loãng. Giữ dưới ~200 dòng, review như code.
- **Auto-compact mất thông tin:** quyết định kiến trúc giữa session có thể biến mất sau compact. Ghi ra file trước khi compact.
- **Hook chậm hoặc lặp:** `PostToolUse` chạy full lint mỗi Edit làm session chậm; `Stop` hook chạy test có thể tạo vòng lặp vô hạn nếu không check `stop_hook_active`.
- **Hook là shell chạy với quyền user:** hook từ plugin/kit cài vào dự án khác cần review như code chạy được, không chỉ như config.
- **Tự review trong cùng context:** model có xu hướng xác nhận code chính nó vừa viết. Review phải ở subagent/session riêng hoặc CI.
