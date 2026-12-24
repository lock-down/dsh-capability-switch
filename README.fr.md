<p align="right"><a href="README.md">中文</a> | <a href="README.en.md">English</a> | <a href="README.ja.md">日本語</a> | <a href="README.es.md">Español</a> | <a href="README.fr.md">Français</a> | <a href="README.de.md">Deutsch</a> | <a href="README.ru.md">Русский</a> | <a href="README.pt.md">Português</a></p>

# Gestion des Skills DSH

Un plugin de la barre latérale DSH pour gérer les Skills locaux. L'interface utilise les jetons de thème DSH, n'intègre pas d'iframe et conserve l'entrée `Gestion des Skills`.

Le répertoire global `~/.agents/skills` n'entre pas dans le catalogue de Skills du modèle. Seuls les Skills synchronisés explicitement sont ajoutés à DSH.

## Fonctionnalités

- Rechercher, créer, modifier, activer, désactiver et supprimer des Skills utilisateur et projet.
- Masquer le répertoire Agent global du catalogue du modèle et ne synchroniser que les Skills choisis.
- Synchronisation par lien symbolique ou copie, affichage du mode, aperçu et sauvegarde avant remplacement.
- Sélection multiple par cases et suppression par lot.
- Importer des paquets de Skill `.zip` par glisser-déposer ou sélection de fichier.
- Mise à jour automatique des installations npm et notes GitHub Releases.

## Installation

```bash
dsh plugin --profile desktop add dsh-capability-switch
```

Pour une installation depuis les sources, clonez le dépôt, exécutez `npm install --ignore-scripts`, puis sélectionnez le dossier dans DSH via **Plugins → Ajouter un plugin**. La version actuelle est vérifiée sur DSH `0.4.0-alpha.1`.

## Langues

L'interface suit **Paramètres DSH → Général → Langue** et prend en charge les huit langues `zh`, `en`, `ja`, `es`, `fr`, `de`, `ru` et `pt`. Le changement de langue actualise automatiquement l'interface.

La liste des Skills n'est pas traduite. Les noms, descriptions et contenus SKILL.md restent dans leur langue d'origine.

## Données et autorisations

Accès aux fichiers locaux `~/.dsh/skills`, `~/.agents/skills` et `~/.dsh/capability-switch`. L'accès réseau se limite au registre npm (mise à jour automatique) et à l'API GitHub Releases (notes de version). Aucun Skill ni identifiant n'est envoyé.

## Documentation

La documentation complète est disponible en [English](README.en.md) ou [中文](README.md).

## Licence

[MIT](LICENSE)
