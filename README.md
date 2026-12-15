<div align="center">

<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/brand/logo-180.png" alt="" width="96">

# Glasshaus Themes

**The four Home Assistant themes that go with the [Glasshaus](https://github.com/masiwan-labs/glasshaus) cards.**

**English** · [Français](README.fr.md)

<a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=masiwan-labs&amp;repository=glasshaus-themes&amp;category=theme"><img alt="Install the themes" src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/brand/button-install-themes.png" height="46"></a>

<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/images/preview-themes.png" alt="The home view on a computer and two phones, in the Midnight, Frost and Pastel themes" width="100%">

</div>

## Themes

<p align="center">
<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/images/themes/theme-midnight.png" alt="Glasshaus Midnight: dark glass over a blue and amber night" width="49%">
<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/images/themes/theme-frost.png" alt="Glasshaus Frost: bright, white frosted glass" width="49%">
</p>
<p align="center">
<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/images/themes/theme-pastel.png" alt="Glasshaus Pastel: soft lavender, dark round buttons" width="49%">
<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/images/themes/theme-auto.png" alt="Glasshaus Auto: Frost by day, Midnight at night (recommended)" width="49%">
</p>

## Install

<p><a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=masiwan-labs&amp;repository=glasshaus-themes&amp;category=theme"><img alt="Install the themes" src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/brand/button-install-themes.png" height="46"></a></p>

1. Press **Install the themes**, or in *Settings › Marketplace*, **Add from link**:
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
