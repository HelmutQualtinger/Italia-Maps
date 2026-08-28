# Italia Maps

Interaktive Choroplethenkarte der 107 italienischen Provinzen — Einkommen, Lebenserwartung,
Geburtenrate, mittlere Jahrestemperatur, Jahresniederschlag, Bevölkerungsdichte,
Live-Temperatur, stärkste Partei bei der Parlamentswahl 2022, Arbeitslosenquote,
Schulniveau (INVALSI) und Ausländeranteil, mit Sprachauswahl (DE/IT/EN) und Dark Mode.

![Vorschau: Einkommen, Lebenserwartung & Geburtenrate der italienischen Provinzen](og-image.png)

**[→ Karte öffnen](https://helmutqualtinger.github.io/Italia-Maps/)**

## Kennzahlen

- Durchschnittseinkommen (MEF, Steuerjahr 2022)
- Lebenserwartung bei Geburt (ISTAT, 2023)
- Geburtenrate — Kinder pro Frau (ISTAT, 2023)
- Mittlere Jahrestemperatur (ISTAT, meteoklimatische Tabellen, 2023)
- Jahresniederschlag (ISTAT, meteoklimatische Tabellen, 2023)
- Bevölkerungsdichte (ISTAT, 1. Januar 2025)
- Aktuelle Temperatur — live via Open-Meteo
- Stärkste Partei bei der Parlamentswahl 2022 (Ministero dell'Interno / Eligendo)
- Arbeitslosenquote (ISTAT, Arbeitskräfteerhebung, 2023)
- Schulniveau (INVALSI, Klasse 10, Schuljahr 2025/26 — nur auf Regionsebene aufgelöst)
- Ausländeranteil (ISTAT, 1. Januar 2025)

Jede Kennzahl lässt sich als absoluter Wert oder als Rang unter allen 107 Provinzen anzeigen.

## Verwendung

Die Karte ist eine einzelne, eigenständige HTML-Datei ohne Build-Schritt und ohne Abhängigkeiten.

```bash
python3 -m http.server 8731
# http://localhost:8731/index.html öffnen
```

Ein direktes Doppelklick-Öffnen der Datei funktioniert ebenfalls.

## Datenquellen

MEF (Ministero dell'Economia e delle Finanze), ISTAT, INVALSI, Ministero dell'Interno
(Eligendo) und Open-Meteo. Details und genaue Herkunft jeder Kennzahl (inkl. der
Sud-Sardegna- und Valle-d'Aosta-Sonderfälle) stehen in [CLAUDE.md](CLAUDE.md).

## Verwandte Projekte

- [Germany Maps](https://github.com/HelmutQualtinger/Germany-Maps) — dieselbe Karte für die
  401 deutschen Landkreise und kreisfreien Städte.
- [Svizzera Maps](https://github.com/HelmutQualtinger/Svizzera-Maps) — dieselbe Karte für die
  26 Schweizer Kantone.
- [Austria Maps](https://github.com/HelmutQualtinger/Austria-Maps) — dieselbe Karte für die
  94 österreichischen politischen Bezirke.
