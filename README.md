# Zen Glass

Two free app themes for [Orca](https://orca.dev) by **PerronLab**. A quiet sidebar keeps the active workspace visible with a translucent highlight. Light pairs pearl gray with white. Dark pairs charcoal with graphite.

![Light and dark project sidebars in Zen Glass](images/cover.png)

## Install

Requires Orca 1.4.246 or later. The plugin contains two color palettes, runs no code and requests no permissions.

1. Open **Settings → Plugins**. Search for **Zen Glass** by **PerronLabIO** in the Community catalog. You can also choose **Add plugin → From a Git URL** and paste `https://github.com/PerronLabIO/zen-glass`.
2. Select **Install**.
3. In **Settings → Appearance**, choose **Zen Glass Light** for *Light theme* and **Zen Glass Dark** for *Dark theme*. Choose **System** to follow your device.

You can also install the plugin from the Orca CLI.

```sh
orca plugin install PerronLabIO/zen-glass@v1.0.1
```

[View Light](images/light.png) · [View Dark](images/dark.png)

## Optional native sidebar blur on macOS

Standard Orca paints an opaque sidebar. The theme changes its colors and selection highlights. For a sidebar that blurs the desktop behind the window, see the [separate macOS source patch and build instructions](https://github.com/PerronLabIO/zen-glass/releases/tag/v1.0.1). The patch targets Orca 1.4.326 and requires building Orca from source.

## License

Free to install and use. All other rights reserved except as stated in the [Zen Glass Community License](LICENSE).
