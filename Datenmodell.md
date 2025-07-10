# Datenmodell (in GitHub übernehmen)

## Einzelkompnentent

<img src="./media/image10.png" style="width:3in;height:3.375in"
alt="Ein Bild, das Text, Screenshot, Schrift, Reihe enthält. KI-generierte Inhalte können fehlerhaft sein." />

<img src="./media/image11.jpg" style="width:7.5in;height:3.49138in"
alt="Ein Bild, das Text, Karte, Diagramm, Atlas enthält. KI-generierte Inhalte können fehlerhaft sein." />

### POI (nicht Bestandteil des publizierten Route-Editor)

- Repräsentiert ein Tourenziel

- Ein Tourenziel ist mit einer oder mehrerer Routen verknüpft.

### Route

- Repräsentiert eine komplette Route, welche aus einem oder mehreren
  Routenabschnitten besteht und zusätzliche Informationen wie Name, etc.
  enthält.

- Eine Ringroute (Ausgangspunkt = Zielpunkt) lässt sich mit mindestens
  zwei Sections umsetzen.

### Abschnitt/Section

- Ein Abschnitt ist eine Routen-Etappe mit eigenem Bergsportcharakter,
  welcher ein eigener Beschrieb aus dem Autorentool zugewiesen ist.

- Besteht aus einer Abfolge von miteinander verbundenen Segmenten und
  enthält zusätzliche Informationen wie Position innerhalb Route oder
  fakultative Beschreibung

- Ein Abschnitt verläuft eindeutig von A nach B, ohne doppelt begangene
  Passagen und ohne Lücken. A ist nicht gleich B.

- Es gibt Hauptrouten-Abschnitte und fakultativ auch Varianten.

- Ein Abschnitt kann nur genau einer Route zugewiesen sein. Könnte je
  nach Bedürfnis auch anders definiert werden.

### segment_section (Segment von Abschnitten)

- Beschreibt die Zuordnung von Segmenten zu Routenabschnitten (Sections)
  und umgekehrt.

- Die Integrität der Daten wird über Foreign-Key Constraints
  sichergestellt.

### Segment

- Beschreibt einen Teilabschnitt des Routennetzwerks, der von mehreren
  Routen gemeinsam genutzt werden kann.

- Geometrien bilden Netzwerk.

- Start und Ende auf Start oder Ende von anderem Feature.

## Schema

<img src="./media/image12.png" style="width:5.32292in;height:7.03808in"
alt="Ein Bild, das Text, Screenshot, Diagramm, Schrift enthält. KI-generierte Inhalte können fehlerhaft sein." />

### Segment

