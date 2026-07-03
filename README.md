# b.a. bau — Website Redesign

Redesign der Website für **b.a. bauunternehmung GmbH & Co. KG** (Mönchengladbach) —
Generalunternehmer für schlüsselfertigen Massivbau am Niederrhein.

Eine einzelne, eigenständige `index.html` (kein Build-Schritt, keine Abhängigkeiten).
Schriftart *Archivo* via Google Fonts, Projektbilder vom bestehenden CDN.

## Vorschau

Gehostet über GitHub Pages — siehe den Link in den Repo-Einstellungen (Settings → Pages)
bzw. rechts in der Repo-Beschreibung.

## Lokal ansehen

```bash
python -m http.server 8000
# dann http://localhost:8000 öffnen
```

## Herkunft

Aus dem Claude-Design-Entwurf *BA Bau Redesign* in eine saubere, statische Seite kompiliert:
Template-Ausdrücke wurden durch echtes CSS `:hover`, einen scroll-/IntersectionObserver-basierten
Header-Zustand und ein statisch gerendertes Projekt-Raster ersetzt.
