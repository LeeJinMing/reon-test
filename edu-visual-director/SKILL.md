---
name: edu-visual-director
description: Use after edu-script-analysis to turn shot plans into concrete visual direction, composition modes, sightline paths, density targets, and a visual benchmark for an educational Remotion video.
agent_created: true
---

# 教育科普视频 V2 · Visual Director

这是 5 步新链路的第 2 步：

```text
edu-script-analysis
→ edu-visual-director
→ edu-asset-generator
→ edu-remotion-coder
→ edu-qa-validator
```

目标：不要写抽象美术口号。必须把每个 Shot 变成可以直接编码的导演任务、布局模式和视线路径。

## 输入

- `data/config.json`
- `data/shot_plan.json`
- `data/entity_map.json`
- 原始口播稿

## 输出

写入 `data/`：

- `data/director_plan.md`
- `data/visual_benchmark.md`

## 布局模式

每个 Shot 必须选择一个布局模式：

| 模式 | 用途 | 构图特征 |
|---|---|---|
| `hero_asymmetric` | 开场、概念建立 | 主体偏左/右，标题在另一侧 |
| `two_column` | 正反、因果、前后 | 左右分栏，有明确视觉主次 |
| `comparison_cards` | 多对象对比 | 2-4 张卡片，主推项明显高亮 |
| `data_showcase` | 数字、指标、比例 | 大数字 + 图表/环/条形图 + 简短说明 |
| `process_flow` | 流程、机制 | 节点按阅读方向推进 |
| `conclusion_gather` | 总结、收尾 | 关键实体或结论汇聚成记忆点 |

禁止连续 3 个 Shot 使用同一布局模式。

## `director_plan.md` 格式

每个 Shot 必须包含：

```markdown
### S02: 蛋白质揭秘
- 导演任务：建立“鸡蛋蛋白质优质”的认知
- 布局模式：data_showcase
- 视线路径：
  - 0-0.5s：画面必须已有可见元素
  - 0.5-1.5s：3D 标题弹出
  - 1.5-3s：核心数据从 0 计数到目标值
  - 3-5s：进度环或对比条依次展开
- 密度：balanced
- 记忆钩子：金色大数字 + 绿色环形进度
- 主要实体：egg
- 素材需求：鸡蛋主体透明 PNG，一张低饱和背景纹理
```

## `visual_benchmark.md`

必须根据 `config.json` 的 `preset` 生成本期视觉标准。不要默认套某一个账号风格，除非 preset 指明。

必须包含：

- Preset ID 和适用场景。
- 背景风格。
- 标题风格。
- 数据表现方式。
- 卡片/图表/实体素材风格。
- 横屏与竖屏的信息层级字号范围。
- 本期禁止项。

## 内置 Preset

可用 preset：

- `modern-short-video-science`：深色渐变、3D 大字、计数器、对比卡。
- `history-timeline`：时间轴、地图、年代标签、旧照片滤镜。
- `medical-clean`：蓝白配色、简洁图标、数据可视化、引用标注。
- `kids-friendly`：明亮配色、大圆角、卡通角色、轻弹性动画。
- `corporate-training`：品牌色、步骤流程、清晰要点。

用户可以提供自定义 preset。自定义 preset 必须写进 `visual_benchmark.md`，不能被内置 preset 覆盖。

## 硬性视觉规则

- Shot 开头 0.5 秒内必须有可见元素。
- 主体通常不能小于画面宽度 18%，除非是背景装饰。
- 装饰面积不能超过 20%，不能抢主信息。
- 标题、主体、数据不能堆在同一中轴线上。
- 每个 Shot 必须有明确“第一眼看哪里”。

## 下游交接

下一步交给 `edu-asset-generator`。它根据 `director_plan.md` 的素材需求生成或整理素材，并验证真实文件存在。
