<div align="center">

<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/brand/logo-180.png" alt="" width="96">

# Glasshaus Themes

**Les quatre thèmes Home Assistant qui accompagnent les cards [Glasshaus](https://github.com/masiwan-labs/glasshaus).**

[English](README.md) · **Français**

<a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=masiwan-labs&amp;repository=glasshaus-themes&amp;category=theme"><img alt="Installer dans Home Assistant" src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/brand/button-install.png" width="277"></a>

<img src="https://raw.githubusercontent.com/masiwan-labs/glasshaus/main/docs/images/preview-themes.png" alt="L'accueil sur ordinateur et deux téléphones, dans les thèmes Midnight, Frost et Pastel" width="100%">

</div>

| Thème | Ambiance |
| --- | --- |
| **Glasshaus Midnight** | Sombre, bleu nuit avec des lueurs chaudes |
| **Glasshaus Frost** | Clair, givré et lumineux |
| **Glasshaus Pastel** | Doux, couleurs pastel claires |
| **Glasshaus Auto** | Frost en mode clair, Midnight en mode sombre (conseillé) |

## Installer

1. Appuyer sur le bouton **Installer dans Home Assistant** ci-dessus, ou dans *Paramètres › Marketplace*, **Ajouter depuis un lien** :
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
