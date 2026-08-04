# MS Forms CSS Themes

CSS-parameter recreations of four Microsoft Forms background themes.

The static files recreate the observed CSS gradient parameters. The animated files add a slow same-palette motion layer named Ambient Flow.

Live page:
https://fionviber.github.io/Microsoft-Forms-CSS-Themes/

## Capture

- Package timestamp: 2026-08-04 13:43:36 +08:00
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

The animation uses three CSS gradient layers:

- `--gradient-a`: the base static recreation
- `--gradient-b`: a slightly stronger same-palette variant
- `--gradient-c`: a softer same-palette variant

The layers cross-fade and move through these keyframes:

- `ambient-flow-a`
- `ambient-flow-b`
- `ambient-flow-c`

Each loop is set to `60s`.

## Editing

For static files, edit the `body { background: ... }` declaration in the matching file under `html/`.

For animated files, edit these values in `.ms-forms-ambient-flow`:

- `--theme-base`
- `--gradient-a`
- `--gradient-b`
- `--gradient-c`

To change the speed, edit the animation duration on `.layer-a`, `.layer-b`, and `.layer-c`.

To change the movement, edit the `translate3d()`, `scale()`, and `rotate()` values in `ambient-flow-a`, `ambient-flow-b`, and `ambient-flow-c`.

## Independence

This repository is an independent technical recreation. It is not affiliated with, endorsed by, sponsored by, or approved by Microsoft.

Microsoft, Microsoft Forms, and related names, trademarks, product interfaces, and visual design rights belong to Microsoft.

## License

No open-source license is granted for this repository. The files are published for technical reference and personal study only.
