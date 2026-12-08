---
name: harness-usage-sync
description: >
  Sync local harness token usage (OMP + Pi + Antigravity + Claude Code + Codex + OpenCode) into
  usage/*.svg under the profile repo. Use when updating vibe/usage cards,
  model ranks, or re-exporting ccusage JSON.
---

# Harness usage sync（OMP + Pi + Antigravity + 历史三客户端）

Entrypoint: `scripts/harness-usage.ts`
数据：`~/.session-stats/`（不在仓库内）

```
~/.session-stats/<client>/
  daily.json      # 日 × 模型 token，渲染消费的事实源
  sessions.json   # session × 模型 token + cost + projectPath，冻结存档
```

产物：`assets/usage/*.svg` 推送至孤儿分支 `assets`，不进 main 历史。

## Steps

1. **Export all**

   ```bash
   bun scripts/harness-usage.ts export --client all
   # 或 just export-usage
   ```

   **Done when:** `~/.session-stats/<client>/` 下 `daily[]` 与 `sessions[]` 非空。

   合并语义（关键，勿改）：
   - `daily.json` 同日单调取大：跨零点后的完整扫描会补全昨日，日志被清理时保留存档值
   - `sessions.json` 按 `sessionId` 单调 upsert，已删 session 保留
   - 写入为 `tmp` + rename 原子替换；存档或扫描条目非法（缺 `date`/`sessionId`、同日重复键）
     直接报错中止，不静默丢条目

2. **Render** SVG + README

   ```bash
   bun scripts/harness-usage.ts render
   # 或 sync：export + render
   bun scripts/harness-usage.ts sync --client all
   ```

   **Done when:**
   - `assets/usage/vibe-snake.svg` 动态贪吃蛇
   - `assets/usage/harness.svg` 全周期 Harness 图谱
   - `assets/usage/omp.svg` / `pi.svg` / `agy.svg` 三张主力客户端卡片
   - `assets/usage/history.svg` 1×3 历史生态归档卡片（Codex, OpenCode, Claude Code）
   - 全部 + 模型排行；**无费用**
   - TOP 5 MODELS：各客户端各自以「最近有记录日」为终点回溯 `USAGE_CONFIG.topModelsWindowMonths` 个月（3）；窗口内模型不足 5 个时直接改用全周期统计；标题按实际策略标注 `3mo` 或 `all`，卡片其余指标和日期仍为全周期
   - README `HARNESS-USAGE` 嵌入上述 4 张卡片（`assets` 分支 raw URL）

3. **Preview**（GitHub API，非 grip）

   ```bash
   just preview
   # http://127.0.0.1:6450/.readme-preview.html
   ```

## Reference

- Token = input + output + cache
- Codex JSON 用 `models` 映射为 `modelBreakdowns`
- 历史数据在 session 删除后只剩 `~/.session-stats/`；session 级分析（按项目、按 session）依赖 `sessions.json`
- 定时任务：`just sync-push`（launchd `task-profile-usage`，0:04 / 12:04）
- 强调色 Macchiato：omp mauve / pi pink / claude peach / codex blue / opencode teal / agy green
