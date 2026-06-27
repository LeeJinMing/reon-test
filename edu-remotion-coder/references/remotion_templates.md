# Remotion V2 动画模板库

这些模板用于 `edu-remotion-coder`。原则：直接复制、按 Shot 调整参数，不从零推导复杂动画。

## 基本规则

- 只使用 Remotion frame 驱动动画：`useCurrentFrame()`、`interpolate()`、`spring()`。
- 不使用 CSS `transition`、`animation`、`@keyframes`。
- Shot 内硬编码启动帧；颜色、字体、背景从 `theme.ts` 取。
- Hook 默认接收 Shot 相对帧，不接收全局帧。

## `use3DTitle`

```tsx
import {interpolate, spring, useCurrentFrame, useVideoConfig} from 'remotion';

const IMPACT_SPRING = {damping: 12, stiffness: 150, mass: 1.2};

export const TEXT_3D_SHADOW = `
  0 1px 0 #ccc, 0 2px 0 #c9c9c9, 0 3px 0 #bbb,
  0 4px 0 #b9b9b9, 0 5px 0 #aaa, 0 6px 1px rgba(0,0,0,.1),
  0 0 5px rgba(0,0,0,.1), 0 1px 3px rgba(0,0,0,.3),
  0 3px 5px rgba(0,0,0,.2), 0 5px 10px rgba(0,0,0,.25),
  0 10px 10px rgba(0,0,0,.2), 0 20px 20px rgba(0,0,0,.15)
`;

export const use3DTitle = (startFrame: number) => {
  const frame = useCurrentFrame();
  const {fps} = useVideoConfig();
  const progress = spring({
    frame: Math.max(0, frame - startFrame),
    fps,
    config: IMPACT_SPRING,
  });

  return {
    opacity: interpolate(progress, [0, 0.3, 1], [0, 1, 1], {extrapolateLeft: 'clamp'}),
    scale: interpolate(progress, [0, 0.5, 1], [0.3, 1.1, 1], {extrapolateLeft: 'clamp'}),
    rotateX: interpolate(progress, [0, 1], [45, 0], {extrapolateLeft: 'clamp'}),
    textShadow: TEXT_3D_SHADOW,
  };
};
```

## `useAnimatedCounter`

```tsx
import {interpolate, spring, useCurrentFrame, useVideoConfig} from 'remotion';

const SNAPPY_SPRING = {damping: 20, stiffness: 200, mass: 0.5};

export const useAnimatedCounter = (target: number, startFrame: number, decimals = 0) => {
  const frame = useCurrentFrame();
  const {fps} = useVideoConfig();
  const progress = spring({
    frame: Math.max(0, frame - startFrame),
    fps,
    config: SNAPPY_SPRING,
  });
  const entrance = Math.max(0, Math.min(1, (frame - startFrame) / 15));

  return {
    value: interpolate(progress, [0, 1], [0, target], {extrapolateLeft: 'clamp'}).toFixed(decimals),
    scale: interpolate(entrance, [0, 0.7, 1], [0.5, 1.05, 1], {extrapolateLeft: 'clamp'}),
    opacity: interpolate(entrance, [0, 0.5, 1], [0, 1, 1], {extrapolateLeft: 'clamp'}),
  };
};
```

## `useStagger`

```tsx
import {interpolate, spring, useCurrentFrame, useVideoConfig} from 'remotion';

export const useStagger = (index: number, baseDelay = 0, staggerDelay = 6) => {
  const frame = useCurrentFrame();
  const {fps} = useVideoConfig();
  const start = baseDelay + index * staggerDelay;
  const progress = spring({
    frame: Math.max(0, frame - start),
    fps,
    config: {damping: 15, stiffness: 120},
  });

  return {
    opacity: interpolate(progress, [0, 0.3, 1], [0, 1, 1], {extrapolateLeft: 'clamp'}),
    translateY: interpolate(progress, [0, 1], [50, 0], {extrapolateLeft: 'clamp'}),
    scale: interpolate(progress, [0, 0.6, 1], [0.8, 1.05, 1], {extrapolateLeft: 'clamp'}),
  };
};
```

## `useParticles`

```tsx
import {useMemo} from 'react';
import {random} from 'remotion';

export type Particle = {
  x: number;
  y: number;
  size: number;
  speed: number;
  opacity: number;
  color: string;
};

export const useParticles = (count: number, colors: string[]) => {
  return useMemo<Particle[]>(
    () =>
      Array.from({length: count}, (_, i) => ({
        x: random(`x-${i}`) * 100,
        y: random(`y-${i}`) * 100,
        size: 3 + random(`s-${i}`) * 9,
        speed: 0.2 + random(`sp-${i}`) * 0.8,
        opacity: 0.1 + random(`o-${i}`) * 0.3,
        color: colors[Math.floor(random(`c-${i}`) * colors.length)],
      })),
    [count, colors],
  );
};
```

