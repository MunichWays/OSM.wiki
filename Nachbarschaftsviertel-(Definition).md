# Nachbarschaftsviertel und OSM
## Überblick
Die Einteilung von Nachbarschaftsvierteln in München spielt eine wichtige Rolle für die Stadtplanung, lokale Identität und die Nutzung in OpenStreetMap (OSM). Diese Seite bietet einen Überblick über Begriffe, Definitionen und die verschiedenen administrativen Ebenen in München, sowie Kriterien und Quellen zur Einteilung von Nachbarschaftsvierteln. Ziel ist es, eine klare Orientierung und nützliche Informationen für die Arbeit mit OSM-Daten bereitzustellen.
## Verwaltungsgrenzen in München für OSM
Eine Karte der Nachbarschaftsviertel in München ist unter folgendem Link verfügbar: https://www.munichways.de/karte-nachbarschaftsviertel/ 
# Begriffe und Definitionen
## OpenStreetMap (OSM): 
* Grenze: [DE:Key:boundary](https://wiki.openstreetmap.org/wiki/DE:Key:boundary), [Tag:boundary=administrative](https://wiki.openstreetmap.org/wiki/Tag:boundary%3Dadministrative) 
* Verwaltungsgrenze: [admin_level](https://wiki.openstreetmap.org/wiki/Key:admin_level) 9-11, deutschland: [DE:Grenze#Innerkommunal_admin_level=9-11](https://wiki.openstreetmap.org/wiki/DE:Grenze#Innerkommunal_%E2%80%93_admin_level=9%E2%80%9311)
  * 9: Politische Selbstverwaltung (z. B. Stadtbezirke)
  * 10: Unterteilung ohne Selbstverwaltung (z. B. Bezirksteile)
  * 11: Statistische Unterteilung (z. B. Stadtviertel/Nachbarschaftsviertel)

## Ebenen der Verwaltungsgrenzen in München:
* **Stadtbezirke** (OSM admin_level 9):
  * 25 Stadtbezirke [Wikipedia "Stadtbezirke_Münchens"](https://de.wikipedia.org/wiki/Stadtbezirke_M%C3%BCnchens)
* **Bezirksteile** (OSM admin_level 10):
  * Unterteilung der Stadtbezirke [Wikipedia "Liste_der_Stadtteile_Münchens"](https://de.wikipedia.org/wiki/Liste_der_Stadtteile_M%C3%BCnchens)
* **Nachbarschaftsviertel** (OSM admin_level 11):
  * in der [Mobilitätsstrategie 2035 der Stadt München](https://risi.muenchen.de/risi/dokument/v/8531796)  119 mal "Nachbarschaftsviertel" genannt (auch 40 mal „Quartiere“, nur ein mal "Stadtviertel").
  * im [Geoportal der Stadt München](https://geoportal.muenchen.de/portal/master/?Map/layerIds=851e75b3-b26e-4e19-b3fe-682abb034756,gsm:stadtbezirk,gsm:vablock_bezirksteil,gsm:vablock_viertel_muc&visibility=true,true,true,true&transparency=0,0,0,0&Map/center=[691603,5334760]&Map/zoomLevel=5) “Stadtviertel München” genannt. Ohne Namen, nur mit Nummerierung. Teilweise veraltet.
  * Historische Karte: [Karte der Ortsbezeichnungen](https://upload.wikimedia.org/wikipedia/commons/8/8f/Karte_der_Ortsbezeichnungen_in_M%C3%BCnchen.png)

Der Begriff “Viertel” wird uneinheitlich auf allen drei Ebenen verwendet.

# Kriterien für die Einteilung in Nachbarschaftsviertel
* **Größe**: Überschaubare Flächen, ca. 5.000–10.000 Einwohner (Ausnahmen möglich).
* **Identifikation**: Hohe Identifikation der Bewohner*innen mit ihrem Viertel.
* **Barrieren**: Berücksichtigung von Barrieren wie stark befahrene Straßen, Bahnlinien oder unbewohnte Flächen.
* **Prägende Plätze**: Wichtige Treffpunkte oder charakteristische Orte im Viertel.
* **Bestehende Namen**: Orientierung an bereits etablierten Viertelnamen ([Liste der Stadtteile Münchens](https://de.wikipedia.org/wiki/Liste_der_Stadtteile_M%C3%BCnchens)).

# Quellen
## Wikipedia
* [Liste der Stadtteile Münchens](https://de.wikipedia.org/wiki/Liste_der_Stadtteile_M%C3%BCnchens): Umfassende Informationen zu Stadtteilen und Nachbarschaftsvierteln/Quartieren.
* München Wiki: Weitere Details zu Stadtteilen ([Muenchen Wiki](https://www.muenchenwiki.de/wiki/Stadtteil)).

## Landeshauptstadt München
* **Mobilitätsstrategie 2035**: Informationen zu Nachbarschaftsvierteln ([Strategiedokument im RIS](https://risi.muenchen.de/risi/dokument/v/8531796)).
* **Geoportal München**: Offizielle Karte mit allen administrativen Ebenen. [Link zur Karte](https://geoportal.muenchen.de/portal/master/?Map/layerIds=851e75b3-b26e-4e19-b3fe-682abb034756,gsm:stadtbezirk,gsm:vablock_bezirksteil,gsm:vablock_viertel_muc&visibility=true,true,true,true&transparency=0,0,0,0&Map/center=[691603,5334760]&Map/zoomLevel=5)
  * Themen > Fachdaten > Planen… > Stadtbezirke/Stadtviertel/Bezirksteile
  * Erstellung: 02.05.2018, 05.2024: Bezirksteile und Nachbarschaftsviertel nur mit Nummern ohne Namen.
* **Statistisches Amt München**: Einwohnzahlen bis Ebene Bezirksteil (admin_level=10) [Link zur Karte "Indikatorenatlas München"](https://www.mstatistik-muenchen.de/indikatorenatlas/atlas.html?indicator=i51)

### Andere Seiten der Stadt
* [Rethink München](https://rethink-muenchen.de/quartiere-muenchen/)
  * Neues Denken für unser Klima, Referat für Klima- und Umweltschutz 
  * 2024: 7 Quartiere: [Österreicherviertel](https://rethink-muenchen.de/quartiere/oesterreicherviertel/), [St.-Michael-Straße (Maikäfersiedlung)](https://rethink-muenchen.de/quartiere/stmichael/), [Krüner Platz](https://rethink-muenchen.de/quartiere/kruenerplatz/), [Harthof](https://rethink-muenchen.de/quartiere/harthof/), [Zirler Platz](https://rethink-muenchen.de/quartiere/zirler-platz/), [Parkstrasse](https://rethink-muenchen.de/quartiere/parkstrasse/), [Feldberg-Park](https://rethink-muenchen.de/quartiere/feldberg-park/)
  * 2025 13 Quartiere: plus [Waldtrudering](https://rethink-muenchen.de/quartiere/waldtrudering/), [Harkortweg](https://rethink-muenchen.de/quartiere/harkortweg/), [Schluderstraße](https://rethink-muenchen.de/quartiere/schluderstrasse/), [Olympiapark Ost](https://rethink-muenchen.de/quatiere/olympiapark-ost/), [Scharfreiterplatz](https://rethink-muenchen.de/quartiere/scharfreiterplatz/), [Martin-Luther-Straße](https://rethink-muenchen.de/quartiere/martin-luther-strasse/)

* Muenche.de Stadtteile
https://www.muenchen.de/stadtteile 
Offizielle Seite der Stadt mit Porträts zu  Bezirksteilen (OSM admin:level 10)
* Alte PDF Karte https://upload.wikimedia.org/wikipedia/commons/8/8f/Karte_der_Ortsbezeichnungen_in_M%C3%BCnchen.png 
Alte PDF Karte mit allen möglichen Ortsbezeichnungen für mögliche Namen der Nachbarschaftsviertel

## Weitere Quellen
* Nachbarschaftstreffs: [Projektseite](https://nachbarschaftstreff-muenchen.de/) des Sozialreferats.
* Stadtgeschichte München: [OSM-basierte Karten - admin_level 10](https://stadtgeschichte-muenchen.de/stadtteil/) mit admin_level 9 und 10.
* CityPopulation: Einwohnerzahlen und Karten (admin_level 9 und 10) ([CityPopulation.de](https://www.citypopulation.de/de/germany/munchen/admin/)).

# Abschluss
Diese Übersicht soll euch dabei helfen, die Strukturen und administrativen Grenzen Münchens besser zu verstehen und effektiv in OSM-Projekten anzuwenden. Bei Fragen oder Ergänzungen wendet euch gerne an das Team!