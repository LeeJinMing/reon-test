---
name: edu-asset-generator
description: Use after edu-visual-director to generate, collect, verify, and log visual assets for an educational Remotion video before coding begins.
agent_created: true
---

# 教育科普视频 V2 · Asset Generator

这是 5 步新链路的第 3 步：

```text
edu-script-analysis
→ edu-visual-director
→ edu-asset-generator
→ edu-remotion-coder
→ edu-qa-validator
```

目标：让素材真实存在、风格一致、可被 Remotion 使用。不要只写“已生成”的报告。

## 输入

- `data/config.json`
- `data/entity_map.json`
- `data/director_plan.md`
- `data/visual_benchmark.md`

## 输出

- 实际素材文件：`public/assets/`
- 素材日志：`data/asset_log.json`

## 素材原则

- 每个重要实体必须有视觉表达。可以是图片、图标、SVG、图形组件或文字数据卡；不强制每个抽象概念都有 PNG。
- 主体图片优先透明背景 PNG，边缘干净，无文字水印。
- 背景图必须低饱和、低对比，不能影响文字可读性。
- 同一期视频的主体、图标、背景必须符合 `visual_benchmark.md` 的 preset。
- 素材文件名必须稳定、可读、无空格。

## `asset_log.json`

```json
{
  "total_required": 3,
  "files_existing": 3,
  "files_missing": 0,
  "assets": [
    {
      "entityId": "egg",
      "displayName": "鸡蛋",
      "role": "hero",
      "path": "public/assets/egg-hero.png",
      "kind": "image",
      "style": "transparent hero object",
      "usedByShots": ["S01", "S02"]
    }
  ]
}
```

## 生成后验证

必须真实检查：

- `asset_log.json` 每个 `path` 对应文件存在。
- `files_missing` 必须是真实计算结果，不允许手写通过。
- `files_missing > 0` 时不能进入 `edu-remotion-coder`。
- 常规主体素材建议 < 1MB，背景素材建议 < 2MB；超出时压缩或说明原因。

## 禁止

- 报告中声称素材存在，但目录里没有文件。
- 用高噪声背景图承载正文。
- 生成带大量文字的图片，再让 Remotion 叠文字。
- 对抽象概念硬凑无意义 PNG。

## 下游交接

下一步交给 `edu-remotion-coder`。必须提供 `asset_log.json`，并保证所有 `staticFile()` 将引用的路径真实存在。
