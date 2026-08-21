Alle downloadbaren Daten: [Open Data Portal](https://opendata.muenchen.de/organization/mobilitaetsreferat)

Teilweise aus der Karte heraus unten den I Symbol als Datei herunterladbar:
- [geoportal](https://geoportal.muenchen.de/portal/master/#)
- [karte kühle Orte](https://geoportal.muenchen.de/portal/kuehle_orte/)

## Problem falsches GeoJson Format:
das GeoJSON im OpenData Portal ist in EPSG:25832 (UTM32N) gespeichert und die Koordinaten sind deshalb Meterwerte wie 691744, 5336151 statt Lon/Lat. uMap erwartet praktisch immer WGS84 (EPSG:4326) → deshalb klappt der Import nicht.

## Lösung per Qgis als WGS84 (EPSG:4326) exportieren:
QGIS
- Menü Layer
- Layer hinzufügen
- Vektorlayer hinzufügen…
- Quelle: Datei, Klick Durchsuchen…, Wähle deine Datei
----
In WGS84 (EPSG:4326) exportieren (für uMap)
- Rechtsklick auf den Layer
- Exportieren
- Objekte speichern als…
Dialog-Einstellungen:
- Format: GeoJSON
- Dateiname: mit Pfad auswählen/eingeben
- KBS: EPSG:4326 – WGS 84