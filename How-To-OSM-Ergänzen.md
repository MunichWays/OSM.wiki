# Vorbereitung
- Radnetzvergleich OSM/REM/MunichWays: https://t1p.de/Radnetzvergleich (Carto). Wird immer montags aktualisiert.
- OSM Karte aktueller Abdeckungsgrad zu class:bicycle: https://t1p.de/OSM-class-bicycle (Stand Realtime aus OSM per Overpass Turbo)
- [Testdokumentation Routenführung vorher/nacher](https://docs.google.com/document/d/1fwQXkzKgMcTqa7S14qh6_7GqVkc463riyDnxzr6dWTI/edit?usp=sharing)
# OSM Editieren
- {OSM Karte](https://openstreetmap.de/karte/) öffnen und Bearbeitungsmodus wählen
- Wege Abschnitte editieren und Tag "class:bicycle" sowie Key smoothness eingeben bzw. aktualisieren. Siehe [OSM-RadlVorrang-Netz-für-MüCnchen](https://github.com/MunichWays/OSM/wiki/OSM-RadlVorrang-Netz-f%C3%BCr-M%C3%BCnchen)
- sowohl die MunichWays-Strecke als auch die bisher vorgeschlagenen Routen mit den Attributen class_bicyle und smoothness auf-/ bzw. abwerten, siehe Excel-Übersicht [nützliche OSM-Tags_Fahrrad](https://docs.google.com/spreadsheets/d/151uN6YyhIsllj86WHtj9Z4nqbYISDtcZPmmjrtD0WQ8/edit?usp=sharing)
- Änderungen hochladen
Änderungssatz-Kommentar: "class:bicycle nach einheitlichem Berwertungsstandard, siehe https://wiki.openstreetmap.org/wiki/User:MunichWays#Routing_nach_Bewertungsschl%C3%BCssel_(Tag_%22class:bicycle%22)"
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

- OSM Karte aktueller Abdeckungsgrad zu class:bicycle: https://t1p.de/OSM-class-bicycle
- Radnetzvergleich OSM/REM/MunichWays: https://t1p.de/Radnetzvergleich (Carto)
- [Test Routenführung](https://docs.google.com/document/d/1fwQXkzKgMcTqa7S14qh6_7GqVkc463riyDnxzr6dWTI/edit?usp=sharing)
- mindestens einen Tag warten
- Ergebnis mit [Graphhopper](https://graphhopper.com/) kontrollieren

Carto Karte aktualisieren: [OSM-class:bicycle-dataset-aktualisieren](https://github.com/MunichWays/Carto/wiki/OSM-class:bicycle-dataset-aktualisieren)


