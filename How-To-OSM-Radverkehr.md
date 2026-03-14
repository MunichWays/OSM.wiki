# Fahrradabstellanlagen
## Every Door App
So kannst du mitmachen
Das Mitmachen ist ganz einfach – du brauchst kein Vorwissen, nur ein Smartphone:

- [App Every Door](https://every-door.app/?utm_source=chatgpt.com) installieren
- Unterwegs fehlende Fahrradabstellplätze hinzufügen oder vorhandene ergänzen
- Hochladen – beim ersten Mal bei OpenStreetMap anmelden oder kostenlos registrieren

**OSM Tags:**
- `amenity=bicycle_parking`
- `bicycle_parking=stands` - mit Bügel zur Sicherung oder `bicycle_parking=floor` ohne Sicherungsmöglichkeit 
- `capacity=13` (ein Bügel entspricht `capacity=2`)
- `covered=yes` - vor Regen geschützt

Mit Every Door App als zusätzliche Felder:
- "*Mehr...*" und dann Symbol oben rechts, dort "*Attribut hinzufügen*". 
- `capacity:cargo_bike=3`
- `cargo_bike=yes` - wenn genug Platz an normalen Abstellanlagen ist.
- `cargo_bike=designated` (Zusatzzeichen 1010-69)

Oder als Workaround unter Description eintragen (wird beim nächsten Eintrag übernommen, ggf. anpassen!)

👉 [Wiki Radlogistik](https://github.com/MunichWays/OSM/wiki/Radlogistik)
[Overpass-turbo Abfrage bicycle_parking](https://github.com/MunichWays/OSM/wiki/Overpass-turbo#bicycle_parking)

# Radnwege Happy-Bike-Level
Fehlende OSM Strecken finden

## mit RadlNavi
- gehe zu [RadlNavi ](https://www.radlnavi.de/)
- gib eine beliebige Route ein
- fehlgehende class:bicycle Strecken werden in grau angezeigt
- ggf. später die OSM Daten in RadlNavi aktualisieren: siehe https://github.com/MunichWays/radlnavi/wiki#osm-daten-aktualisieren

## per Karte Radnetzvergleich 
- Karte (Carto) OSM/MunichWays Masterliste: OSM Lücken, Fehler, Mapping OSM/Masterliste: https://t1p.de/OSM-Carto-Abgleich . Wird immer montags aktualisiert.
- (Carto Alt: Radnetzvergleich OSM/REM/MunichWays: https://t1p.de/Radnetzvergleich )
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
 siehe https://github.com/MunichWays/OSM/wiki/JOSM
 
# Ergebnis prüfen

### sofort
- **Overpass Turbo** OSM Karte aktueller Abdeckungsgrad zu class:bicycle: https://t1p.de/OSM-class-bicycle
### wöchentlich montags
- Karte (Carto) OSM/MunichWays Masterliste: OSM Lücken, Fehler, Mapping OSM/Masterliste: https://t1p.de/OSM-Carto-Abgleich
- Carto Karte aktualisieren: [OSM-class:bicycle-dataset-aktualisieren](https://github.com/MunichWays/Carto/wiki/OSM-class:bicycle-dataset-aktualisieren)
### bei Bedarf
- **RadlNavi** OSM Daten aktualisieren: siehe https://github.com/MunichWays/radlnavi/wiki#osm-daten-aktualisieren
- [Erste Tests 2023 Routenführung](https://docs.google.com/document/d/1fwQXkzKgMcTqa7S14qh6_7GqVkc463riyDnxzr6dWTI/edit?usp=sharing)
- **[Graphhopper](https://graphhopper.com/)** Ergebnis kontrollieren, mindestens einen Tag warten

