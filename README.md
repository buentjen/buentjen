# Hallo, ich bin Dominik

Ich betreibe ein Homelab und beschäftige mich mit Self-Hosting, Heimautomatisierung und Netzwerken. Auf GitHub melde ich mich vor allem zu Wort, wenn ich etwas getestet, einen Fehler eingegrenzt oder einen Verbesserungsvorschlag habe – gern mit Logs und reproduzierbaren Schritten.

## Mein Homelab

Alles läuft auf einem einzigen, stromsparenden Mini-PC – einem **Fujitsu Futro S9010n** mit Intel Pentium Silver J5040 (4 Kerne) und 16 GB RAM. Als Virtualisierungsplattform kommt **Proxmox VE** zum Einsatz.

Das Konzept dahinter:

- **Ein Dienst pro Container:** Fast alles läuft in eigenen LXC-Containern, damit Dienste sauber voneinander getrennt sind und sich einzeln sichern, aktualisieren und neu starten lassen. Nur Home Assistant läuft als eigene VM mit Home Assistant OS.
- **Docker, wo es sinnvoll ist:** Einige Dienste laufen als Docker-Container innerhalb ihres LXC, wenn das die einfachste Betriebsart ist.
- **Getrennter Speicher:** System und Container liegen auf SSDs, große Mediendaten auf einer separaten Festplatte. Backups landen zusätzlich auf einem externen Ziel.
- **Zugriff nur über Reverse Proxy:** Dienste sind von außen ausschließlich über einen Reverse Proxy mit HTTPS erreichbar, Verwaltungsoberflächen bleiben aufs Heimnetz beschränkt.
- **Monitoring inklusive:** Node64/Monitor64 behält Server, Dienste und Netzwerk im Blick.

### Die Dienste im Überblick

| Dienst | Typ | Zweck |
| --- | --- | --- |
| Home Assistant OS | VM | Heimautomatisierung |
| Node64 / Monitor64 | LXC + Docker | Monitoring und Netzwerkübersicht |
| Paperless-ngx | LXC | Dokumentenarchiv mit OCR |
| Jellyfin | LXC | Medienserver |
| Silo | LXC + Docker | Media-Streaming für Filme und Serien mit Hardware-Transcoding und Jellyfin-kompatibler API |
| MeTube | LXC | Videos herunterladen |
| Scrob | LXC + Docker | Media-Tracker für Watch-History, Bewertungen und Watchlists, synchronisiert mit dem Medienserver |
| Yuvomi | LXC | Familien- und Haushaltsplaner für Kalender, Aufgaben, Einkaufslisten, Essensplanung und mehr |
| Mealie | LXC | Rezeptverwaltung |
| Wallos | LXC | Abonnements verwalten |
| Hugo | LXC | Statische Website |

## Meine Schwerpunkte

- Saubere Trennung von Diensten, Daten und Zugriffsrechten
- Betrieb mit wenig Energieverbrauch
- Automatisierung und zentrale Heimsteuerung
- Monitoring mit belastbaren Logs und Warnungen
- Regelmäßige Backups mit zusätzlichen externen Sicherungen
- HTTPS-Zugriff über einen Reverse Proxy und eingeschränkte Verwaltungszugriffe

## Projekte, in denen ich aktiv bin

- [Node64 / Monitor64](https://github.com/ipv64net/node64) – Monitoring fürs Homelab
- [Home Assistant](https://github.com/home-assistant/core) – Heimautomatisierung
- [Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) – Dokumentenmanagement
