---
name: edu-remotion-coder
description: Use after edu-asset-generator to write the full Remotion project for an educational video using concrete shot code, design-system helpers, and built-in animation templates instead of a JSON event engine.
agent_created: true
---

# 教育科普视频 V2 · Remotion Coder

这是 5 步新链路的第 4 步：

```text
edu-script-analysis
→ edu-visual-director
→ edu-asset-generator
→ edu-remotion-coder
→ edu-qa-validator
```

目标：写出可以运行、可以抽 still、视觉明确的 Remotion 代码。不要再实现 `semantic_events.json` / `effect_specs.json` 这类跨文件事件引擎。

## 必读参考

编码前必须读取：

- `references/remotion_templates.md`

这个文件包含可复制的动画 hook 和组件模板。优先使用模板，不要从零推导动画参数。

## 输入

- `data/config.json`
- `data/shot_plan.json`
- `data/entity_map.json`
- `data/director_plan.md`
- `data/visual_benchmark.md`
- `data/asset_log.json`
- `public/assets/` 中真实存在的文件

## 必须建立的文件

按顺序创建：

```text
src/design/theme.ts
src/design/layout.ts
src/hooks/use3DTitle.ts
src/hooks/useAnimatedCounter.ts
src/hooks/useStagger.ts
src/hooks/useParticles.ts
src/hooks/useFloat.ts
src/components/ShotLayout.tsx
src/components/ProgressRing.tsx
src/components/ProgressBar.tsx
src/components/GlassCard.tsx
src/components/Typewriter.tsx
src/scenes/S01.tsx
src/scenes/S02.tsx
src/Video.tsx
src/index.tsx
```

可以按项目实际 Shot 数量增减 `src/scenes/Sxx.tsx`。

## Config 优先

- `src/index.tsx` 的 Composition `width`、`height`、`fps` 必须来自 `data/config.json`。
- `src/design/layout.ts` 必须从 `config.json` 派生横竖屏布局常量。
- 禁止把 1920x1080、1080x1920 写死在多个文件里。

## Design System 是工具箱

必须集中维护：

- 颜色、字体、阴影：`src/design/theme.ts`
- 画布、安全区、布局尺寸：`src/design/layout.ts`
- 背景与粒子：`ShotLayout`
- 常用卡片、进度、打字机、计数器：组件或 hooks

但每个 Shot 的动画时序应写在 Shot 内，例如：

```tsx
const title = use3DTitle(0);
const counter = useAnimatedCounter(13.3, 25, 1);
const cardA = useStagger(0, 45, 6);
```

## Shot 编码规则

- 每个 Shot 必须是独立 scene 文件。
- 每个 Shot 开头 0.5 秒内必须有可见内容。
- 每个 Shot 必须体现 `director_plan.md` 的布局模式和视线路径。
- 颜色、字体、背景来自 design system；动画时序可以在 Shot 内硬编码。
- 每个 Shot 建议不超过 150 行；超过时拆局部组件。
- 禁止连续多个 Shot 都是“标题居中 + 图片居中 + 淡入”。
- 禁止使用 CSS `transition`、`animation`、`@keyframes`。所有时间变化必须由 Remotion frame 驱动。
- `staticFile()` 引用必须来自 `asset_log.json` 中真实存在的路径。

## 视觉底线

- 第一眼主焦点必须明确。
- 主体通常不小于画面宽度 18%。
- 核心数字应使用大字号、计数器、环形进度或条形对比。
- 文字不能压住主体，主体不能遮挡标题。
- 装饰粒子和背景只服务层次，不能抢信息。

## 完成前自检

必须运行或准备给下一步运行：

```text
npx tsc --noEmit
```

并确保所有 JSON 可解析、所有 `staticFile()` 文件存在。

## 下游交接

下一步交给 `edu-qa-validator`。QA 如果基于 still 图片发现问题，必须回到本 skill 按问题清单修复，直到评分通过。
