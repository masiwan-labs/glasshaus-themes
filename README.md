<div align="center">

<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/brand/logo-180.png" alt="" width="96">

# Glasshaus Themes

**The four Home Assistant themes that go with the [Glasshaus](https://github.com/masiwan-labs/glasshaus) cards.**

**English** · [Français](README.fr.md)

<a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=masiwan-labs&amp;repository=glasshaus-themes&amp;category=theme"><img alt="Install in Home Assistant" src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/brand/button-install.png" width="277"></a>

<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/images/preview-themes.png" alt="The home view on a computer and two phones, in the Midnight, Frost and Pastel themes" width="100%">

</div>

| Theme | Mood |
| --- | --- |
| **Glasshaus Midnight** | Dark, deep blue with warm glows |
| **Glasshaus Frost** | Light, icy and bright |
| **Glasshaus Pastel** | Soft, light pastel colours |
| **Glasshaus Auto** | Frost in light mode, Midnight in dark mode (recommended) |

## Install

1. Press the **Install in Home Assistant** button above, or in *Settings › Marketplace*, **Add from link**:
   `masiwan-labs/glasshaus-themes`, type **Theme**.
2. **Install**. Home Assistant loads the themes right away: no restart, no file to copy.
3. Install the [Glasshaus cards](https://github.com/masiwan-labs/glasshaus) too, then run their **setup wizard**:
   it uses the theme on every page it creates.

To use a theme everywhere on one device: *Profile › Theme*.

**Nothing in the theme list?** Your `configuration.yaml` must contain the lines below.
Home Assistant writes them on a new install; add them back if they were removed, then restart once.

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

## Updates

The Marketplace announces each new version. The themes follow the Glasshaus releases: same version numbers,
copied here automatically. Questions and bug reports go to the [Glasshaus repository](https://github.com/masiwan-labs/glasshaus/issues).

## Licence

[MIT](LICENSE) · made by [masiwan-labs](https://github.com/masiwan-labs)