<table>
<colgroup>
<col style="width: 27%" />
<col style="width: 13%" />
<col style="width: 41%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr>
<th><strong>Name </strong></th>
<th><strong>Typ </strong></th>
<th><strong>Beschrieb</strong></th>
<th><strong>Nachführung</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>fid </td>
<td>INTEGER </td>
<td>Eindeutiger Identifikator, nicht beständig</td>
<td>automatisch</td>
</tr>
<tr>
<td>id </td>
<td>TEXT </td>
<td>Beständiger eindeutiger Identifikator, konzipiert als UUID</td>
<td>automatisch</td>
</tr>
<tr>
<td><strong>name </strong></td>
<td>TEXT </td>
<td>Name intern, individuell</td>
<td>fakultativ</td>
</tr>
<tr>
<td><strong>description </strong></td>
<td>TEXT </td>
<td>Beschreibung intern, individuell</td>
<td>fakultativ</td>
</tr>
<tr>
<td>data_source </td>
<td>TEXT </td>
<td><p>Datenquelle, vorgegebene Werte</p>
<ul>
<li><p>siehe Tabelle <strong>data_source</strong></p></li>
</ul></td>
<td>zwingend</td>
</tr>
<tr>
<td>direction </td>
<td>TEXT </td>
<td>Empfohlene Richtung (Pfeil)</td>
<td>zwingend</td>
</tr>
<tr>
<td>symbol_placement </td>
<td>TEXT </td>
<td>Platzierung empfohlene Richtung (Pfeil)</td>
<td>zwingend</td>
</tr>
<tr>
<td>snowshoe </td>
<td>BOOLEAN </td>
<td>Disziplin Schneeschuh swisstopo-Netz</td>
<td>zwingend</td>
</tr>
<tr>
<td>skitour </td>
<td>BOOLEAN </td>
<td>Disziplin Skitour swisstopo-Netz</td>
<td>zwingend</td>
</tr>
<tr>
<td>increased_caution </td>
<td>BOOLEAN </td>
<td>Erhöhte Vorsicht, alte Zuteilung</td>
<td>tbd</td>
</tr>
<tr>
<td>increased_caution_reason </td>
<td>TEXT </td>
<td>Erhöhte Vorsicht, Grund. Bisher nicht befüllt.</td>
<td>tbd</td>
</tr>
<tr>
<td>climbed_on_foot </td>
<td>BOOLEAN </td>
<td>Nur zu Fuss</td>
<td>zwingend</td>
</tr>
<tr>
<td>publish_sac </td>
<td>BOOLEAN </td>
<td>Segmente, welche Bestandteil einer SAC-Publikation sind</td>
<td>tbd, automatisch mittels Trigger</td>
</tr>
<tr>
<td>publish_swisstopo </td>
<td>BOOLEAN </td>
<td>Publikation bei swisstopo</td>
<td>zwingend</td>
</tr>
<tr>
<td>publish_bafu </td>
<td>BOOLEAN </td>
<td>Publikation BAFU Schutzgebiet</td>
<td>zwingend</td>
</tr>
<tr>
<td><strong>publish_not_allowed </strong></td>
<td>BOOLEAN </td>
<td>Publikation nicht mehr erlaubt. Grund in description angeben.</td>
<td>zwingend</td>
</tr>
<tr>
<td><strong>publish_draft </strong></td>
<td>BOOLEAN </td>
<td>Möglichkeit, ein Segment im Entwurf zu kennzeichnen</td>
<td>fakultativ</td>
</tr>
<tr>
<td>update_status </td>
<td>INTEGER </td>
<td>Möglichkeit für pragmatisches Editor-Tracking. Wertebereiche im
Formular selbst definieren</td>
<td>faktulativ</td>
</tr>
<tr>
<td>old_id </td>
<td>TEXT </td>
<td>Attrribut, welches nur im Hintergrund benötigt wird, im Zuge
Auftrennung Segmente. Nie manuell bearbeiten, nicht in Formular
eingebunden.</td>
<td>automatisch</td>
</tr>
<tr>
<td>created_at<br />
created_by<br />
updated_at<br />
updated_by</td>
<td>TEXT </td>
<td><p>Automatisches Editor-Tracking im Hintergrund.</p>
<p>In Formular einsehbar. Filter der zuletzt bearbeiteten Objekte,
etc.</p></td>
<td>automatisch</td>
</tr>
<tr>
<td>geom </td>
<td>LINESTRING </td>
<td>Geometrie. Single-Part Linie.</td>
<td>automatisch</td>
</tr>
</tbody>
</table>

### Section (Abschnitt)

