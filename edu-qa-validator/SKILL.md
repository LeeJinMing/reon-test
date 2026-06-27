---
name: edu-qa-validator
description: Use after edu-remotion-coder to validate a Remotion educational video before final render by running type checks, verifying assets, extracting still frames, scoring visual quality, and sending concrete fixes back to the coder.
agent_created: true
---

# 教育科普视频 V2 · QA Validator

这是 5 步新链路的第 5 步：

```text
edu-script-analysis
→ edu-visual-director
→ edu-asset-generator
→ edu-remotion-coder
→ edu-qa-validator
```

目标：渲染前通过真实 still 图片检查质量。QA 不是写“通过报告”，而是发现问题、回到 coder 修、再重新 QA。

## 输入

- 完整 Remotion 项目代码
- `data/config.json`
- `data/shot_plan.json`
- `data/entity_map.json`
- `data/director_plan.md`
- `data/visual_benchmark.md`
- `data/asset_log.json`

## 输出

- `data/qa_report.md`
- `out/qa-*.png`

## 流程

必须按顺序执行：

```text
Step 1: npx tsc --noEmit
Step 2: 验证 JSON 可解析
Step 3: 验证 asset_log.json 和 staticFile() 引用的文件存在
Step 4: 每个 Shot 抽 still，至少 3 张
Step 5: 基于真实 still 图片逐帧评分
Step 6: 评分 < 7 或任一维度 0 分，回到 edu-remotion-coder 修复
Step 7: 修复后重新抽 still 并重评
Step 8: 通过后再进入最终渲染
```

## Still 抽帧点

每个 Shot 至少抽：

- Shot 首帧。
- Shot 首帧 + 15。
- Shot 中段关键视觉完成后。
- Shot 结束前 - 15。

示例：

```text
npx remotion still src/index.tsx Main out/qa-S01-start.png --frame=0
```

具体 Composition ID 必须以项目 `src/index.tsx` 为准。

## 评分

每张 still 使用 0-10 分，5 个维度，每项 0-2 分：

| 维度 | 0 分 | 1 分 | 2 分 |
|---|---|---|---|
| 主焦点 | 不知道看哪里 | 勉强能看出 | 一眼明确 |
| 信息密度 | 空或乱 | 可接受但弱 | 与口播匹配 |
| 构图 | 中轴堆叠/失衡 | 基本稳定 | 有层级和视线路径 |
| 可读性 | 字小/压图/对比差 | 可读但普通 | 清楚且有设计感 |
| 语义响应 | 动作无意义 | 有效果但泛 | 动作解释了口播 |

## 硬失败

任一项出现即失败，必须回到 coder：

- 单帧总分 < 7。
- 任一维度为 0。
- still 图片不存在，却报告通过。
- 报告描述与 still 图片冲突，以图片为准。
- 首帧 0.5 秒内没有可见主体或明确悬念设计。
- 主体小于画面宽度 12%，且不是刻意远景。
- 标题与主体重叠。
- 背景或粒子导致文字不可读。
- 连续 Shot 构图高度重复。

## `qa_report.md` 必须包含

```markdown
# QA Report

## Commands
- tsc:
- still:

## Still Evidence
| Shot | Frame | File | Score | Result |
|---|---:|---|---:|---|

## Findings
| Priority | Shot | Frame | Problem | Required Fix |
|---|---|---:|---|---|

## Fix Loop
- Round 1:
- Round 2:

## Final Decision
PASS / FAIL
```

## 禁止

- 只做代码静态分析就声称视觉通过。
- 没有 still 文件路径就给视觉分。
- 用“整体符合规范”替代逐帧评价。
- 明知图片里标题被遮挡、主体很小、空屏，却报告通过。

## 回到 coder 的格式

失败时必须把问题写成可执行修复项：

```text
S02 frame 315:
- 问题：主数字太小，主体与标题重叠。
- 证据：out/qa-S02-mid.png。
- 修复：把核心数字字号从 56 提到 96，标题移到安全区上方，主体向右移动 180px。
```
