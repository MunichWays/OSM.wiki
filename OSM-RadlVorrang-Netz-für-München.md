# Unsere Karte
- Radnetzvergleich OSM/REM/MunichWays: https://t1p.de/Radnetzvergleich (Carto immer montags aktualisiert)
- OSM Karte aktueller Abdeckungsgrad zu class:bicycle: https://t1p.de/OSM-class-bicycle (Stand Realtime aus OSM per Overpass Turbo)


# Happy-Bike-Level mit Tag "class:bicycle"
Damit kann der tatsächliche Ist-Stand nach den etablierten [Berwertungsstandards](https://www.munichways.de/berwertungskriterien-radwege/) dokumentiert werden. OSM: "Normalerweise sollte nur -2 to +2 genutzt werden."	

[class:bicycle](https://wiki.openstreetmap.org/wiki/DE:Key:class:bicycle) Werte und Bedeutung:
				
- **class:bicycle=-3**
  - OSM: Unter allen Umständen vermeiden!
  - MunichWays: sehr schwarz = nach StVo erlaubt aber unbedingt meiden. Ausnahme Beispiel: Mittlerer Ring auf der Tegernseer Landstaße an der Candidstraße. grau = Plan/Lücke: nicht nutzen in OSM, ggf. mit highway=construction, opening_date=2025-03-15

<a href="https://www.mapillary.com/app/?pKey=1240400459729319" target="_blank">
<img src="https://www.munichways.de/img/infra/-3_Tegernseer Landstraße-West.png" height="200"></a>

- **class:bicycle=-2**
  - OSM: Nur für kürzere Strecken nutzen oder um das Ziel zu erreichen.
  - MunichWays: schwarz = sehr stressig
  - Beispiel viel Kfz und kein separater Radweg: highway=primary/secondary/tertiary and bicycle=yes or cycleway=shared_lane or cycleway=lane:advisory

<a href="https://www.mapillary.com/app/?pKey=2905483389767544" target="_blank">
<img src="https://www.munichways.de/img/infra/-2_Ismaninger-Strasse.png" height="200"></a>

- **class:bicycle=-1**
  - OSM: Wenn möglich, lieber einen anderen Weg nehmen.
  - MunichWays: rot = stressig
- Vermeide "0" und nutze lieber "-1" oder "1". --> nicht nutzen
- **class:bicycle=1**
  - OSM: Dies ist ein bevorzugter Weg.
  - MunichWays: gelb = akzeptabel
- **class:bicycle=2**
  - OSM: Ziemlich schöner Weg zum Radfahren
  - MunichWays: grün = komfortabel
- **class:bicycle=3**
  - OSM: Hervorragender Weg, für den es sich lohnt, Umwege zu nehmen!
  - MunichWays: „Dunkel“grün, sehr selten nutzen, Ausnahme Beispiel: ggf. fertiger Altstadt-Radlring, Theresienwiese

> [Bewertungkriterien und Radnetz Definitionen](https://www.munichways.de/berwertungskriterien-radwege/)

- class:bicycle: **non_experienced** (nicht unterstützt)
Der Subtyp non_experienced würde in OSM unsere Zielgruppe der Alltagsradler*innen gut repräsentieren, es wird jedoch noch nicht verwendet.
In Komoot ist der Subtyp :non_experienced nicht im Suchkriterium enthalten. Somit wird es überlesen. Deshalb dürfen wir nur class:bicycle verwenden.
Ggf. können wir class:bicycle:non_experienced dennoch zusätzlich angeben, um die Hauptzielgruppe kenntlich zu machen.  [class:bicycle:non_experienced](https://wiki.openstreetmap.org/wiki/DE:Key:class:bicycle), siehe Abschnitt "Liste der Nutzungsklassen" 
  - OSM: Bewertung von Wegen/Straßen für "unerfahrene" Radfahrende (z. B. Kinder oder Senioren).
  - MunichWays: Die Zielgruppe der "Interessierten"
> Die Mehrheit der Münchner fährt gerne Rad, quer durch alle Bevölkerungsgruppen.
> In Zukunft wollen 51 Prozent der Münchner*innen zwischen 14 und 69 Jahren das Fahrrad häufiger nutzen.
> Für die Zielgruppe der “Interessierten”  muss eine  komfortable Radinfrastruktur bereitgestellt werden, auf der sich auch ungeübte Radfahrende und Kinder jederzeit sicher fühlen. 
MunichWays Leitlinien [MunichWays Leitlinien: Ziele](https://docs.google.com/presentation/d/1O7NS9KpJ6s8IkpbrWmWL1Y6VK_P0tEBkHH9P5ZPOqyE/edit?usp=sharing)

# Hauptrouten mit Tag "Relations"
Das wurde bisher in München vom Baureferat verwendet. Dabei wird nicht der tatsächliche Ist-Stand der Streckenabschnitte dokumentiert, sondern beschilderte Planrouten.
- Tag "Relations" > "Bicycle Route"
- Carto map [https://t1p.de/Radnetzvergleich](https://t1p.de/Radnetzvergleich) 
- damit können missmatches identifiziert werden zwischen OSM Routen und dem RadlVorrang-Netz PLAN oder MunichWays IST.


# Ebene Radwege mit Key [smoothness](https://wiki.openstreetmap.org/wiki/Key:smoothness)
Es ist sinnvoll und wichtig den Tag [class:bicycle](https://wiki.openstreetmap.org/wiki/DE:Key:class:bicycle) durch andere Tags zu unterstützen. Neben der grundsätzlichen Kriterien für bisclye:yes ist der Attribut [smoothness](https://wiki.openstreetmap.org/wiki/Key:smoothness) sehr gut geeignet unsere Bewertungen nach Farben / Happy Bike Level / Stresslevel mit [class:bicycle](https://wiki.openstreetmap.org/wiki/DE:Key:class:bicycle) durch die Angabe der Oberflächen (bei uns "Ebene Radwege") zu ergänzen.

> [Bewertungkriterien und Radnetz Definitionen](https://www.munichways.de/berwertungskriterien-radwege/)

