---
title: SAV "Jovanka Bončić"
summary: Die Website von SAV "Jovanka Bončić", einer Vereinigung serbischer Studierender und Akademiker in Deutschland. Eine serverseitig gerenderte Angular-Seite auf Englisch, Deutsch und Serbisch, mit einem PostgreSQL-Backend, das Neuigkeiten aus einem geteilten Google-Drive-Ordner übernimmt.
tags: [Angular, TypeScript, PostgreSQL, Docker]
role: Alleinige Entwicklung
year: 2026
url: https://savjovankaboncic.org/
---

SAV „Jovanka Bončić“ ist eine Vereinigung serbischer Studierender und Angehöriger der akademischen Gemeinschaft in Deutschland, gegründet von Studierenden der TU Darmstadt und der Goethe-Universität Frankfurt. Namensgeberin ist Jovanka Bončić-Katerinić, die 1913 an der Technischen Hochschule Darmstadt als erste Frau in Deutschland einen Ingenieurabschluss erwarb. Website und Backend wurden komplett allein entwickelt, vom ersten Commit bis zur Live-Seite.

Die Seite ist eine Angular-22-Anwendung ohne zone.js, die bei jeder Anfrage auf dem Server gerendert wird, auf Englisch, Deutsch oder Serbisch. Die gewählte Sprache wird in einem einzigen Cookie gespeichert, sodass jede Seite bereits übersetzt ankommt, ohne kurz in der falschen Sprache aufzublitzen. Jede Seite hält ihre Texte in Markdown-Dateien direkt daneben, eine pro Sprache, sodass die Vereinigung Inhalte ändern kann, ohne Code anzufassen.

Hinter der Neuigkeiten-Seite steht eine PostgreSQL-Datenbank, mit der die Redaktion jedoch nie in Berührung kommt. Sie schreibt Artikel als Markdown in einem geteilten Google-Drive-Ordner, ein Ordner pro Artikel mit Übersetzungen und Bildern, und der Server spiegelt diesen Ordner alle paar Minuten in einer einzigen Transaktion in die Datenbank. Gelesen wird über die offizielle Drive-API, mit dem öffentlichen Freigabelink des Ordners als Rückfallebene, wenn kein Schlüssel vorhanden ist. Bilder werden nur dann erneut heruntergeladen, wenn sich ihre Prüfsumme geändert hat, und ein fehlerhafter Artikel wird mit einer Warnung übersprungen, statt die ganze Synchronisierung abzubrechen. Fehlt eine deutsche oder serbische Übersetzung, wird der englische Text angezeigt, und die Datenbank selbst stellt sicher, dass jeder Artikel einen hat.

Im Betrieb läuft die Datenbank in Docker und ist nur vom Server selbst erreichbar, und die Seite meldet sich mit einer gewöhnlichen Rolle statt eines Superusers an. Ein Einrichtungsskript mit einem einzigen Befehl, eine native Alternative für Rechner ohne Docker und ein in sich geschlossener Build, der die Datenbankdateien neben dem Server mitliefert, machen Deployment und Übergabe einfach.

Die Gestaltung greift den Beruf der Namensgeberin auf: architektonische Strichzeichnungen in den Ecken, ornamentale Trennlinien, ein Hintergrund aus wie mit Bleistift geschriebenen Wörtern über Archivfotos sowie ein helles und ein dunkles Design. Die Handschrift wurde per Skript um die serbischen Buchstaben č, ć und đ erweitert, die ihr fehlten. Auf Smartphones werden die animierten Ebenen abgeschaltet, und die Seitenstruktur wird schrittweise hydriert, damit die erste Darstellung schnell bleibt.

<a href="https://savjovankaboncic.org/" target="_blank" rel="noopener">Zur Website</a>

## Highlights

 - Serverseitiges Rendering mit Angular 22 in drei Sprachen
 - Synchronisierung von Google Drive nach PostgreSQL, ganz ohne Code für die Redaktion
 - Englischer Rückfalltext für fehlende Übersetzungen, von der Datenbank erzwungen
 - Docker-Deployment mit Einrichtung per einzelnem Befehl und eigenständigem Build
 - Schrittweise Hydrierung und Optimierungen für Smartphones
