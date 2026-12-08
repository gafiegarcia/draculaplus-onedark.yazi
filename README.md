# Dracula+ / One Dark

Yazi's default UI in the [Dracula+](https://github.com/mbadolato/iTerm2-Color-Schemes) palette (neutral gray, bright colors), with [One Dark](https://github.com/zed-industries/zed/tree/main/assets/themes/one) syntax highlighting ported from Zed.

- **UI:** Yazi's default dark theme, recolored: every color pinned to a Dracula+ hex value instead of your terminal's ANSI palette. The status bar pills always have an explicit text color, so the mode label stays readable in any terminal (e.g. `NOR` is `#212121` on `#82AAFF`, 7.0:1).
- **Syntax:** Zed's One Dark syntax colors mapped onto TextMate scopes, so code previews match the editor.

## 👀 Preview

<img src="preview.png" width="600" />

## 🎨 Installation

```sh
ya pkg add gafiegarcia/draculaplus-onedark
```

## ⚙️ Usage

To set it as your dark flavor, change the content of your `theme.toml` to:

```toml
[flavor]
dark = "draculaplus-onedark"
```

Make sure your `theme.toml` doesn't contain anything other than `[flavor]`, unless you want to override certain styles of this flavor.

See the [Yazi flavor documentation](https://yazi-rs.github.io/docs/flavors/overview) for more details.

Pairs well with [one-light](https://github.com/gafiegarcia/one-light.yazi) as the light flavor.

## 📜 License

The flavor is MIT-licensed, and the included tmTheme is also MIT-licensed (colors from the One theme by GitHub Inc., as shipped in Zed).

Check the [LICENSE](LICENSE) and [LICENSE-tmtheme](LICENSE-tmtheme) file for more details.
