# cablebuilder – Dokumentation

Tool zur Kabelkalkulation. Funktionen und Einrichtung stehen in `README.md`. Läuft auf `docker03` als Komodo-Stack
`cablebuilder`; die SQLite-Datenbank liegt in `data/`.

## Nach einer Änderung

1. Version in `package.json` und `package-lock.json` erhöhen.
2. **GitHub:** committen und nach `nbt4/cablebuilder` pushen (Branch `master`).
3. **Docker-Image:** `nobentie/cablebuilder:<version>` und `nobentie/cablebuilder:latest` bauen und zu Docker Hub pushen.
