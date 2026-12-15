<div align="center">

<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/brand/logo-180.png" alt="" width="96">

# Glasshaus Themes

**Les quatre thèmes Home Assistant qui accompagnent les cards [Glasshaus](https://github.com/masiwan-labs/glasshaus).**

[English](README.md) · **Français**

<a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=masiwan-labs&amp;repository=glasshaus-themes&amp;category=theme"><img alt="Installer les thèmes" src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/brand/button-install-themes-fr.png" height="46"></a>

<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/images/preview-themes.png" alt="L'accueil sur ordinateur et deux téléphones, dans les thèmes Midnight, Frost et Pastel" width="100%">

</div>

## Thèmes

<p align="center">
<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/images/themes/theme-midnight-fr.png" alt="Glasshaus Midnight : verre sombre sur une nuit bleue et ambre" width="49%">
<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/images/themes/theme-frost-fr.png" alt="Glasshaus Frost : verre blanc dépoli, lumineux" width="49%">
</p>
<p align="center">
<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/images/themes/theme-pastel-fr.png" alt="Glasshaus Pastel : lavande douce, boutons ronds sombres" width="49%">
<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/images/themes/theme-auto-fr.png" alt="Glasshaus Auto : Frost le jour, Midnight la nuit (conseillé)" width="49%">
</p>

## Installer

<p><a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=masiwan-labs&amp;repository=glasshaus-themes&amp;category=theme"><img alt="Installer les thèmes" src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/brand/button-install-themes-fr.png" height="46"></a></p>

1. Appuyer sur **Installer les thèmes**, ou dans *Paramètres › Marketplace*, **Ajouter depuis un lien** :
   `masiwan-labs/glasshaus-themes`, type **Thème**.
2. **Installer**. Home Assistant charge les thèmes tout de suite : pas de redémarrage, pas de fichier à copier.
3. Installer aussi les [cards Glasshaus](https://github.com/masiwan-labs/glasshaus), puis lancer leur **assistant de démarrage** :
   il applique le thème à chaque page qu'il crée.

Pour utiliser un thème partout sur un appareil : *Profil › Thème*.

**Rien dans la liste des thèmes ?** Le fichier `configuration.yaml` doit contenir les lignes ci-dessous.
Home Assistant les écrit lors d'une nouvelle installation ; les remettre si elles ont été retirées, puis redémarrer une fois.

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

## Mises à jour

Le Marketplace annonce chaque nouvelle version. Les thèmes suivent les releases de Glasshaus : mêmes numéros de version,
copiés ici automatiquement. Questions et signalements de bugs : [dépôt Glasshaus](https://github.com/masiwan-labs/glasshaus/issues).

## Licence

[MIT](LICENSE) · fait par [masiwan-labs](https://github.com/masiwan-labs)
