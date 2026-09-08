# MS Forms CSS Themes

语言：[English](README.md)

这是四个 Microsoft Forms 背景主题的 CSS 参数复刻。

静态文件复刻了观察到的 CSS 渐变参数。动态文件加入了同色系的 CSS-only Ambient Flow 背景，并使用更明显的对角线色彩流动。

在线页面：
https://fionviber.github.io/Microsoft-Forms-CSS-Themes/

## 截图

### 主题总览

![主题总览](screenshots/theme-overview.png)

### Ambient Flow 状态

![Ambient Flow 状态](screenshots/ambient-flow-states.png)

## 捕获信息

- 文件包时间：2026-08-04 13:43:36 +08:00
- 动画更新时间：2026-09-08
- 源文件包 SHA-256：`819E07C469C7092044C13E089432EA596009070B1E15E68CCAE58A8B6AB695B5`
- PNG 尺寸：3840 x 2160
- 静态 HTML：可缩放的 CSS 渐变
- 动态 HTML：独立的 CSS-only Ambient Flow 背景

## 静态文件

| 主题 | HTML | PNG |
| --- | --- | --- |
| Gradient Blue-Green | [`html/gradient-blue-green.html`](html/gradient-blue-green.html) | [`images/gradient-blue-green.png`](images/gradient-blue-green.png) |
| Gradient Purple Blue | [`html/gradient-purple-blue.html`](html/gradient-purple-blue.html) | [`images/gradient-purple-blue.png`](images/gradient-purple-blue.png) |
| Gradient Yellow Pink | [`html/gradient-yellow-pink.html`](html/gradient-yellow-pink.html) | [`images/gradient-yellow-pink.png`](images/gradient-yellow-pink.png) |
| Gradient Lavender Blue | [`html/gradient-lavender-blue.html`](html/gradient-lavender-blue.html) | [`images/gradient-lavender-blue.png`](images/gradient-lavender-blue.png) |

## 动态文件

| 主题 | Ambient Flow HTML |
| --- | --- |
| Gradient Blue-Green | [`html/gradient-blue-green-ambient-flow.html`](html/gradient-blue-green-ambient-flow.html) |
| Gradient Purple Blue | [`html/gradient-purple-blue-ambient-flow.html`](html/gradient-purple-blue-ambient-flow.html) |
| Gradient Yellow Pink | [`html/gradient-yellow-pink-ambient-flow.html`](html/gradient-yellow-pink-ambient-flow.html) |
| Gradient Lavender Blue | [`html/gradient-lavender-blue-ambient-flow.html`](html/gradient-lavender-blue-ambient-flow.html) |

## 静态 CSS 参数

### Gradient Blue-Green

```css
radial-gradient(at 12% 7%, hsla(156, 49%, 86%, 1) 0, transparent 50%),
radial-gradient(at 11% 87%, hsla(208, 97%, 81%, 1) 0, transparent 50%),
radial-gradient(at 80% 7%, hsla(181, 45%, 80%, 1) 0, transparent 50%),
radial-gradient(at 80% 90%, hsla(156, 49%, 86%, 1) 0, transparent 50%),
hsla(156, 0%, 100%, 1)
```

### Gradient Purple Blue

```css
radial-gradient(at 90% 13%, hsla(241, 100%, 88%, 1) 0, transparent 50%),
radial-gradient(at 11% 88%, hsla(269, 100%, 90%, 1) 0, transparent 50%),
radial-gradient(at 82% 82%, hsla(215, 100%, 95%, 1) 0, transparent 50%),
radial-gradient(at 12% 7%, hsla(215, 100%, 95%, 1) 0, transparent 50%),
hsla(0, 0%, 100%, 1)
```

### Gradient Yellow Pink

```css
radial-gradient(at 91% 12%, hsla(16, 77%, 81%, 1) 0, transparent 50%),
radial-gradient(at 9% 13%, hsla(0, 82%, 88%, 1) 0, transparent 50%),
radial-gradient(at 91% 89%, hsla(0, 82%, 88%, 11) 0, transparent 50%),
radial-gradient(at 9% 88%, hsla(44, 100%, 83%, 1) 0, transparent 50%),
hsla(7, 0%, 100%, 1)
```

第三个 Gradient Yellow Pink 的 alpha 值保留为静态 HTML 中捕获到的原始形式。

### Gradient Lavender Blue

```css
radial-gradient(at 91% 12%, hsla(211, 87%, 84%, 1) 0, transparent 50%),
radial-gradient(at 9% 13%, hsla(185, 93%, 91%, 1) 0, transparent 50%),
radial-gradient(at 91% 89%, hsla(185, 93%, 91%, 1) 0, transparent 50%),
radial-gradient(at 9% 88%, hsla(239, 100%, 86%, 1) 0, transparent 50%),
hsla(7, 0%, 100%, 1)
```

## Ambient Flow

Ambient Flow 基于静态 CSS 渐变。每个动态 HTML 文件都保持在自身主题的同一色系内，不使用全局 hue rotation。

动画使用五个 CSS 图层：

- `--primary-diagonal-a`：一条对角线上的较强颜色组
- `--primary-diagonal-b`：相反对角线上的同类较强颜色组
- `--secondary-diagonal-a`：一条对角线上的较柔和颜色组
- `--secondary-diagonal-b`：相反对角线上的同类较柔和颜色组
- `--soft-wash`：低对比度的中心色彩层

主对角线和辅助对角线在 60 秒循环中交叉淡入淡出，然后回到起始状态。

## 编辑

静态文件可以修改对应 `html/` 文件里的 `body { background: ... }` 声明。

动态文件可以修改 `.ms-forms-ambient-flow` 中的这些值：

- `--theme-base`
- `--center-wash`
- `--primary-diagonal-a`
- `--primary-diagonal-b`
- `--secondary-diagonal-a`
- `--secondary-diagonal-b`
- `--soft-wash`

要修改速度，调整 `.ambient-primary-a`、`.ambient-primary-b`、`.ambient-secondary-a`、`.ambient-secondary-b` 和 `.ambient-soft-wash` 动画声明里的 `60s`。

要修改流动强度，调整 `ambient-primary-a`、`ambient-primary-b`、`ambient-secondary-a`、`ambient-secondary-b` 和 `ambient-soft-wash` 中的 opacity 和 `scale()`。

## 独立声明

本仓库是独立的技术复刻，不隶属于 Microsoft，亦未得到 Microsoft 的认可、赞助或批准。

Microsoft、Microsoft Forms 以及相关名称、商标、产品界面和视觉设计权利均归 Microsoft 所有。

## 许可证

本仓库未授予开源许可证。文件仅用于技术参考和个人学习。
