# Nachbarschaftsviertel und OSM
**Verwaltungsgrenzen in München für OpenStreetMap (OSM)**
* Karte Carto: https://www.munichways.de/karte-nachbarschaftsviertel/ 
## Begriffe und Definitionen
### OpenStreetMap (OSM): 
* Grenze: [DE:Key:boundary](https://wiki.openstreetmap.org/wiki/DE:Key:boundary), [Tag:boundary=administrative](https://wiki.openstreetmap.org/wiki/Tag:boundary%3Dadministrative) 
* Verwaltungsgrenze: [admin_level](https://wiki.openstreetmap.org/wiki/Key:admin_level) 9-11, deutschland: [DE:Grenze#Innerkommunal_admin_level=9-11](https://wiki.openstreetmap.org/wiki/DE:Grenze#Innerkommunal_%E2%80%93_admin_level=9%E2%80%9311) ‘
* Funktion:	9: polit. Selbstverwaltung / 10: ohne Selbstverwaltung / 11: statistische Unterteilung
* In Stadt meist:	9: Stadtbezirk / 10: Stadtteil / 11: Stadtviertel
* München:	9: Stadtbezirk / 10: Bezirksteil / 11: Stadtviertel

### Ebenen der Verwaltungsgrenzen in München:
* [Stadtbezirke ](https://de.wikipedia.org/wiki/Stadtbezirke_M%C3%BCnchens)= OSM admin_Level 9
25 Bezirke
* [Bezirksteile ](https://de.wikipedia.org/wiki/Liste_der_Stadtteile_M%C3%BCnchens)= OSM admin_Level 10
Stadtteile
* [Nachbarschaftsviertel ](https://risi.muenchen.de/risi/dokument/v/8531796)= OSM admin_Level 11
auch “Quartiere”
  * im offiziellen Geoportal  der Stadt München “Stadtviertel München” genannt. Ohne Namen, nur mit Nummerierung. Teilweise veraltet.
  * Namen ohne Grenzen bei Wikimedia: [wikimedia.org Karte_der_Ortsbezeichnungen_in_München.png](https://upload.wikimedia.org/wikipedia/commons/8/8f/Karte_der_Ortsbezeichnungen_in_M%C3%BCnchen.png) 

Der Begriff “Viertel” wird uneinheitlich auf allen drei Ebenen verwendet.

## Kriterien für die Einteilung in Nachbarschaftsviertel
* Überschaubare Größe, Orientierung an Bewohnerzahl von ​**ca. 5.000 bis 10.000 Einwohner**n. Begründete Ausnahmen sind möglich
* hohe **Identifikation** der Menschen mit „ihrem“ Viertel
* Welche **Barrieren** gibt es, wie vielbefahrene Autostraßen, unbewohnte Flächen, Bahnlinien, etc.?
* Welche **Plätze** prägen das Nachbarschaftsviertel/Quartier?
* Bisherige Identifikation wird genutzt. Welche **Viertelnamen** gibt es bereits: [Liste der Stadtteile Münchens – Wikipedia](https://de.wikipedia.org/wiki/Liste_der_Stadtteile_M%C3%BCnchens#Liste_der_Stadtteile)

## Quellen
### Wikipedia
* [wikipedia.org Liste_der_Stadtteile_Münchens](https://de.wikipedia.org/wiki/Liste_der_Stadtteile_M%C3%BCnchens) 
  * Maßgebliche Liste mit Links zu vielen Nachbarschaftsviertel/Quartieren
  * zusätzlich gibt es auch noch das München Wiki https://www.muenchenwiki.de/wiki/Stadtteil

### Landeshauptstadt München
* **Mobilitätsstrategie 2035** - Nachbarschaftsviertel in München: https://risi.muenchen.de/risi/dokument/v/8531796 
* **Geoportal München**: [Link zur Karte](https://geoportal.muenchen.de/portal/master/?Map/layerIds=851e75b3-b26e-4e19-b3fe-682abb034756,gsm:stadtbezirk,gsm:vablock_bezirksteil,gsm:vablock_viertel_muc&visibility=true,true,true,true&transparency=0,0,0,0&Map/center=[691603,5334760]&Map/zoomLevel=5)
  * Themen > Fachdaten > Planen… > Stadtbezirke/Stadtviertel/Bezirksteile
  * Erstellung: 02.05.2018, 05.2024: Bezirksteile und Nachbarschaftsviertel nur mit Nummern ohne Namen.
  * “Stadtbezirke München” = 25 Bezirke, entspricht OSM admin_Level 9
  * “Bezirksteile” entspricht OSM admin_Level 10
  * “Stadtviertel München” = Nachbarschaftsviertel, admin_Level 11

_07.07.2024: Anfrage nach den Namen der Stadtviertel “Ihre Anfrage wurde erfolgreich versendet. Ihre Ticketnummer lautet: 0707-2582-9457” (keine Antwort)_

#### Andere Seiten der Stadt
* Muenche.de Stadtteile
https://www.muenchen.de/stadtteile 
Offizielle Seite der Stadt mit Porträts zu  Bezirksteilen (OSM admin:level 10)
* Alte PDF Karte https://upload.wikimedia.org/wikipedia/commons/8/8f/Karte_der_Ortsbezeichnungen_in_M%C3%BCnchen.png 
Alte PDF Karte mit allen möglichen Ortsbezeichnungen für mögliche Namen der Nachbarschaftsviertel
* Rethink München
 https://rethink-muenchen.de/quartiere-muenchen/ 
7 Quartiere: Österreicherviertel, St.-Michael-Straße, Krüner Platz, Harthof, Zirler Platz, Parkstrasse, Feldberg-Park
Referat für Klima- und Umweltschutz, Christine Kugler: https://rethink-muenchen.de/impressum/ 
### Andere Quellen
* Nachbarschaftstreffs: https://nachbarschaftstreff-muenchen.de/ 
Projekt F Ö V (Fortbildungen – Öffentlichkeitsarbeit – Veranstaltungen) gefördert vom Sozialreferat 
* Münchener Statbezieksteile
https://stadtgeschichte-muenchen.de/stadtteil/ 
OSM basiert admin_level 10 
* Stadtbezirke und Stadtbezirksteile
 https://www.citypopulation.de/de/germany/munchen/admin/ 
Einwohnerzahlen  plus Karte mit den genauen Grenzen aus OSM, Bezirke und Bezirksteile admin_level 9 und 10