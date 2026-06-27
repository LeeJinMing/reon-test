---
name: edu-video-director
version: 1.0.0
category: video-production
description: 指挥子agent制作Remotion科普视频的规范与任务分配
---

# Educational Video Director

指挥子agent制作Remotion科普视频的规范与任务分配。

## 背景规范（必须遵守）
- 所有场景背景：`radial-gradient(ellipse at center, #2D2D44 0%, #1A1A2E 100%)`
- 禁止浅色/白色/纹理背景
- 每个场景必须有浮动粒子（`FloatingParticles`）
- 素材使用：绿幕抠图+白边轮廓+透明背景

## 信息层级（必须遵守）
| 层级 | 字号 | 字重 | 颜色 | 用途 |
|------|------|------|------|------|
| 冲击标题 | 80-100px | 900 | `#F5A623` (金色) | 场景标题/金句，3D弹出 |
| 核心数据 | 64-100px | 900 | `#FFFFFF` (白色) | 核心数字，计数器动画 |
| 副标题 | 28-36px | 700 | `#B8B8C8` (浅灰) | 副标题/说明，延迟淡入 |
| 辅助标签 | 18-24px | 500 | `#8888A0` (更浅灰) | 标签/来源 |
| 英文caption | 20-24px | 600 | `#F5A623` (金色) | 英文翻译，紧跟中文下方 |

## 布局规范（必须遵守）
- 每帧**只能有1个主焦点**（最大/最亮/最强动效）
- 文字和图片**绝对不能重叠**
- 数据/说明文字必须用`GlassCard`（毛玻璃卡片）包装
- 禁止"中央大图+四周文字"的PPT布局
- 主焦点占画面30-40%，其他元素明显更小/更淡

## 动画规范（必须遵守）
- 标题：`spring(damping:12, stiffness:150)` 3D弹出
- 数据：`useAnimatedCounter` 从0计数
- 列表：`useStagger` 交错入场，间隔6-15帧
- 金句：`useTypewriter` 打字机效果
- 开场0.5秒（15帧）内必须有至少1个元素可见
- 用`spring()`而不是`interpolate()`做弹性变化

## GlassCard组件规范
```tsx
const GlassCard = ({children, color}) => (
  <div style={{
    background: `${color}15`,  // 10%透明度
    border: `1px solid ${color}40`,  // 25%透明度
    borderRadius: 12,
    padding: '16px 24px',
    backdropFilter: 'blur(8px)',
  }}>{children}</div>
);
```

## 任务分配模板
每个子agent负责**一个Shot**，必须：
1. 严格按照`director_plan.md`的时间线
2. 遵守上述所有规范
3. 完成后必须渲染关键帧（`remotion-cli.js still`）验证
4. 通过TypeScript编译（0错误）