<!-- v0 draft: chỉnh lại sau khoá 01 (Claude Code 101). Giữ file < ~200 dòng; chi tiết đẩy xuống CLAUDE.md của từng package hoặc skill. -->
# <Tên dự án>

<1–2 câu: hệ thống làm gì, cho ai.>

## Stack & cấu trúc
- <ngôn ngữ / framework / DB>
- `<dir>/`: <trách nhiệm>. Không import chéo sang `<dir>/`.

## Commands
- Install: `<cmd>`
- Dev: `<cmd>`
- Test (unit): `<cmd>` · chạy 1 file: `<cmd> <path>`
- Lint/typecheck: `<cmd>`

## Conventions
- <quy ước đặt tên, error handling, logging>
- <pattern bắt buộc / cấm>

## Quy trình làm việc
- Feature mới bắt đầu từ `docs/specs/<feature>/intent.md` → Plan Mode sinh `spec.md` → **Tech Lead duyệt spec** → implement.
- Không implement khi `spec.md` chưa có trạng thái `Approved`.

## Definition of Done
- [ ] Test mới cho acceptance criteria trong spec, toàn bộ test pass
- [ ] Lint/typecheck sạch
- [ ] Spec được cập nhật nếu implement lệch so với spec

## Không được làm
- Không sửa `<file/dir nhạy cảm>` (migrations đã chạy, generated code, secrets)
- Không commit trực tiếp lên `main`
