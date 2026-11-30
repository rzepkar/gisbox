# Stadtgewebe-Labor

Stadtstrukturen aus OpenStreetMap ausschneiden und maßstabsgetreu an einem anderen Ort einsetzen, als 3D-Architekturmodell im Browser.

## Ablauf

1. **Modell laden**: Es wird eine Platte von 600 × 600 m geladen, mit allen OSM-Gebäuden über Overpass.
2. **Ausschneiden**: Mit dem Lasso einen Teil des Gewebes umranden.
3. **Einsetzen**: Zum Zielort fliegen und klicken. Gebäude, die im Weg stehen, werden entfernt. Die Kennzahlen zeigen Bestand und Implantat im Vergleich.

Den Sonnenstand stellst du über Datum und wahre Ortszeit ein. Daraus ergeben sich die Licht- und Schattenwürfe auf der Platte.

## Technik

- MapLibre GL JS 5.6 mit Globus-Projektion und fill-extrusion
- Grundkarte: OpenFreeMap-Vektorkacheln (OpenMapTiles-Schema), eigener Stil
- Gebäude der Modellplatte: Overpass API (`out geom`)
- Ortssuche: Nominatim
- Übertragung über ein lokales metrisches System (Tangentialebene am Ausschnitt bzw. Zielort). Dadurch bleibt der Maßstab unabhängig von der Breitenlage erhalten, ohne Mercator-Verzerrung.
- Höhen kommen aus `height` oder `building:levels` (3,2 m pro Geschoss). Fehlen beide, wird nach Gebäudetyp geschätzt.
- Schatten: konvexe Hülle aus Grundriss und versetztem Grundriss, auf die Platte zugeschnitten. Das ist eine Näherung für konkave Grundrisse.

Kein Build-Schritt, keine Abhängigkeiten. Alles steckt in einer einzigen `index.html`.

## Auf GitHub Pages veröffentlichen

1. Neues Repository anlegen, `index.html` und `README.md` hochladen.
2. Unter *Settings → Pages → Source* den Branch `main` und den Ordner `/ (root)` wählen.
3. Nach etwa einer Minute ist die Seite unter `https://<nutzer>.github.io/<repo>/` erreichbar.

Lokal testen: `python3 -m http.server` im Ordner starten und `http://localhost:8000` öffnen.

## Daten und Lizenzen

© OpenStreetMap-Mitwirkende (ODbL) · Kacheln: OpenFreeMap · Suche: Nominatim (Nutzungsrichtlinie beachten, nur geringe Abfragemengen)
