# MS Forms CSS Themes

CSS-parameter recreations of four Microsoft Forms web background themes.

This is the newer CSS-parameter recreation set. The gradients are rebuilt from observed page CSS parameters, not from Microsoft-published image files.

Live page:
https://fionviber.github.io/Microsoft-Forms-CSS-Themes/

## Capture

- Package timestamp: 2026-08-04 13:43:36 +08:00
- Source package SHA-256: `819E07C469C7092044C13E089432EA596009070B1E15E68CCAE58A8B6AB695B5`
- PNG size: 3840 x 2160
- HTML output: scalable CSS gradient renderings

## Files

| Theme | Standalone HTML | 4K PNG |
| --- | --- | --- |
| Gradient Blue-Green | [`html/gradient-blue-green.html`](html/gradient-blue-green.html) | [`images/gradient-blue-green.png`](images/gradient-blue-green.png) |
| Gradient Purple Blue | [`html/gradient-purple-blue.html`](html/gradient-purple-blue.html) | [`images/gradient-purple-blue.png`](images/gradient-purple-blue.png) |
| Gradient Yellow Pink | [`html/gradient-yellow-pink.html`](html/gradient-yellow-pink.html) | [`images/gradient-yellow-pink.png`](images/gradient-yellow-pink.png) |
| Gradient Lavender Blue | [`html/gradient-lavender-blue.html`](html/gradient-lavender-blue.html) | [`images/gradient-lavender-blue.png`](images/gradient-lavender-blue.png) |

## CSS Parameters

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

The third Gradient Yellow Pink alpha value is preserved as captured.

### Gradient Lavender Blue

```css
radial-gradient(at 91% 12%, hsla(211, 87%, 84%, 1) 0, transparent 50%),
radial-gradient(at 9% 13%, hsla(185, 93%, 91%, 1) 0, transparent 50%),
radial-gradient(at 91% 89%, hsla(185, 93%, 91%, 1) 0, transparent 50%),
radial-gradient(at 9% 88%, hsla(239, 100%, 86%, 1) 0, transparent 50%),
hsla(7, 0%, 100%, 1)
```

## Independence

This repository is an independent technical recreation. It is not affiliated with, endorsed by, sponsored by, or approved by Microsoft.

Microsoft, Microsoft Forms, and related names, trademarks, product interfaces, and visual design rights belong to Microsoft.

## License

No open-source license is granted for this repository. The files are published for technical reference and personal study only.
