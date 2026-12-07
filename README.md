# ClaudeLearning

Kho kiến thức học Claude Code & AI-Native SDLC, kèm một Claude Code plugin (`kit/`) để import lại vào dự án khác.

## Cấu trúc

```
ClaudeLearning/
├── CLAUDE.md                     # quy ước cho Claude khi làm việc trong repo
├── .claude-plugin/marketplace.json  # biến repo thành marketplace, trỏ tới ./kit
├── courses/                      # Lớp 1: note thô theo từng khoá
├── kit/                          # Lớp 2: plugin import được (skills, agents, commands, hooks, templates)
└── labs/                         # Lớp 3: app thực hành để kiểm chứng trước khi đưa vào kit/
```

Luồng: học → ghi `courses/` → thử trên `labs/` → PR đưa vào `kit/` (Tech Lead duyệt).

## Import kit vào dự án khác

```
/plugin install ai-sdlc-kit --marketplace lehung-1413/ClaudeLearning
```

Claude Code cũ hơn 2.1.275: `/plugin marketplace add lehung-1413/ClaudeLearning` rồi `/plugin install ai-sdlc-kit@lehung-claude-learning`.

## Lộ trình & tiến độ

| # | Chặng | Khoá | Nguồn | Trạng thái |
|---|---|---|---|---|
| 01 | 1. Nền tảng Agentic | Claude Code 101 | [Claude Academy](https://anthropic.skilljar.com/claude-code-101) | 🟨 |
| 02 | 1. Nền tảng Agentic | Claude Code: A Highly Agentic Coding Assistant | [DeepLearning.AI](https://www.deeplearning.ai/short-courses/claude-code-a-highly-agentic-coding-assistant/) | ⬜ |
| 03 | 2. Skills & Multi-Agent | Introduction to Agent Skills | [Claude Academy](https://academy.claude.com) | ⬜ |
| 04 | 2. Skills & Multi-Agent | Agent Skills with Anthropic | [DeepLearning.AI](https://www.deeplearning.ai/short-courses/agent-skills-with-anthropic/) | ⬜ |
| 05 | 2. Skills & Multi-Agent | Introduction to Subagents | [Claude Academy](https://academy.claude.com) | ⬜ |
| 06 | 3. MCP | Introduction to Model Context Protocol | [Claude Academy](https://academy.claude.com) | ⬜ |
| 07 | 3. MCP | MCP: Build Rich-Context AI Apps with Anthropic | [DeepLearning.AI](https://www.deeplearning.ai/short-courses/mcp-build-rich-context-ai-apps-with-anthropic/) | ⬜ |
| 08 | 3. MCP | MCP: Advanced Topics | [Claude Academy](https://academy.claude.com) | ⬜ |
| 09 | 4. SDLC & CI/CD | Claude Code in Action | [Claude Academy](https://academy.claude.com) | ⬜ |
| 10 | 4. SDLC & CI/CD | The AI-native SDLC Playbook | [Claude Academy](https://academy.claude.com) | ⬜ |
| 11 | 4. SDLC & CI/CD | Building with the Claude API (Tool Use & Agents) + Introduction to Evals | [Claude Academy](https://academy.claude.com) | ⬜ |

Trạng thái: ⬜ chưa học · 🟨 đang học · ✅ xong note · 🚀 đã đưa vào `kit/`

## Artifact dự kiến theo chặng

| Chặng | Artifact trong `kit/` |
|---|---|
| 1 | `templates/CLAUDE.md`, `templates/intent.md`, `templates/spec.md` |
| 2 | `skills/*`, `agents/{architect,builder,qa,reviewer}.md` |
| 3 | MCP config mẫu, custom MCP server (đặt ở `labs/`, link từ kit) |
| 4 | `hooks/hooks.json`, GitHub Actions workflow mẫu, evals |
