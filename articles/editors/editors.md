<!--
{
    "source": "https://docs.joomla.org/Help4.x:Editors",
    "title": "Editoren: Einf\u00fchrung",
    "description": " ",
    "author": ""
}
-->

## TinyMCE

TinyMCE ist der Standardeditor für Frontend- und Backend-Benutzer. Der
Editor bietet Benutzern beim Bearbeiten von Inhalten eine vertraute
Textverarbeitungsoberfläche.

TinyMCE kann mit 3 verschiedenen Sätzen von Symbolleisten-Schaltflächen
konfiguriert werden. Dies wird im Plugin „Editor - TinyMCE“ festgelegt.

### Symbolleisten

#### Einfaches Preset

Der Symbolleistensatz 2 bietet eine Reihe von Schaltflächen wie unten
dargestellt. Der Satz ist standardmäßig der öffentlichen Benutzergruppe
zugewiesen.

![TinyMCE-Symbolleistensatz 2](../../../de/images/editors/editors/01-set-2.png)

- Mit den Schaltflächen kann Text fett, unterstrichen oder durchgestrichen formatiert werden.
- Rückgängig und Wiederholen.
- Ungeordnete Liste, geordnete Liste.
- Als Text einfügen: Beim Kopieren und Einfügen von Text aus anderen Quellen,
  z. B. PDF-Dateien, Textdokumenten oder Webseiten, enthält der ausgewählte Text
  häufig Formatierungsinformationen, die nicht benötigt oder gewünscht werden. Durch
  die Verwendung von „Als Text einfügen“ werden alle Formatierungen aus dem Text
  entfernt.

#### Mittleres Preset

Der Symbolleistensatz 1 bietet zwei Reihen von Schaltflächen wie unten
dargestellt. Der Satz ist standardmäßig der Manager- und der registrierten
Benutzergruppe zugewiesen.

![TinyMCE-Symbolleistensatz 1](../../../de/images/editors/editors/02-set-1.png)

Diese Option bietet alle im obigen Symbolleistensatz 2 dokumentierten
Schaltflächen. Zusätzlich sind die folgenden Optionen verfügbar.

#### Mittel: Obere Reihe

- CMS-Inhalt: Die Dropdown-Liste bietet Zugriff auf die Verknüpfung mit einem Beitrag,
  Kontakt, Feld, Medium, Menü oder Modul.

Beitrag: Das Beispiel zeigt, wie einfach ein Link zu einem beliebigen Beitrag auf
der aktuellen Website erstellt werden kann.

![Modaler TinyMCE-Linkauswahldialog](../../../de/images/editors/editors/03-link-button.png)

So erstellst du einen Link zum gewünschten Beitrag:

- Platziere den Cursor an der Stelle im Beitrag, an der der Titel des verknüpften
  Beitrags eingefügt werden soll.
- Klicke auf die Schaltfläche „Beitrag“, um das Fenster zu öffnen.
- Klicke im Fenster auf den Titel, um den gewünschten Beitrag auszuwählen. Du
  kannst die Suche und die Filter verwenden, um den gewünschten Beitrag zu finden.
- An der aktuellen Cursorposition wird ein Link mit dem Titel des Beitrags eingefügt.
- Bei Bedarf kannst du den Linktext bearbeiten.

Auf dieselbe Weise kannst du andere Elemente wie Medien, Module usw. verknüpfen.

Seitenumbruch: Mit dieser Schaltfläche kannst du innerhalb eines Beitrags einen
Seitenumbruch einfügen. Ein Seitenumbruch ermöglicht die Seitennavigation, wenn der
Beitrag in einem Layout angezeigt wird. Dies ist für lange Beiträge nützlich. Wenn diese
Schaltfläche gedrückt wird, wird ein Fenster wie unten dargestellt angezeigt:

![TinyMCE-Formular für Seitenumbruch](../../../de/images/editors/editors/04-pagebreak-button.png)

- **Seitentitel**. Gib den Titel ein, der für die neue Seite angezeigt werden soll (zum
  Beispiel „Seite 2“).
- **Alias des Inhaltsverzeichnisses**. Optionales Feld, das im Inhaltsverzeichnis
  für diese Seite angezeigt wird. Bei einem mehrseitigen Beitrag zeigt Joomla ein
  „Inhaltsverzeichnis“ für die Seite an, über das der Benutzer jede Seite auswählen kann.
  Wenn dieses Feld leer bleibt, wird der Seitentitel verwendet. Wenn ein anderer Titel im
  Inhaltsverzeichnis angezeigt werden soll, gib ihn hier ein.
- **Seitenumbruch einfügen**. Klicke auf diese Schaltfläche, um den Seitenumbruch mit
  den eingegebenen Feldern einzufügen. Der Seitenumbruch wird als graue gestrichelte Linie
  über den gesamten Beitrag angezeigt. Beachte, dass ein Seitenumbruch nicht bearbeitet
  werden kann. Wenn du ein Feld im Seitenumbruch ändern musst, klicke im Beitrag direkt
  hinter den Seitenumbruch, drücke die Rücktaste, bis der Seitenumbruch gelöscht ist, und
  füge anschließend einen neuen Seitenumbruch mit den gewünschten Informationen ein.