<table>
<colgroup>
<col style="width: 27%" />
<col style="width: 19%" />
<col style="width: 35%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr>
<th><strong>Name </strong></th>
<th><strong>Typ </strong></th>
<th><strong>Beschrieb</strong></th>
<th><strong>Nachführung</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>fid </td>
<td>INTEGER </td>
<td>Eindeutiger Identifikator, nicht beständig</td>
<td>automatisch</td>
</tr>
<tr>
<td>id </td>
<td>TEXT </td>
<td>Beständiger eindeutiger Identifikator, konzipiert als UUID</td>
<td>automatisch</td>
</tr>
<tr>
<td>name </td>
<td>TEXT </td>
<td>Section-Name intern, individuell</td>
<td>fakultativ</td>
</tr>
<tr>
<td><strong>route_id </strong></td>
<td>TEXT </td>
<td>Zuweisung Route. Im Formular wird zur Orientierung der Routenname
angezeigt.</td>
<td>zwingend</td>
</tr>
<tr>
<td><strong>position </strong></td>
<td>INTEGER </td>
<td>Reihenfolge der Section innerhalb Route.</td>
<td>zwingend</td>
</tr>
<tr>
<td>sac_id </td>
<td>INTEGER </td>
<td>Beständige Routen-ID SAC-Tourenportal. Wird via Formularsuche
automatisch zugewiesen.</td>
<td>automatisch</td>
</tr>
<tr>
<td><strong>description </strong></td>
<td>TEXT </td>
<td>Section-Beschreibung intern, individuell</td>
<td>fakultativ</td>
</tr>
<tr>
<td>edit_recaluclate_segments </td>
<td>INTEGER </td>
<td>Möglichkeit der Neuberechnung Segmentzuweisung und
Geometrieableitung Section. Siehe Formular.</td>
<td>fakultativ</td>
</tr>
<tr>
<td>created_at<br />
created_by<br />
updated_at<br />
updated_by</td>
<td>TEXT</td>
<td>Automatisches Editor-Tracking im Hintergrund</td>
<td>automatisch</td>
</tr>
<tr>
<td>geom </td>
<td>MULTILINESTRING </td>
<td>Geometrie. Multipart Linie, damit effizientes Erfassen möglich. Beim
Export je nach Anforderungen nur SinglePart zulassen.</td>
<td>automatisch</td>
</tr>
</tbody>
</table>

### Route

<table>
<colgroup>
<col style="width: 13%" />
<col style="width: 19%" />
<col style="width: 48%" />
<col style="width: 18%" />
</colgroup>
<thead>
<tr>
<th><strong>Name </strong></th>
<th><strong>Typ </strong></th>
<th><strong>Beschrieb</strong></th>
<th><strong>Nachführung</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>fid </td>
<td>INTEGER </td>
<td>Eindeutiger Identifikator, nicht beständig</td>
<td>automatisch</td>
</tr>
<tr>
<td>id </td>
<td>TEXT </td>
<td>Beständiger eindeutiger Identifikator, konzipiert als UUID</td>
<td>automatisch</td>
</tr>
<tr>
<td><strong>name </strong></td>
<td>TEXT </td>
<td>Route-Name intern. Dient der Orientierung in den Formularen.</td>
<td>fakultativ, aber sehr nützlich.</td>
</tr>
<tr>
<td><strong>description </strong></td>
<td>TEXT </td>
<td>Route-Beschreibung intern, individuell</td>
<td>fakultativ</td>
</tr>
<tr>
<td>url </td>
<td>TEXT </td>
<td><p>Zwei Möglichkeiten (wenn möglich automatisiert befüllen):</p>
<ul>
<li><p><strong>URL zur Route im Frontend</strong></p></li>
<li><p><strong>URL zur aktuellsten Version im Backend</strong></p></li>
</ul></td>
<td>fakultativ</td>
</tr>
<tr>
<td><strong>sac_id </strong></td>
<td>INTEGER </td>
<td>Beständige Routen-ID SAC</td>
<td>zwingend</td>
</tr>
<tr>
<td>sg_id </td>
<td>INTEGER </td>
<td>Beständige Routen-ID von Skitourenguru, Set Schweizer Routen.</td>
<td>zwingend wo vorhanden.</td>
</tr>
<tr>
<td>sg_type </td>
<td>INTEGER </td>
<td>Routentyp Skitourenguru</td>
<td>zwingend wo vorhanden.</td>
</tr>
<tr>
<td>sg_triage </td>
<td>INTEGER </td>
<td>SAC-interne Routentriage für Skitourenguru-Publikaiton.</td>
<td>zwingend wo vorhanden.</td>
</tr>
<tr>
<td>created_at<br />
created_by<br />
updated_at<br />
updated_by</td>
<td>TEXT </td>
<td>Automatisches Editor-Tracking im Hintergrund</td>
<td>automatisch</td>
</tr>
<tr>
<td>geom </td>
<td>MULTILINESTRING </td>
<td>Geometrie. Multipart Linie.</td>
<td>automatisch</td>
</tr>
</tbody>
</table>