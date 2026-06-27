---
name: edu-script-analysis
description: Use when starting an educational Remotion video from narration, subtitles, or a script, especially when shot planning, entity extraction, canvas orientation, platform, fps, or preset selection must be decided first.
agent_created: true
---

# 教育科普视频 V2 · Script Analysis

这是 5 步新链路的第 1 步：

```text
edu-script-analysis
→ edu-visual-director
→ edu-asset-generator
→ edu-remotion-coder
→ edu-qa-validator
```

目标：把口播稿转成少量、稳定、会被下游真实使用的数据。不要生成 `semantic_events.json` 或复杂事件引擎文件。

## 输入

- 纯文本口播稿
- Markdown 口播稿
- 字幕/逐字稿

## 必须先确定

如果用户没有明确说明，先问：

1. 横屏还是竖屏。
2. 目标平台。
3. 视觉 preset。

默认只在用户无法回答时使用：

```json
{
  "canvas": {"width": 1920, "height": 1080},
  "fps": 30,
  "platform": "douyin-horizontal",
  "preset": "modern-short-video-science"
}
```

## 输出

写入 `data/`：

- `data/config.json`
- `data/shot_plan.json`
- `data/entity_map.json`

## `shot_plan.json`

```json
{
  "shots": [
    {
      "id": "S01",
      "name": "开场",
      "task": "抛出问题",
      "startFrame": 0,
      "durationInFrames": 240,
      "narration": "这一段口播原文或摘要"
    }
  ]
}
```

## `entity_map.json`

```json
{
  "entities": [
    {
      "id": "egg",
      "displayName": "鸡蛋",
      "type": "object",
      "firstShot": "S01",
      "visualRole": "hero"
    }
  ]
}
```

## 规则

- 按话题块拆 Shot，不按句拆。
- 每个 Shot 通常 8-45 秒；短视频强节奏可 4-12 秒。
- 每个 Shot 必须有 `task`，例如：抛出问题、建立概念、展示数据、解释机制、对比、总结。
- 实体只保留后续会被画面表达的对象。
- 所有 JSON 必须能被标准 parser 解析。

## 下游交接

下一步交给 `edu-visual-director`。它必须读取 `data/config.json`，所有画布尺寸、字号、构图默认值都从这里开始。