- Die Konfiguration wird im Plugin „Inhalt – Seitenumbruch“ festgelegt.

Weiterlesen: Diese Schaltfläche fügt im Beitrag einen Weiterlesen-Umbruch ein. Dieser
wird als rote gepunktete Linie über den gesamten Beitrag angezeigt.

- Wenn ein Beitrag einen Weiterlesen-Umbruch enthält, wird zunächst nur der Text vor dem Umbruch,
  der als Einführungstext bezeichnet wird, zusammen mit einem Weiterlesen-Link angezeigt. Wenn
  der Benutzer auf diesen Link klickt, wird entweder der gesamte Beitrag oder nur der Teil nach
  dem Weiterlesen-Link angezeigt. Dies hängt von der Einstellung der Parameter für den
  Einführungstext
  des Beitrags ab.
- Mit dem Weiterlesen-Umbruch kannst du auf Seiten Platz sparen, indem nur der Einführungstext
  angezeigt wird.
- Wenn du Umbrüche für einen Beitrag einfügen möchtest, der in einem Beitragslayout angezeigt
  wird, verwende die Schaltfläche „Seitenumbruch“.

Die Schaltflächen in der Dropdown-Liste für CMS-Inhalte können unter
„Plugins – editors-xtd“ deaktiviert werden.

- Mit den Schaltflächen oben links kannst du Text kursiv formatieren. Daneben
  befinden sich Schaltflächen für die Ausrichtung links, rechts, zentriert und im Blocksatz.
- Formate: Wähle vordefinierte Formate für Überschriften, Inline-Elemente, Blöcke usw. aus.
- Einzug verringern (nach links verschieben) und Einzug vergrößern (nach rechts einrücken).
- Drei Punkte: Zweite Symbolleistenreihe anzeigen.

#### Medium: Zweite Zeile

- Link einfügen/bearbeiten: Um einen Link einzufügen oder zu bearbeiten, wählen Sie den verlinkten Text aus und
  klicken Sie auf diese Schaltfläche. Ein Popup-Dialog wird angezeigt, in dem Sie Details
  zum Link eingeben können.
- Link entfernen: Um einen Link zu entfernen, markieren Sie den verlinkten Text und klicken Sie auf
  diese Schaltfläche.
- Anker: Ein Anker ist ein Lesezeichen innerhalb eines Beitrags, über das Sie direkt zu dieser Stelle im Beitrag verlinken können.
- Quellcode: Ein Popup mit dem HTML-Quellcode wird angezeigt, sodass Sie den HTML-Quellcode bearbeiten können.
- Horizontale Linie einfügen: Um eine horizontale Linie einzufügen, bewegen Sie den Cursor
  an die gewünschte Stelle innerhalb des Beitrags und klicken Sie auf diese Schaltfläche.
- Tabelle: Neue Tabelle einfügen, Eigenschaften der Tabellenzeile, Eigenschaften der Tabellenzelle,
  Zeile davor einfügen, Zeile danach einfügen, Zeile löschen, Spalte davor einfügen,
  Spalte danach einfügen, Spalte löschen, Zusammengeführte Tabellenzellen teilen, Tabellenzellen
  zusammenführen.
- Tiefgestellt, hochgestellt, Sonderzeichen.
- Text in einem Popup in der Vorschau anzeigen.

#### Erweiterte Voreinstellung

Das Symbolleisten-Set 0 bietet die umfangreichsten Bearbeitungsoptionen, wie unten dargestellt.
Das Set ist standardmäßig der Benutzergruppe Administrator, Editor und
Super Users zugewiesen.

![TinyMCE-Datensatz 0](../../../de/images/editors/editors/05-set-0.png)

Diese Option bietet alle oben im Abschnitt zur Symbolleiste von Set 1 dokumentierten Schaltflächen.
Zusätzlich stehen die folgenden Optionen zur Verfügung.

#### Erweitert: Obere Zeile

- Blöcke: Absatz, Überschriften, Vorformatiert.
- Schriftarten: Wählen Sie die gewünschte Schriftart aus.
- Schriftgröße: Wählen Sie die gewünschte Schriftgröße aus.
- Suchen und Ersetzen.
- Bild einfügen/bearbeiten: Um ein Bild einzufügen, platzieren Sie den Cursor an der gewünschten
  Stelle und klicken Sie auf diese Schaltfläche. Ein Popup-Dialog wird angezeigt, in dem Sie
  Quelle, Breite oder Höhe sowie weitere Informationen zum Bild eingeben können.

#### Erweitert: Zweite Zeile

