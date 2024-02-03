# Fehlende OSM Strecken finden

## mit RadlNavi
- gehe zu [RadlNavi ](https://www.radlnavi.de/)
- gib eine beliebige Route ein
- fehlgehende class:bicycle Strecken werden in grau angezeigt
- ggf. später die OSM Daten in RadlNavi aktualisieren: siehe https://github.com/MunichWays/radlnavi/wiki#osm-daten-aktualisieren

## per Karte Radnetzvergleich 
- Radnetzvergleich OSM/REM/MunichWays: https://t1p.de/Radnetzvergleich (Carto). Wird immer montags aktualisiert.
- OSM Karte aktueller Abdeckungsgrad zu class:bicycle: https://t1p.de/OSM-class-bicycle (Stand Realtime aus OSM per Overpass Turbo)
- [Testdokumentation Routenführung vorher/nacher](https://docs.google.com/document/d/1fwQXkzKgMcTqa7S14qh6_7GqVkc463riyDnxzr6dWTI/edit?usp=sharing)
# OSM Editieren
- [OSM Karte](https://openstreetmap.de/karte/) öffnen und Bearbeitungsmodus wählen
- nah ran zoomen auf die gewünschte Stelle in der Karte
- Wege Abschnitte editieren, hier Tag "class:bicycle" sowie Key smoothness eingeben bzw. aktualisieren. Bewertungsschema siehe [OSM-RadlVorrang-Netz-für-München](https://github.com/MunichWays/OSM/wiki/OSM-RadlVorrang-Netz-f%C3%BCr-M%C3%BCnchen)
- alle MunichWays-Strecken mit den Attributen class_bicyle und smoothness auf-/ bzw. abwerten
- weitere Tags siehe Excel-Übersicht [nützliche OSM-Tags_Fahrrad](https://docs.google.com/spreadsheets/d/151uN6YyhIsllj86WHtj9Z4nqbYISDtcZPmmjrtD0WQ8/edit?usp=sharing)
- Änderungen hochladen, Änderungssatz-Kommentar kurz halten: "class:bicycle ...
## Mit JOSM lokal editieren
Das Programm JOSM bringt einige Annehmlichkeiten mit beim editieren von OSM Daten.
- [JOSM WikiStart](https://josm.openstreetmap.de/wiki/WikiStart)
- [JOSM Introduction](https://josm.openstreetmap.de/wiki/Introduction)
### How-to JOSM
- Kartenausschnitt nicht zu groß wählen und "Daten herunterladen"
- Menü Hintergrund "Bing Luftbild" auswählen
- Weg anklicken und auf "Hinzufügen" klicken
- Schlüssel: "class:bicycle", Wert: "2" (grün),"1" (gelb),"-1" (rot) oder "-2" (schwarz)
- Menüleiste grüner Pfeil hoch "Änderungen ... hochladen..."
- es werden Hinweise zu möglicherweise bereits bestehenden Fehlern in OSM angezeigt, die in der Regel ignoriert werden können.
- Hilfreiche zusätzliche Icons in der Menüleiste: Menü Bearbeiten > Einstellungen > Symbolleiste 
- noch ein grüner Pfeil runter mit Funktion "in aktueller Ansicht herunterladen" zum nachladen der Kartendaten vom OSM-Server im aktuellen Ausschnitt. 
- Linie teilen
 
# Ergebnis prüfen

### sofort
- **Overpass Turbo** OSM Karte aktueller Abdeckungsgrad zu class:bicycle: https://t1p.de/OSM-class-bicycle
### wöchentlich montags
- **Carto** Radnetzvergleich OSM/REM/MunichWays: https://t1p.de/Radnetzvergleich
- Carto Karte aktualisieren: [OSM-class:bicycle-dataset-aktualisieren](https://github.com/MunichWays/Carto/wiki/OSM-class:bicycle-dataset-aktualisieren)
### bei Bedarf
- **RadlNavi** OSM Daten aktualisieren: siehe https://github.com/MunichWays/radlnavi/wiki#osm-daten-aktualisieren
### mindestens einen Tag warten
- [Test Routenführung](https://docs.google.com/document/d/1fwQXkzKgMcTqa7S14qh6_7GqVkc463riyDnxzr6dWTI/edit?usp=sharing)
- **[Graphhopper](https://graphhopper.com/)** Ergebnis kontrollieren

