# Unsere Karten
- Alle uMap Karten: https://umap.openstreetmap.de/de/user/Munichways/
- Radnetzvergleich OSM/REM/MunichWays: https://t1p.de/Radnetzvergleich (Carto immer montags aktualisiert)
- OSM Karte aktueller Abdeckungsgrad zu class:bicycle: https://t1p.de/OSM-class-bicycle (Stand Realtime aus OSM per Overpass Turbo)


# Happy-Bike-Level mit Tag "class:bicycle"
Damit kann der tatsächliche Ist-Stand nach den etablierten [Berwertungsstandards](https://www.munichways.de/berwertungskriterien-radwege/) dokumentiert werden. OSM: "Normalerweise sollte nur -2 to +2 genutzt werden."	

[class:bicycle](https://wiki.openstreetmap.org/wiki/DE:Key:class:bicycle) Werte und Bedeutung:
				
### class:bicycle=-3
  - OSM: Unter allen Umständen vermeiden!
  - MunichWays: sehr schwarz = nach StVo erlaubt aber unbedingt meiden.
<img src="https://www.munichways.de/img/infra/Linie_schwarz.png"> 

  - (MunichWays grau = Plan/Lücke: nicht nutzen in OSM, ggf. mit highway=construction, opening_date=2025-03-15)

<p align="center"><a href="https://www.mapillary.com/app/?pKey=1240400459729319" target="_blank">
<img src="https://www.munichways.de/img/infra/-3_Tegernseer Landstraße-West.png" height="200"></a><br>
Ausnahme Beispiel: Mittlerer Ring auf der Tegernseer Landstaße an der Candidstraße.
</p>

### class:bicycle=-2
  - OSM: Nur für kürzere Strecken nutzen oder um das Ziel zu erreichen.
  - MunichWays: schwarz = sehr stressig, kein Radweg auf vielbefahrenen Straßen
  <img src="https://www.munichways.de/img/infra/Linie_schwarz.png">

<p align="center"><a href="https://www.mapillary.com/app/?pKey=2905483389767544" target="_blank">
<img src="https://www.munichways.de/img/infra/-2_Ismaninger-Strasse.png" height="200"></a><br>
Beispiel viel Kfz und kein separater Radweg: highway=primary/secondary/tertiary and bicycle=yes or cycleway=shared_lane or cycleway=lane:advisory
</p>


### class:bicycle=-1
  - OSM: Wenn möglich, lieber einen anderen Weg nehmen.
  - MunichWays: rot = stressig, Radweg ist sehr schmal, nicht komfortabel
  <img src="https://www.munichways.de/img/infra/Linie_rot.png">

<p align="center"><a href="https://www.mapillary.com/app/?pKey=934571467362747" target="_blank">
<img src="https://www.munichways.de/img/infra/-1_Dachauer-Strasse.png" height="200"></a><br>
Beispiel viel Kfz und schmaler Radweg: highway=primary/secondary/tertiary und bicycle=use_sidepath
</p>

<p align="center"><a href="https://www.mapillary.com/app/?pKey=247151520496724" target="_blank">
<img src="https://www.munichways.de/img/infra/-1_Volkartstrasse.png" height="200"></a><br>
Beispiel wenig Kfz und unebener Belag: highway=unclassified, residential, living_street, service und smoothness=intermediate/bad
</p>

- Vermeide "0" und nutze lieber "-1" oder "1". --> nicht nutzen

### class:bicycle=1
  - OSM: Dies ist ein bevorzugter Weg.
  - MunichWays: gelb = akzeptabel, Radweg ist akzeptabel, verbesserungswürdig
  <img src="https://www.munichways.de/img/infra/Linie_gelb.png">

<p align="center"><a href="https://www.mapillary.com/app/?pKey=294205318933408" target="_blank">
<img src="https://www.munichways.de/img/infra/1_viel-Kfz_Melusinenstraße.png" height="200"></a><br>
Beispiel viel Kfz und ebener Radweg hinter Bäumen: highway=primary/secondary/tertiary und bicycle=use_sidepath
</p>

<p align="center"><a href="https://www.mapillary.com/app/?pKey=948680839199969" target="_blank">
<img src="https://www.munichways.de/img/infra/1_wenig-Kfz_Wilhelm-Wagenfels-Strasse.png" height="200"></a><br>
Beispiel wenig Kfz und ebener Belag: highway=unclassified, residential, living_street, service und smoothness=excellent/good
</p>

### class:bicycle=2
  - OSM: Ziemlich schöner Weg zum Radfahren
  - MunichWays: grün = komfortabel, Radweg ist breit, sicher, eben
  <img src="https://www.munichways.de/img/infra/Linie_grün.png">

<p align="center"><a href="https://www.mapillary.com/app/?pKey=839598194021669" target="_blank">
<img src="https://www.munichways.de/img/infra/2_viel-Kfz_Altstadt-Radlring_Lenbachplatz.png" height="200"></a><br>
Beispiel viel Kfz und Radweg ist geschützt, breit und eben: highway=primary/secondary/tertiary und bicycle=use_sidepath und width>2,20 m
</p>

<p align="center"><a href="https://www.mapillary.com/app/?pKey=2832299410418368" target="_blank">
<img src="https://www.munichways.de/img/infra/2_kein-Kfz_Willi-Gebhardt-Ufer.png" height="200"></a><br>
Beispiel kein Kfz und Radweg ist breit und eben: highway=path/track/cycleway und smoothness=excellent/good
</p>

### class:bicycle=3
  - OSM: Hervorragender Weg, für den es sich lohnt, Umwege zu nehmen!
  - MunichWays: „Dunkel“grün, sehr selten nutzen, Ausnahme Beispiel: ggf. fertiger Altstadt-Radlring, Theresienwiese

<p align="center"><a href="https://www.mapillary.com/app/?pKey=1084418568633307" target="_blank">
<img src="https://www.munichways.de/img/infra/3_kein-Kfz_Theresienwiese.png" height="200"></a><br>
Beispiel kein Kfz und Radweg ist sehr breit und eben, schöne Aussicht: highway=path/track/cycleway und smoothness=excellent, width=30 m
</p>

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
Es ist sinnvoll und wichtig den Tag [class:bicycle](https://wiki.openstreetmap.org/wiki/DE:Key:class:bicycle) durch andere Tags zu unterstützen. Neben der grundsätzlichen Kriterien für bisclye:yes ist das Attribut [smoothness](https://wiki.openstreetmap.org/wiki/Key:smoothness) sehr gut geeignet unsere Bewertungen nach Farben / Happy Bike Level / Stresslevel mit [class:bicycle](https://wiki.openstreetmap.org/wiki/DE:Key:class:bicycle) durch die Angabe der Oberflächen (bei uns "Ebene Radwege") zu ergänzen.

> [Bewertungkriterien und Radnetz Definitionen](https://www.munichways.de/berwertungskriterien-radwege/)

