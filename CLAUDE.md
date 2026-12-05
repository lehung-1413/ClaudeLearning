# ClaudeLearning: kho kiến thức Claude Code & AI-Native SDLC

Repo này lưu kiến thức từ lộ trình 11 khoá (xem `README.md`). Mục tiêu cuối là `kit/`: một Claude Code plugin import được vào dự án khác.

## Cấu trúc và mức độ tin cậy

| Thư mục | Nội dung | Ai được ghi |
|---|---|---|
| `courses/NN-<slug>/` | Note thô theo khoá: `notes.md` (ghi chép), `takeaways.md` (chưng cất) | Claude tự ghi, commit trực tiếp trên branch làm việc |
| `labs/` | App thực hành để kiểm chứng pattern trước khi đưa vào `kit/` | Claude tự ghi, qua PR |
| `kit/` | Artifact tái sử dụng: skills, agents, commands, hooks, templates | **Chỉ qua PR, Tom duyệt** (Approval Gate) |
| `.claude-plugin/marketplace.json` | Khai báo marketplace trỏ tới `kit/` | Chỉ qua PR |

## Quy tắc khi làm việc trong repo

- Ngôn ngữ: tiếng Việt súc tích, giữ nguyên thuật ngữ kỹ thuật bằng tiếng Anh.
- Không giải thích khái niệm cơ bản. Ghi ở tầm Tech Lead: trade-off, rủi ro vận hành, khi nào dùng / không dùng.
- Note trong `courses/` theo mẫu `courses/_template/`. Mỗi ý trong `takeaways.md` phải chỉ ra nó map sang artifact nào (file trong `kit/` hoặc `labs/`), hoặc ghi rõ "chưa áp dụng".
- **Promotion rule:** một pattern chỉ được đưa từ `courses/` sang `kit/` khi đã chạy thật trên `labs/`. PR promotion phải link tới note gốc và commit trong `labs/` đã kiểm chứng.
- Mọi thứ trong `kit/` phải generic: không hardcode tên repo, đường dẫn tuyệt đối, secret, hay thông tin hệ thống công ty.
- Repo đang **public**: không ghi tên khách hàng, hệ thống nội bộ, credential vào bất kỳ file nào.
- Sau khi đổi `kit/` hoặc `.claude-plugin/`, chạy `claude plugin validate .` trước khi commit.

## Commands

- Validate marketplace + plugin: `claude plugin validate .`
- Thử plugin local không cần install: `claude --plugin-dir ./kit`