- Textfarbe oder Hintergrundfarbe auswählen.
- Vollbild.
- Emoticons.
- Medium einfügen: Um ein Medium einzufügen, platzieren Sie den Cursor an der gewünschten
  Stelle und klicken Sie auf diese Schaltfläche. Ein Popup-Dialog wird angezeigt, in dem Sie
  Typ, Datei oder URL sowie weitere Informationen zum Medium eingeben können.
- Richtung von links nach rechts oder Richtung von rechts nach links: Mit diesen Schaltflächen
  können Sie die Textrichtung eingeben oder ändern, beispielsweise für Sprachen, die von rechts
  nach links gelesen werden.
- Ausschneiden, Kopieren, Einfügen.
- Unsichtbare Zeichen anzeigen (z. B. Absatzenden).
- Blöcke anzeigen.
- Geschütztes Leerzeichen.
- Blockzitat.
- Vorlage einfügen.

#### Erweitert: Dritte Zeile

- Den Beitragstext drucken.
- Codebeispiel einfügen/bearbeiten.
- Datum/Uhrzeit einfügen.
- Formatierung löschen.

### Barrierefreiheit

TinyMCE ist mit Screenreadern wie
<a href="https://www.freedomscientific.com/products/software/jaws/"
rel="nofollow noreferrer noopener">JAWS</a> und
<a href="https://www.nvaccess.org/"
rel="nofollow noreferrer noopener">NVDA</a> kompatibel. Sie können
es auch dann effektiv nutzen, wenn Sie keine Maus verwenden.

#### Tastenkürzel

| Aufgabe                                     | PC                     | macOS                  |
|---------------------------------------------|------------------------|------------------------|
| Fokus auf die Menüleiste setzen/zu ihr springen | Alt+F9                 | ⌥+F9                 |
| Fokus auf die Symbolleiste setzen/zu ihr springen | Alt+F10                | ⌥+F10                |
| Fokus auf den Elementpfad setzen/zu ihm springen | Alt+F11                | ⌥+F11                |
| Menü/Untermenü/Dialog schließen                | Esc                    | esc                    |
| Zum Inhaltsbereich des Editors zurückkehren        | Esc                    | esc                    |
| In Menü/Symbolleiste nach links/rechts navigieren | Tab und Pfeiltasten | Tab und Pfeiltasten |

Weitere Informationen:

- <a href="https://www.tiny.cloud/docs/advanced/accessibility/"
  rel="nofollow noreferrer noopener">TinyMCE – Barrierefreiheit</a>
- Eine Liste der verfügbaren
  <a href="https://www.tiny.cloud/docs/advanced/keyboard-shortcuts/"
  rel="nofollow noreferrer noopener">Tastenkürzel</a> (PC, Mac)
  innerhalb des Editorinhalts.

## CodeMirror

Der „Editor – CodeMirror“ wurde entwickelt, um die Eingabe von HTML-Code
in einem Beitrag oder einer Beschreibung zu erleichtern. CodeMirror unterstützt Syntaxhervorhebung
und automatische Vervollständigung, wie in diesem Screenshot dargestellt.

![CodeMirror-Bearbeitungsformular](../../../de/images/editors/editors/06-codemirror.png)

- Die unten im Bearbeitungsfenster angezeigten Schaltflächen ermöglichen den Zugriff auf die Verknüpfung mit beliebigen
  Elementen der Website.
- CodeMirror bietet einige der gleichen Vorteile wie der „Editor –
  Keine“, erleichtert jedoch die Arbeit mit unformatiertem HTML-Code etwas.
- Die Konfiguration wird im Plugin „Editor –
  CodeMirror“
  festgelegt.

## Keine

Wenn für einen Benutzer „Editor – Keine“ ausgewählt ist, wird ein einfacher Texteditor angezeigt. Damit können Sie unformatiertes HTML eingeben. Über die Symbolleistenschaltfläche „Vorschau“ können Sie eine Vorschau der Darstellung des HTML anzeigen.

Beachten Sie, dass die Option „Keine“ nützlich sein kann, wenn Sie „Standardtext“ oder benutzerdefiniertes HTML eingeben, beispielsweise zum Erstellen eines PayPal-Links. TinyMCE formatiert HTML beim Speichern einer Datei automatisch neu und entfernt Teile davon. Dies kann dazu führen, dass komplexes HTML nicht ordnungsgemäß funktioniert.

Wenn dies geschieht, können Sie den Editor vorübergehend auf „Keine“ umstellen und den gewünschten Inhalt erstellen. Beachten Sie, dass Sie den Editor auf „Keine“ einstellen sollten, wenn Sie diesen Inhalt später bearbeiten möchten. Andernfalls können Sie Ihr benutzerdefiniertes HTML verlieren, wenn Sie den Inhalt mit TinyMCE öffnen und speichern.

Das Plugin „Editor – Keine“ verfügt über keine Konfiguration.

*Übersetzt von openai.com*