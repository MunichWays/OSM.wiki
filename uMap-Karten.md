
Alle uMap Karten von MunichWays: https://umap.openstreetmap.de/de/user/Munichways/

# Allgemeine Standards unserer Karten
- Einstellungen Benutzeroberfläche > Möchtest du beim Seitenaufruf eine Seitenleiste anzeigen? =Überschrift, so wird der Infotext beim Start angezeigt 
- Standard-Interaktionsoptionen: Popupform=Seitenleiste

## Karte gleichberechtigte Ampelschaltung
Link: https://www.munichways.de/karte-gleichberechtigte-ampelschaltung

### Infotext
Stand 22.01.2026
```
**Ampelschaltungen für Fuß- und Radverkehr**
{{https://user-images.githubusercontent.com/50057640/75051584-71f37c00-54ce-11ea-92d0-43b517e8d94f.jpeg|200}}

Ampeln müssen sich am **Fuß- und Radverkehr** orientieren.  
Unnötige Stopps sind hier besonders belastend, da Anfahren Muskelkraft erfordert und lange Wartezeiten zu Unsicherheit und Regelverstößen führen.

**Grundforderung**
- **50 / 50** gleichberechtigte Schaltung für Fuß-, Rad- und Kfz-Verkehr
- Abweichungen nur in **begründeten Ausnahmefällen**
- maximal **30 / 70**, zeitlich begrenzt (z. B. Kfz-Hauptverkehrszeiten)
- **transparent begründet und überprüfbar**

**Problematisch**
- sogenannte **Bettelampeln**
- lange Wartezeiten
- Grün nur auf Anforderung
→ faktische Benachteiligung von Fuß- und Radverkehr

**Ziel**
Sichere, faire und verständliche Ampelschaltungen.  
Nicht der Kfz-Verkehrsfluss, sondern **Sicherheit, Komfort und Zugänglichkeit** sind der Maßstab.

**Links**:
- [[https://github.com/MunichWays/bike-infrastructure/wiki/Ampeln-Fuss%E2%80%90-Radverkehr|Infrastruktur Wiki: Ampeln für Fuß- und Radverkehr]]
- [[https://github.com/MunichWays/OSM/wiki/uMap-Karten#gleichberechtigte-ampelschaltung|uMap Wiki gleichberechtigte Ampelschaltung]]
- diese Karte: https://www.munichways.de/karte-gleichberechtigte-ampelschaltung
```

### Layer benachteiligende Ampelschaltung
interaktive Ebene für verbesserungswürdige Ampeln.
 
Interaktionsoptionen > Popupform=
```
# {name}
{description}
{mapillary_vorschau}
```
### Layer Ampeln aktueller Kartenausschnitt: 
Realtime Ebene alle Ampeln aus OSM. 
Ausgelagerte Daten: `https://overpass-api.de/api/interpreter?data=[out:json];(nwr[crossing=traffic_signals]({south},{west},{north},{east}););out center;`

Formeigenschaften: Farbe: DeepSkyBlue, Bildzeichenform: Kreis
Erweiterte Eigenschaften: Zoomstufe 13 bis 99 - wegen Performance und Optik, ausblenden bei niedriger Zoomstufe (großer Kartenausschnitt

### Layer Ampeln München
Exportiert aus OpenStreetMap. Zeigt zu viele einzelne Ampeln
- Ebenentyp=Gruppiert, verbessert die Ansicht ein wenig
- Formeigenschaften > Farbe=Orange, Bildzeichenform=Kreis

Overpassturbo Abfrage siehe: https://github.com/MunichWays/OSM/wiki/Overpass-turbo#gleichberechtigte-ampelschaltung
