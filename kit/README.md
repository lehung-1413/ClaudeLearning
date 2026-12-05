# ai-sdlc-kit

Claude Code plugin đúc kết từ `courses/`, đã kiểm chứng trên `labs/`.

| Thư mục | Nội dung | Chặng |
|---|---|---|
| `templates/` | `CLAUDE.md`, `intent.md`, `spec.md` mẫu (copy vào dự án, không tự load) | 1 |
| `skills/` | Agent Skills (`<name>/SKILL.md`) | 2 |
| `agents/` | Subagents: architect, builder, qa, reviewer | 2 |
| `commands/` | Slash commands | 2–4 |
| `hooks/` | `hooks.json` cho guardrails | 4 |

Cài đặt:

```
/plugin install ai-sdlc-kit --marketplace lehung-1413/ClaudeLearning
```

Mọi thay đổi ở đây đi qua PR (xem `CLAUDE.md` gốc). Bump `version` trong `.claude-plugin/plugin.json` mỗi lần merge thay đổi để dự án đã cài nhận update.

Template ở trạng thái **v0** (draft trước khi học): sẽ được chỉnh lại sau khoá 01–02.
