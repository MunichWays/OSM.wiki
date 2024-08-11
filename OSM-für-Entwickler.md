# OSM für Entwickler

Die Idee ist, eine eigene fahrradfreundliche Kartendarstellung für die MunichWays App zu erstellen.

Im folgenden werden Hintergrundinformationen gesammelt, die für dieses Vorhaben von interesse sind.

## Kartendarstellung

- [Leaflet](https://leafletjs.com/) Leaflet ist eine der führenden Open-Source JavaScript Bibliothek für interaktive Karten.
- [OpenLayers](https://openlayers.org/) OpenLayers macht es einfach, eine dynamische Karte in jede Webseite einzubauen. Es kann Kartenkacheln, Vektordaten und Marker anzeigen, die aus beliebigen Quellen geladen werden.
- [MapLibre](https://maplibre.org/) MapLibre ist eine Open-Source TypeScript-Bibliothek zur Veröffentlichung von Karten auf einer Website.

### API / SDK

- [MapLibre Native](https://github.com/maplibre/maplibre-native) MapLibre Native ist eine freie und Open-Source Bibliothek zum Veröffentlichen von Karten in eigenen Apps auf verschiedenen Plattformen.
- [Mapbox GL for iOS / Android](https://docs.mapbox.com/mapbox-gl-js/api/) Ist bis zur Version 2.0 Open-Source
- [Carto SDK](https://github.com/CartoDB/mobile-sdk) CARTO Mobile SDK ist ein offenes, Multi-Platform Framework zum Visualisieren von Karten auf mobilen Endgeräten wie Smartphones oder Tablets.

## Kartenkacheln (map tiles)

Webkarten funktionieren, indem Kartenkacheln von einem Kachel Server geladen werden. Unter Kartenrendering versteht man den Prozess, bei dem aus Georaum-Rohdaten eine visuelle Karte erstellt wird.

![maptile](https://github.com/user-attachments/assets/9bf0c91e-7fc1-48b3-b924-52e4b35d5e1a)

Es gibt zwei verschiedene Arten von Kacheln:
  * Raster-Kacheln sind einfach Bilddateien, die bereits gerendert wurden.
  * Vektor-Kacheln hingegen enthalten geografische Daten, die noch gerendert werden müssen.

[OpenMapTiles](https://openmaptiles.org/) OpenMapTiles ist ein Open-Source-Projekt, das darauf abzielt, Weltkarten aus offenen Daten zu erstellen, die auf OpenStreetMap basieren. Es besteht aus einer Reihe von Werkzeugen, mit denen jeder seine eigenen Vektorkartenkacheln (Tiles) aus OpenStreetMap-Daten für das Hosting, das Self-Hosting oder die Offline-Nutzung erstellen kann.

### Open Vector Tile Schema

### Werkzeuge zum Erstellen von Vektor-Kacheln

MBTiles ist ein Dateiformat zum Speichern von Kartenkacheln in einer einzigen Datei. Technisch gesehen handelt es sich um eine SQLite-Datenbank.

### Open Map Styles

## Kartenstil

Der große Vorteil von Vektor-Kacheln ist die Trennung von Daten und Stilen. Daher ist es möglich, dieselben Daten mit mehreren Stilen zu verwenden, die on-the-fly angepasst werden können.

* [Mapbox Style Specification](https://docs.mapbox.com/style-spec/guides/) Die Mapbox Style Specification besteht aus einem Dokument (JSON Datei), das das visuelle Erscheinungsbild einer Karte definiert: 
  * welche Daten gezeichnet werden sollen,
  * in welcher Reihenfolge sie gezeichnet werden sollen und 
  * wie die Daten beim Zeichnen gestaltet werden sollen.
Weitere informationen zu der Spezifikation findest Du [hier](https://github.com/MunichWays/OSM/wiki/Mapbox_Style_Specification).

- [Maputnik](https://maputnik.github.io/) Maputnik ist ein quelloffener visueller Editor für die MapLibre Style Specification.

## Kachel Server
- [OpenMapTiles Server](https://openmaptiles.org/) Für Vektor- und Raster-Kacheln, WM(T)S, eigene Styles, node.js

- [TileServer PHP](https://github.com/maptiler/tileserver-php) TileServer PHP ist ein freies und quelloffenes Projekt, das den OGC WMTS-Standard für vorgerenderte Kartenkacheln (MBTiles-Datei) implementiert. Nur Vektor-Kacheln möglich.
