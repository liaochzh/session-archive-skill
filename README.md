# session-archive skill

OpenCode 会话归档（软隐藏）：把标题以 `*` 标记、真实最后活动超过阈值（默认 12 小时）的收尾会话批量置为 archived，移出侧边栏且可逆。

## 加载与维护

- opencode 通过符号链接 `~/.config/opencode/skills/session-archive -> ~/Projects/session-archive-skill` 加载本仓的 `SKILL.md`。
- 维护：直接改本仓 `SKILL.md` 后 commit；不做 rebase / force push。
- 与 `opencode-config` 的关系：`bootstrap.sh` 建链接，`sync-in.sh` 把配置目录内容反向同步回仓（不含 skills 本体）。
