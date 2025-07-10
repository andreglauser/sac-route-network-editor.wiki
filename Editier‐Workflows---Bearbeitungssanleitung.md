# Editier-Workflows / Bearbeitungssanleitung

Alle Schritte erfolgen mit bestehender/bekannter
QGIS-Standard-Editier-Funktionalität

## Netzwerk (Segments) mit neuen Segmenten ergänzen

1.  Falls neues Segment an bestehendes Segment anknüpft, muss im ersten
    Schritt das bestehende Segment genau dort aufgetrennt werden, wo das
    neue Segment anschliesst. Die Verknüpfungen des aufgetrennten
    Segments zu bestehenden Sections und Routes werden im Hintergrund
    aktualisiert.

2.  Neues Segment mittels Snapping beim neu erstellten Schnittpunkt
    beginnen und zeichnen.

3.  In der Regel werden neue Segmente gutachterlich neu gezeichnet.
    Falls eine Referenzgeometrie (z.B. swisstopo TLM) vorhanden ist, das
    Werkzeug Spurverfolgung verwenden.

4.  Neue Segmente dürfen sich nirgends mit bestehenden Segmenten
    überlappen.

5.  Bei jeder Kreuzung im Netz starten oder enden alle Segmente, welche
    anknüpfen.

6.  Nach beenden Geometrie die notwendige Attributierung und ev.
    Kommentare vornehmen.

## Geometrie bestehender Routen optimieren (ohne Erfassung neue Route)

1.  Layer Segments anwählen, Stützpunkte bestehender Objekte mit
    Standardwerkzeugen schieben, löschen, ergänzen.

2.  Die abgeleiteten Geometiren von Sections und Routes werden «On the
    Fly» aktualisiert (Triggers innerhalb .sqlite).

3.  Segmente werden in der Regel nie gelöscht, sondern allenfalls
    entsprechend attributiert oder kurz beschrieben, weshalb nicht mehr
    relevant

## Neue Route mit neuen Sections anlegen

- Möglichkeit Spurverfolgung: mittels Spurverfolgung und Zuweisung
  Formular (wie in Video gezeigt)

- Möglichkeit Formular: Selektion Segmente, entfernen oder Zuweisen über
  Route- oder Section-Formular, siehe Screenshots unten

## Neue Section an bestehende Route anhängen

1.  Neue Section erstellen im Layer “Sections”, Routenreferenz und
    Position zuordnen im Formular

2.  Geometrie hinzufügen aus Segments mittels Spurverfolgung oder über
    Selektion Segmente

3.  Position-Code und Routenzuweisung eingeben, speichern, fertig  
    → Achtung: Position Codes der bestehenden Segmente ändern /
    überprüfen im Layer “Routes”, falls neue Section nicht an letzter
    Position.

## Bestehende Section in ihrer Ausdehnung auf Netz anpassen

Möglichkeit Geometrie-Bearbeitung: Werkzeuge zur
Multipart-Geometrie-Bearbeitung verwenden (in Video gezeigt)  
<img src="./media/image7.png" style="width:3.60417in;height:0.60417in"
alt="Ein Bild, das Schrift, Grafiken, Grafikdesign, Design enthält. KI-generierte Inhalte können fehlerhaft sein." />

Möglichkeit Formular-Bearbeitung: Selektion Segmente, entfernen über
<img width="475" height="250" alt="image9" src="https://github.com/user-attachments/assets/ba719ac8-f5df-4857-b6f8-702d50b5b589" />

Route- oder Section-Formular mit “Kindobjekte lösen”

<img width="402" height="243" alt="image8" src="https://github.com/user-attachments/assets/f1039fea-4735-4bae-b94d-0283aa1cd24d" />

oder Zuweisen (ergänzen) über Route- oder Section-Formular mit
“Kindobjekte verknüpfen”  
→ Vorsicht: jeweils kurze Zeit warten, bis Formular erscheint, dann nur
noch OK:  
