# Struktur und Einstellungen QGIS-Projekt

## Fachliche Grundsätze

- Der Route-Editor (.sqlite) bildet den internen «Master» der aktuellen
  Routengeometrien.

<!-- -->

- Im Route-Editor werden nur die notwendigen minimalen Informationen
  erfasst (Geometrie, minimale Attribute).

- Im Route-Editor erfolgt die Geometrieerfassung inkl. Routen- und
  Section-Zuweisung.

- Die Masterdaten sind nur in QGIS-Projekt des Prod-Bearbeiters
  eingebunden, und werden nicht von anderen MA für weitere Bearbeitungen
  geöffnet.

- Gleichzeitige Bearbeitung durch mehrere Nutzer ist mit dieser Lösung
  (sqlite lokal) nicht möglich. Um dies zu ermöglichen, müsste die
  vorliegende Lösung zu einer PostGIS-Lösung migriert werden.

## Technische Grundsätze

- QGIS-Projekt (**.qgz** oder **.qgs**) und Datenbank (**.sqlite**)

- "Kopie des gesamten Ordners" mit QGIS-Projekt und Datenbank.

- Relative Pfade (Default) im QGIS-Projekt

- Archivierung Zeitstände mittels ZIP des gesamten Ordners. Vorteile
  ZIP: Archivstand kaum mehr veränderbar, Optimierung Filegrösse.

## Empfohlene Einstellungen für Darstellung der digitalisier-Vorschau (Gummiband)

1.  Einstellungen → Optionen → Digitalisierung

2.  Gummiband: Linienstärke 3 und Farbe violett. So ist es einfacher zu
    sehen, wie die Spurverfolgung den Segmenten folgt.

3.  Suchradius für Stützpunktbearbeitung: 20 Pixel

<img src="./media/image1.png" style="width:7.5123in;height:4.43114in"
alt="Ein Bild, das Text, Screenshot, Software, Computersymbol enthält. KI-generierte Inhalte können fehlerhaft sein." />

## Layer-Struktur

Editiert werden die Layer Segments, Sections, Routes. Tabellen (Gruppe
Tables) können eingeklappt werden, da diese beim Editieren nicht
relevant sind (Änderungen erfolgen automatisch im Hintergrund).

<img src="./media/image2.png" style="width:2.5in;height:2.19792in"
alt="Ein Bild, das Text, Screenshot, Schrift enthält. KI-generierte Inhalte können fehlerhaft sein." />

## Mehrere Darstellungen pro Layer definieren

Wenn unterschiedliche Darstellungen für dieselben Layer erwünscht sind
für unterschiedliche Arbeitsschritte können unterschiedliche Stile
definiert werden. Bei Bedarf kann einfach zwischen diesen gewechselt
werden. Wichtig: Das kopieren der Layer kann die Funktionalität
beeinträchtigen.

<img src="./media/image3.png" style="width:6.5in;height:4.8125in"
alt="Ein Bild, das Text, Screenshot, Karte enthält. KI-generierte Inhalte können fehlerhaft sein." />

## Formularansicht auf eigene Bedürfnisse anpassen

Falls nicht alle Informationen / Attribute für einen Layer benötigt
werden, kann das Formular angepasst und reduziert werden. →
<https://docs.qgis.org/3.40/en/docs/training_manual/create_vector_data/forms.html>.
Auch in der Attributtabelle können bei Bedarf Spalten ausgeblendet
werden.

## Identifizieren versus Selektieren verstehen

- Segmente, Sections und Routes identifizieren (abfragen) und/oder
  selektieren (auswählen)

- Bei Section-Identifikation wird zu Beginn immer kurz die gesamte Route
  gezeigt, erst danach die Section

## Einstellungen (Tables → Config)

Einstellungen, welche die Datenbank betreffen können bei Bedarf in
Tabelle **Config** verändert werden.

«**execute_triggers**» \[true/false\] erlaubt die Trigger in der
Datenbank zu deaktivieren. Dies kann im Rahmen von Datenmigrationen
nützlich sein.

«**snap_vertices_count**» \[Ganzzahl\] steuert wie viele gemeinsame
Stützpunkte bei der automatischen Zuweisung von Segments zu Sections
notwendig sind

Per Default auf **3** gesetzt. Das heisst: Die automatische Zuweisung
von Segments zu Sections erfolgt erst dann, wenn 3 oder mehr Stützpunkte
von Section und Segment identisch sind. Dadurch wird vermieden, dass
Abzweigungen / alternative Routen zugeordnet werden.  
<img src="./media/image4.png" style="width:2.59375in;height:1.39583in"
alt="Ein Bild, das Text, Karte, Atlas enthält. KI-generierte Inhalte können fehlerhaft sein." />

Das führt jedoch dazu, dass Kleinstsegmente nicht zugewiesen werden,
welche nur aus Start- und End-Stützpunkt bestehen

<img src="./media/image5.png" style="width:7.5in;height:3.96645in"
alt="Ein Bild, das Text, Screenshot, Software, Computersymbol enthält. KI-generierte Inhalte können fehlerhaft sein." />

## Datenbank sporadisch “entschlacken”

1.  In DB-Verwaltung .sqlite verknüpfen

2.  Datenbank-Reiter → VACUUM ausführen

<img src="./media/image6.png" style="width:4.89583in;height:3.10417in"
alt="Ein Bild, das Text, Screenshot, Software, Webseite enthält. KI-generierte Inhalte können fehlerhaft sein." />