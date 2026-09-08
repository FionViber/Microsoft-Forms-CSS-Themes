# MS Forms CSS Themes

Translations: [Simplified Chinese](README.zh-CN.md)

CSS-parameter recreations of four Microsoft Forms background themes.

The static files recreate the observed CSS gradient parameters. The animated files add same-palette CSS-only Ambient Flow backgrounds with stronger diagonal color movement.

Live page:
https://fionviber.github.io/Microsoft-Forms-CSS-Themes/

## Screenshots

### Theme Overview

![Theme overview](screenshots/theme-overview.png)

### Ambient Flow States

![Ambient Flow states](screenshots/ambient-flow-states.png)

## Capture

- Package timestamp: 2026-08-04 13:43:36 +08:00
- Animation update: 2026-09-08
- Source package SHA-256: `819E07C469C7092044C13E089432EA596009070B1E15E68CCAE58A8B6AB695B5`
- PNG size: 3840 x 2160
- Static HTML: scalable CSS gradients
- Animated HTML: standalone CSS-only Ambient Flow backgrounds

## Static Files

| Theme | HTML | PNG |
| --- | --- | --- |
| Gradient Blue-Green | [`html/gradient-blue-green.html`](html/gradient-blue-green.html) | [`images/gradient-blue-green.png`](images/gradient-blue-green.png) |
| Gradient Purple Blue | [`html/gradient-purple-blue.html`](html/gradient-purple-blue.html) | [`images/gradient-purple-blue.png`](images/gradient-purple-blue.png) |
| Gradient Yellow Pink | [`html/gradient-yellow-pink.html`](html/gradient-yellow-pink.html) | [`images/gradient-yellow-pink.png`](images/gradient-yellow-pink.png) |
| Gradient Lavender Blue | [`html/gradient-lavender-blue.html`](html/gradient-lavender-blue.html) | [`images/gradient-lavender-blue.png`](images/gradient-lavender-blue.png) |

## Animated Files

| Theme | Ambient Flow HTML |
| --- | --- |
| Gradient Blue-Green | [`html/gradient-blue-green-ambient-flow.html`](html/gradient-blue-green-ambient-flow.html) |
| Gradient Purple Blue | [`html/gradient-purple-blue-ambient-flow.html`](html/gradient-purple-blue-ambient-flow.html) |
| Gradient Yellow Pink | [`html/gradient-yellow-pink-ambient-flow.html`](html/gradient-yellow-pink-ambient-flow.html) |
| Gradient Lavender Blue | [`html/gradient-lavender-blue-ambient-flow.html`](html/gradient-lavender-blue-ambient-flow.html) |

## Static CSS Parameters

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

The third Gradient Yellow Pink alpha value is preserved as captured in the static HTML.

### Gradient Lavender Blue

```css
radial-gradient(at 91% 12%, hsla(211, 87%, 84%, 1) 0, transparent 50%),
radial-gradient(at 9% 13%, hsla(185, 93%, 91%, 1) 0, transparent 50%),
radial-gradient(at 91% 89%, hsla(185, 93%, 91%, 1) 0, transparent 50%),
radial-gradient(at 9% 88%, hsla(239, 100%, 86%, 1) 0, transparent 50%),
hsla(7, 0%, 100%, 1)
```

## Ambient Flow

Ambient Flow is based on the static CSS gradients. Each animated HTML file keeps the theme inside its own color family. It does not use global hue rotation.

The animation uses five CSS layers:

- `--primary-diagonal-a`: the stronger color pair at one diagonal
- `--primary-diagonal-b`: the same stronger color pair at the opposite diagonal
- `--secondary-diagonal-a`: the softer color pair at one diagonal
- `--secondary-diagonal-b`: the softer color pair at the opposite diagonal
- `--soft-wash`: a low-contrast center wash

The primary and secondary diagonals cross-fade over a 60-second loop, then return to the starting state.

## Editing

For static files, edit the `body { background: ... }` declaration in the matching file under `html/`.

For animated files, edit these values in `.ms-forms-ambient-flow`:

- `--theme-base`
- `--center-wash`
- `--primary-diagonal-a`
- `--primary-diagonal-b`
- `--secondary-diagonal-a`
- `--secondary-diagonal-b`
- `--soft-wash`

To change the speed, edit the `60s` duration on the `.ambient-primary-a`, `.ambient-primary-b`, `.ambient-secondary-a`, `.ambient-secondary-b`, and `.ambient-soft-wash` animation declarations.

To change the movement strength, edit the opacity and `scale()` values in `ambient-primary-a`, `ambient-primary-b`, `ambient-secondary-a`, `ambient-secondary-b`, and `ambient-soft-wash`.

## Independence

This repository is an independent technical recreation. It is not affiliated with, endorsed by, sponsored by, or approved by Microsoft.

Microsoft, Microsoft Forms, and related names, trademarks, product interfaces, and visual design rights belong to Microsoft.

## License

No open-source license is granted for this repository. The files are published for technical reference and personal study only.
