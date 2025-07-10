# Struktur und Einstellungen QGIS-Projekt

## Fachliche Grundsätze

- Der Route-Editor (.sqlite) bildet den internen «Master» der aktuellen
  Routengeometrien.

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

![Digitalisierungseinstellungen](./media/image1.png)

## Layer-Struktur

Editiert werden die Layer Segments, Sections, Routes. Tabellen (Gruppe
Tables) können eingeklappt werden, da diese beim Editieren nicht
relevant sind (Änderungen erfolgen automatisch im Hintergrund).

![Layer-Struktur](./media/image2.png)

## Mehrere Darstellungen pro Layer definieren

Wenn unterschiedliche Darstellungen für dieselben Layer erwünscht sind
für unterschiedliche Arbeitsschritte können unterschiedliche Stile
definiert werden. Bei Bedarf kann einfach zwischen diesen gewechselt
werden. Wichtig: Das kopieren der Layer kann die Funktionalität
beeinträchtigen.

![Layer-Styles](./media/image3.png)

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
![Beispiel doppeltes Segment-Matching](./media/image4.png)

Das führt jedoch dazu, dass Kleinstsegmente nicht zugewiesen werden,
welche nur aus Start- und End-Stützpunkt bestehen

![Config Tabelle mit snap_vertices und Auswirkung in Section Formular](./media/image5.png)

## Datenbank sporadisch “entschlacken”

1.  In DB-Verwaltung .sqlite verknüpfen

2.  Datenbank-Reiter → VACUUM ausführen

![Datenbankmanager](./media/image6.png)