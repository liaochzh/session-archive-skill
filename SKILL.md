---
name: session-archive
description: OpenCode 会话归档（软隐藏）。把标题以 * 标记的收尾会话中真实最后活动超过阈值（默认 12 小时）的会话批量置为 archived，移出侧边栏且可逆。Use when 需要归档/收起/清出侧边栏的已完成会话、说「归档收尾超过 N 小时的会话」、要在删库之前先把闲置会话隐藏；不用于删除会话（改用 /cleanup-sessions）、不用于项目文档归档瘦身（改用 docs-archive）。
---

# OpenCode 会话归档

## 边界

归档 = 给会话打 `time_archived`，列表隐藏、可在 UI 撤销；**不删任何消息与数据库行**。删除由 `cleanup-opencode-sessions.sh`（`/cleanup-sessions`）负责，本技能不执行删除、不直接写库。

## 判定口径（三条，缺一不可）

1. **收尾** = 标题以 `*` 开头（会话收工时加的标记，API 侧对应 `outcome: "succeeded"`）。用户没明确说「所有会话」时，只处理 `*` 会话。
2. **超过 N 小时** 按**真实最后活动**，不按 `time_updated`：

   ```sql
   COALESCE((SELECT MAX(time_updated) FROM session_message WHERE session_id = <id>), time_idle, time_updated)
   ```

   原因：PATCH 归档会把 `session_v2.time_updated` 刷成当下，而消息表与 `time_idle` 保留原值。用 `time_updated` 判定 = 每归档一次就续命一次，越理越删不掉。
3. **阈值默认 12 小时**（43200000 ms）；用户报数字就换（「超过 1 天」= 24h）。窗口换算用毫秒 epoch。

API 侧对应字段：取 `time.idle`（会话转入空闲的时刻 = 最后一次真实活动），无 `idle` 的会话退到 `time.updated`。

## 执行路径 A：走服务 API（默认）

`sqlite3` 与 `jq` 在 daily 档被权限层直接拒绝（`python3` 仅放行门禁等登记过的脚本路径，不能拿来解析 JSON）⇒ 一律走服务 API，`curl *` 已 allow。单条命令一次调用，不用 `&&`、`;`、管道循环拼批量。

1. 取连接信息：read `~/.config/opencode/service.json` 得 `port` / `password`（Basic Auth 用户名固定 `opencode`）。不要凭记忆写端口与口令。服务不可达 ⇒ 如实回报「服务未运行，无法归档」，不改走写库。
2. 取候选（`*` 须编码为 `%2A`，否则会当通配）：

   ```
   curl -s -m 10 -u "opencode:<password>" "http://127.0.0.1:<port>/api/session?search=%2A&archived=false&limit=100" -o <tmp>/star.json
   ```

   `<tmp>` 取本会话批准的临时目录（本机为 `$TMPDIR/opencode`），不要写进项目仓库。返回条数贴近 `limit` 说明可能被截断：调大 `limit` 重取，别按残缺清单动手。

3. 拆字段。**不要把整份 JSON 读回上下文**（单行响应，read 会在 2000 字符处截断）；对落盘文件逐条 grep，三段按出现顺序一一对应：

   ```
   grep -o '"id":"ses_[^"]*"' <tmp>/star.json
   grep -o '"title":"[^"]*"' <tmp>/star.json
   grep -o '"updated":[0-9]*' <tmp>/star.json
   ```

   三者条数必须相等（`parentID` 是大写 ID、`model.id` 不以 `ses_` 开头，不会串位；`"updated":` 每会话恰好一次）。**不要用 `"idle":` 做位置对齐** —— 未转入空闲的会话没有该键，计数会少于会话数，配对就错位。条数不等说明响应结构变了 ⇒ 停止并回报，不要猜配对。
4. 初筛后用 `time.updated` 作近似；命中阈值的、或 `updated` 落在阈值 ±2 小时内的，逐条取详情按 idle 口径核准（单条响应很小，可直接读）：

   ```
   curl -s -m 10 -u "opencode:<password>" "http://127.0.0.1:<port>/api/session/<id>"
   ```

   返回里的 `time.idle` 存在就用它，`time.archived` 有值说明已被归档（跳过）。
5. 活跃保护（必做，先跑再归档）：

   ```
   curl -s -m 5 -u "opencode:<password>" "http://127.0.0.1:<port>/api/session/active"
   ```

   命中的 id 从候选里剔除；本会话自身也在其中，禁止归档。
6. 逐个归档，一个 id 一条命令：

   ```
   curl -s -m 10 -o /dev/null -w "%{http_code}" -X PATCH -H "Content-Type: application/json" -d '{"archived":true}' -u "opencode:<password>" "http://127.0.0.1:<port>/api/session/<id>"
   ```

   `204`（或 `200`）= 成功；其他码记为失败，原样贴 id + 状态码，不重试、不换端点、不改参数形态。
7. 复核：重跑第 2 步，期望 `{"data":[]}`；仍有残留就逐条写明原因（未满阈值 / 活跃 / 新建）。
8. 撤销归档：同一端点改传 `-d '{"archived":false}'`；`GET /api/session/<id>` 里 `time.archived` 消失即已恢复（实测归档与撤销都会把 `time_updated` 刷成操作时刻，`time_idle` / `busy` 保持原值 —— 这正是判定不能用 `time_updated` 的原因）。

## 有 sqlite3 放行时的变体

当前配置**没有任何档 allow 裸 `sqlite3`**（`opencode.jsonc` 无该条目）⇒ 默认走上面的 API 路径。只有在确实放行 `sqlite3` 的会话里，才把**取候选**换成 SQL（口径同上一节的 COALESCE，库路径 `~/.local/share/opencode/opencode.db`，判定表达式与 `cleanup-opencode-sessions.sh` 里的 `EFF` 保持一致）；**归档动作仍走 API**。不要用 `UPDATE session_v2 SET time_archived=...`：绕过服务会漏掉内存态与 storage 侧文件，UI 列表与后续清理判定都会漂移。

## 与 /cleanup-sessions 的衔接

用户连着提「归档」+「清理」时：先归档（本技能）→ 再跑清理脚本 → 脚本输出原样汇报，不额外改库。

- 归档**不影响**删除时机：清理脚本按真实最后活动判定，归档既不续命也不豁免。
- 清理脚本的窗口（默认 5 天）与阈值（12 小时）是两件事，不要互相套用。

## 报告口径

表格列：标题 / 真实最后活动 / HTTP 码；随后给候选数、成功数、失败数、复核结果。若用户本意可能包含非 `*` 会话，末尾补一句「非 `*` 的闲置会话未处理，数量 X，需要的话再说」。

## 不要做

- 不要用 `time_updated` 判阈值（归档会刷新它）。
- 不要自动扩大到非 `*` 会话，也不要顺手删除会话。
- 不要 `UPDATE` / `DELETE` 数据库文件，不要 `rm` 备份以外的任何东西。
- 不要用 shell 循环 / 管道拼批量请求（既会被拒也拿不到逐条状态码）。
- 不要把 service.json 的口令写进技能、脚本或日志。