## `useFloat`

```tsx
import {interpolate, useCurrentFrame} from 'remotion';

export const useFloat = (startFrame: number, speed = 1, range = 15) => {
  const frame = useCurrentFrame();
  const entrance = Math.max(0, Math.min(1, (frame - startFrame) / 15));

  return {
    scale: interpolate(entrance, [0, 0.7, 1], [0, 1.1, 1], {extrapolateLeft: 'clamp'}),
    opacity: interpolate(entrance, [0, 0.5, 1], [0, 1, 1], {extrapolateLeft: 'clamp'}),
    translateX: Math.cos(frame * 0.025 * speed) * range * 0.5,
    translateY: Math.sin(frame * 0.03 * speed) * range,
  };
};
```

## `ProgressRing`

```tsx
import React from 'react';

type ProgressRingProps = {
  progress: number;
  size?: number;
  strokeWidth?: number;
  color?: string;
};

export const ProgressRing: React.FC<ProgressRingProps> = ({
  progress,
  size = 160,
  strokeWidth = 10,
  color = '#F5A623',
}) => {
  const radius = (size - strokeWidth) / 2;
  const circumference = 2 * Math.PI * radius;
  const offset = circumference * (1 - Math.max(0, Math.min(1, progress)));

  return (
    <svg width={size} height={size} style={{transform: 'rotate(-90deg)'}}>
      <circle cx={size / 2} cy={size / 2} r={radius} fill="none" stroke="#FFFFFF20" strokeWidth={strokeWidth} />
      <circle
        cx={size / 2}
        cy={size / 2}
        r={radius}
        fill="none"
        stroke={color}
        strokeWidth={strokeWidth}
        strokeLinecap="round"
        strokeDasharray={circumference}
        strokeDashoffset={offset}
        style={{filter: `drop-shadow(0 0 ${strokeWidth}px ${color}60)`}}
      />
    </svg>
  );
};
```

## `GlassCard`

```tsx
import React from 'react';

type GlassCardProps = {
  children: React.ReactNode;
  color?: string;
  style?: React.CSSProperties;
};

export const GlassCard: React.FC<GlassCardProps> = ({children, color = '#FFFFFF', style = {}}) => (
  <div
    style={{
      backgroundColor: `${color}12`,
      border: `2px solid ${color}30`,
      borderRadius: 24,
      padding: '24px 32px',
      backdropFilter: 'blur(10px)',
      boxShadow: `0 8px 32px ${color}15`,
      ...style,
    }}
  >
    {children}
  </div>
);
```

## `useTypewriter`

```tsx
import {useCurrentFrame} from 'remotion';

export const useTypewriter = (text: string, startFrame: number, speed = 3) => {
  const frame = useCurrentFrame();
  const charsToShow = Math.min(text.length, Math.max(0, Math.floor((frame - startFrame) / speed)));

  return {
    displayedText: text.slice(0, charsToShow),
    isComplete: charsToShow >= text.length,
  };
};
```

## `ShotLayout`

```tsx
import React from 'react';
import {useCurrentFrame} from 'remotion';
import {theme} from '../design/theme';
import {useParticles} from '../hooks/useParticles';

type ShotLayoutProps = {
  children: React.ReactNode;
  particleColors?: string[];
  particleCount?: number;
};

export const ShotLayout: React.FC<ShotLayoutProps> = ({
  children,
  particleColors = [theme.colors.primary, theme.colors.success, theme.colors.textPrimary],
  particleCount = 20,
}) => {
  const frame = useCurrentFrame();
  const particles = useParticles(particleCount, particleColors);

  return (
    <div
      style={{
        width: '100%',
        height: '100%',
        position: 'relative',
        overflow: 'hidden',
        background: `radial-gradient(ellipse at center, ${theme.colors.bgGradientStart} 0%, ${theme.colors.bgDark} 100%)`,
        fontFamily: theme.fonts.chinese,
      }}
    >
      {particles.map((p, i) => {
        const x = Math.cos(frame * p.speed * 0.015) * 15;
        const y = Math.sin(frame * p.speed * 0.02) * 20;
        return (
          <div
            key={i}
            style={{
              position: 'absolute',
              left: `${p.x}%`,
              top: `${p.y}%`,
              width: p.size,
              height: p.size,
              borderRadius: '50%',
              backgroundColor: p.color,
              opacity: p.opacity,
              transform: `translate(${x}px, ${y}px)`,
            }}
          />
        );
      })}
      {children}
    </div>
  );
};
```
