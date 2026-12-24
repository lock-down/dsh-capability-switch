<p align="right"><a href="README.md">中文</a> | <a href="README.en.md">English</a> | <a href="README.ja.md">日本語</a> | <a href="README.es.md">Español</a> | <a href="README.fr.md">Français</a> | <a href="README.de.md">Deutsch</a> | <a href="README.ru.md">Русский</a> | <a href="README.pt.md">Português</a></p>

# DSH Skills-Verwaltung

Ein DSH-Seitenleisten-Plugin zur Verwaltung lokaler Skills. Die Oberfläche nutzt DSH-Theme-Tokens, bettet kein iframe ein und behält den Eintrag `Skills verwalten` bei.

Das globale `~/.agents/skills`-Verzeichnis gelangt nicht in den Modellkatalog. Nur ausdrücklich synchronisierte Skills werden zu DSH hinzugefügt.

## Funktionen

- Skills auf Benutzer- und Projektebene suchen, erstellen, bearbeiten, aktivieren, deaktivieren und löschen.
- Den globalen Agent-Skill-Bestand vor dem Modell verbergen und nur ausgewählte Skills synchronisieren.
- Symlink- und Kopiermodus, Anzeige des Synchronisierungsmodus, Vorschau und Sicherung vor dem Ersetzen.
- Mehrfachauswahl per Kontrollkästchen und Löschen in einem Schritt.
- `.zip`-Skill-Pakete per Drag & Drop oder Dateiauswahl importieren.
- Automatische Updates für npm-Installationen und GitHub-Release-Hinweise.

## Installation

```bash
dsh plugin --profile desktop add dsh-capability-switch
```

Für eine Quellinstallation das Repository klonen, `npm install --ignore-scripts` ausführen und das Verzeichnis in DSH unter **Plugins → Plugin hinzufügen** auswählen. Die aktuelle Version ist unter DSH `0.4.0-alpha.1` verifiziert.

## Sprachen

Die Oberfläche folgt **DSH-Einstellungen → Allgemein → Sprache** und unterstützt die acht Sprachen `zh`, `en`, `ja`, `es`, `fr`, `de`, `ru` und `pt`. Beim Sprachwechsel wird die Oberfläche automatisch aktualisiert.

Skill-Listen werden nicht übersetzt. Namen, Beschreibungen und SKILL.md-Inhalte bleiben in ihrer Originalsprache.

## Daten und Berechtigungen

Zugriff auf lokale Dateien in `~/.dsh/skills`, `~/.agents/skills` und `~/.dsh/capability-switch`. Netzwerkzugriff ist auf die npm-Registry (Auto-Update) und die GitHub-Releases-API (Release-Hinweise) beschränkt. Skills und Anmeldedaten werden nicht hochgeladen.

## Dokumentation

Die vollständige Dokumentation steht auf [English](README.en.md) oder [中文](README.md) bereit.

## Lizenz

[MIT](LICENSE)
