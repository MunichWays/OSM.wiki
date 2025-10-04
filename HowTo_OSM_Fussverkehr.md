# HowTo_OSM_Fussverkehr
## Bänke / Sitzmöglichkeiten

Diese Initiative wurde von der **Radlobby Wien** gestartet – vielen Dank für die tolle Vorarbeit!  
👉 [Alle Infos zum Hintergrund aus Wien](https://www.radlobby.at/wien/potenzialkarte-sitzmoeglichkeiten)

Alle Menschen, die zu Fuß unterwegs sind, brauchen Sitzmöglichkeiten – zum Ausruhen, Warten, als Treffpunkt oder um die Umgebung zu beobachten.  
Viele Ältere und Personen mit Mobilitätseinschränkungen sind sogar auf Sitzmöglichkeiten alle 100 m angewiesen, um selbstbestimmt mobil sein zu können.

👉 [Karte mit Sitzmöglichkeiten in München](https://fahrrad.lima-city.de/Karten/#12.72/11.585420/48.139663/0/sitzmoeglichkeit.2-basemapgrauhgg.1)  

---

## Mitmachen ist einfach!

### Was kannst du tun?
- Bestehende Einträge korrigieren (verschieben, Details ergänzen, ggf. löschen)
- Fehlende Sitzmöglichkeiten erfassen (neu eintragen)
- Orte sammeln, an denen Sitzgelegenheiten fehlen

### Wie geht das?
1. **[App Every Door](https://every-door.app/)** installieren  
2. Unterwegs fehlende Bänke oder Sitzgelegenheiten hinzufügen oder vorhandene ergänzen  
3. Hochladen – beim ersten Mal einfach bei OSM anmelden oder einen Account registrieren  

👉 Bitte nehmt euch kurz die Zeit und legt einen **kostenlosen OSM-Account** an. Danach ist das Eintragen mit der App Every Door ganz einfach!

- [Schritt-für-Schritt-Anleitung mit Bildern](https://boeschcloud.plepe.at/index.php/s/zJGBzpQ3e8BkBw5)

---

## Ausführlichere Anleitungen & weitere Tools
- [PDF: Sitzmöglichkeiten korrigieren, erfassen, wünschen](https://www.radlobby.at/sites/default/files/documents/2025-08/anleitung-sitzmoeglichkeiten-korrigieren-erfassen-wuenschen.pdf)  
- [Web-Anleitung Radlobby Wien](https://geht-doch.wien/konsumfreie-sitzmoeglichkeiten/anleitung-sitzmoglichkeiten-korrigieren-erfassen-wunschen/)

Dazu brauchst du **kein Vorwissen** – nur Spaß am Mitmachen im „digitalen Spielplatz“ OpenStreetMap.

Einfache Heatmap zum Lücken erkennen: [Sitzbänke Heatmap](https://umap.openstreetmap.de/de/map/sitzbanke-heatmap_109661)

![Sitzbaenke-Schlachhofviertel-vorher-nachher](https://www.munichways.de/wp-content/uploads/2025/08/Sitzbaenke-Schlachhofviertel-vorher-nachher.png)

Tipp: auch an Bushaltestellen die Bänke separat eintragen.

---

## Für OSM-Expert:innen und Interessierte – verwendete Keys
Zu den erfassten Sitzmöglichkeiten zählen:
- `bench` – Sitzbank  
- `chair` – Stuhl / Sessel  
- `lounger` – Liege  
- `seat` – Sitzplatz allgemein  
- `picnic_table` – Tisch mit Bänken  
- `picnic_site` – Rastplatz  
- `parklet` – kleine Aufenthaltsfläche im Straßenraum  
- konsumfreie **Schanigärten / Grätzloasen**

## uMap Karte
### Dynamisch ladende OSM Daten
funktionierende Abfrage Sitzbänke:
OSM-XML (empfohlen für uMap „Format: OSM“)
- uMap → Layer → Remote data
- Format: OSM
- URL:
`https://overpass-api.de/api/interpreter?data=[out:xml][timeout:60];(node["amenity"="bench"]({south},{west},{north},{east});way["amenity"="bench"]({south},{west},{north},{east});relation["amenity"="bench"]({south},{west},{north},{east});node["highway"="bus_stop"]["bench"!="no"]({south},{west},{north},{east});way["highway"="bus_stop"]["bench"!="no"]({south},{west},{north},{east});relation["highway"="bus_stop"]["bench"!="no"]({south},{west},{north},{east}););out tags center qt;`
- Ausgelagerte Daten: Dynamisch > ON
-Ebenentyp → Heatmap aktivieren
- Radius der Heatmap: 65 - optisch ungefähr. Das geht nicht genau auf 80 oder 100 Meter, weil unterschiedlich je Zoomstufe.
- Erweiterte Optionen: Zoomstufe von 14 bis maximal (25?) - wichtig für die ohnehin schon schwache Ladegeschwindigkeit.

---

✨ **Jede eingetragene Bank hilft Menschen, die zu Fuß unterwegs sind, und macht unsere Städte lebenswerter.**

