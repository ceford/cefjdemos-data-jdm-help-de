<!--
{
    "source": "https://docs.joomla.org/Chunk4x:Extensions_Plugin_Manager_Edit_Editor_Group",
    "title": "Editorengruppe",
    "description": " ",
    "author": ""
}
-->

## Gruppenbeschreibung

Editor-Plugins helfen Benutzern bei der Eingabe von Text mit Markup oder Layouts für spezielle Zwecke, beispielsweise für HTML-Fragmente oder Code. Um einen Editor zu verwenden, kennzeichnet der Softwareentwickler das Dateneingabefeld als Typ `Editor`. Wenn keine Editor-Plugins aktiviert sind, wird es als einfaches Textbereichsfeld angezeigt. Wenn ein oder mehrere Editor-Plugins aktiviert sind, wird das Standard-Plugin der Website verwendet, das in der globalen Konfiguration festgelegt ist, sofern es nicht durch das vom Benutzer bevorzugte Plugin überschrieben wird, das im Benutzerprofil festgelegt ist. Joomla verfügt über die drei unten aufgeführten Editor-Plugins im Kern. Zusätzliche Editor-Plugins von Drittanbietern sind möglicherweise verfügbar. Einige Editoren bieten eine sehr große Auswahl an Optionen.

### Editor – CodeMirror

Der CodeMirror-Editor ist ein Code-Editor, der einen Editor bereitstellt, der besser für Quellcode geeignet ist. Er bietet Syntaxhervorhebung für viele Programmiersprachen. Er kann nicht übereinstimmende Tags anzeigen und hilft außerdem dabei, eine konsistente Einrückung des Codes beizubehalten.

![Optionsformular von CodeMirror](../../../de/images/plugins/plugin-group-editors/01-codemirror.png)

- **Listennummern** Zeigt Zeilennummern im Editor an.
- **Code-Faltung** Ermöglicht das Falten von Codeblöcken.
- **Gutter** Code-Markierung und Code-Faltung.
- **Aktive Zeile hervorheben** Hebt die Zeile hervor, in der sich der Cursor befindet.
- **Übereinstimmungen der Auswahl hervorheben** Hebt Vorkommen des ausgewählten Wortes im gesamten Dokument hervor.
- **Tags abgleichen** Hebt übereinstimmende Tags hervor.
- **Klammern abgleichen** Hebt übereinstimmende Klammern hervor.
- **Tag-Vervollständigung** Automatische Vervollständigung von Tags.
- **Klammer-Vervollständigung** Automatische Vervollständigung von Klammern.
- **Tastaturbelegung** Lässt CodeMirror wie andere beliebte Editoren funktionieren.
- **Vollbildmodus umschalten** Wählt die Funktionstaste aus, die zum Umschalten des Vollbildmodus verwendet werden soll.
- **Modifikator-Tasten verwenden** Wählt beliebige Modifikatortasten aus, die zusammen mit der Taste zum Umschalten des Vollbildmodus verwendet werden sollen.

### Editor – Keiner

Dieses Plugin lädt einen einfachen Texteditor. Diese Option kann verwendet werden, wenn HTML-Code aus einer anderen Quelle eingefügt wird und nicht gewünscht ist, dass der HTML-Code von einem WYSIWYG-Editor verändert wird. Dieses Plugin verfügt über keine Optionen.

![Das Editor-Plugin „Keiner“ verfügt über keine Optionen](../../../en/images/plugins/plugin-group-editors/02-none.png)

### Editor – TinyMCE

Der TinyMCE-Editor ist ein WYSIWYG-Editor und der Standardeditor für die Eingabe von HTML in Joomla!.

![Das Formular mit den TinyMCE-Plugin-Optionen](../../../en/images/plugins/plugin-group-editors/03-tinymce.png)

- **Registerkarte zur Auswahl des Sets** Wählen Sie die Funktionalität *Set 2*, *Set 1* oder *Set 0*. Wenn *Set 2* ausgewählt ist, sehen Sie den Editor für die Nutzung durch die *Öffentlichkeit*. *Set 1* ist standardmäßig für Manager und Registrierte ausgewählt, *Set 0* ist standardmäßig für Administratoren, Editoren und Super User ausgewählt.

Jede Registerkarte enthält eine lange Liste von Optionen, die hier nicht dargestellt werden. Die folgende Liste ist eine Auswahl.

- **Website-Design** Wählen Sie das Design aus, das auf den TinyMCE-Editor angewendet wird, wenn er auf Ihrer Website angezeigt wird.
- **Administrator-Design** Wählen Sie das Design aus, das auf den TinyMCE-Editor angewendet wird, wenn er im Administrator-Backend angezeigt wird.
- **Symbolleistenmodus** Steuert, wie die Symbolleisten-Schaltflächen angezeigt werden, die sich nicht in der ersten Zeile befinden.
- **Bilder per Drag-and-drop** Aktiviert Drag-and-drop zum Hochladen von Bildern.
- **Bilderverzeichnis** Das Verzeichnis mit den Bilddateien, die relativ zum Standardbilderordner aufgelistet werden sollen (festgelegt unter Medien > Optionen).
- **Entitätskodierung** Steuert, wie HTML-Entitäten kodiert werden. Die empfohlene Einstellung ist `raw`. `named` = verwendet die Kodierung benannter Entitäten (zum Beispiel `<`). `numeric` = verwendet numerische HTML-Kodierung (zum Beispiel `%03c`). raw = HTML-Entitäten nicht kodieren. Beachten Sie, dass die Suche nach Inhalten möglicherweise nicht ordnungsgemäß funktioniert, wenn die Einstellung nicht `raw` ist.
- **Automatische Sprachauswahl** Bei „Ja“ wird die Sprache des Editors automatisch an die ausgewählte Sprache der Benutzeroberfläche angepasst. Wenn die Sprache von Tiny nicht vorhanden ist, wird als Sprache des Editors standardmäßig Englisch verwendet.
- **Textrichtung** Gibt an, ob die Sprache von *links nach rechts* oder von *rechts nach links* gelesen wird (zum Beispiel wie Arabisch). Standard ist *links nach rechts*.
- **CSS-Klassen der Vorlage** Legt fest, ob die Datei *editor.css* geladen wird. Wenn für die Standardvorlage keine solche Datei gefunden wird, wird die Datei *editor.css* der Systemvorlage verwendet. Standard ist *Ja*.
- **Benutzerdefinierte CSS-Klassen** Optionaler vollständiger URL-Pfad zu einer benutzerdefinierten CSS-Datei. Wenn dieser angegeben wird, überschreibt er die Einstellung für die CSS-Klassen der Vorlage.
- **URLs** Legt fest, ob für Links relative oder absolute URLs verwendet werden. Standard ist *Relativ*.
- **Neue Zeilen** Legt fest, ob neue Zeilen als *P-Elemente* oder *BR-Elemente* interpretiert werden. Standard ist *P-Elemente*.
- **Joomla-Textfilter verwenden** Wenn aktiviert, wird der Textfilter aus der globalen Joomla-Konfiguration auf jede Benutzergruppe angewendet. Wenn deaktiviert, werden die hier definierten Filter für alle Benutzergruppen verwendet.
- **Verbotene Elemente** Die Elemente, die aus dem Text entfernt werden. Standard ist *applet*, wodurch Applet-Elemente aus dem Text entfernt werden.
- **Gültige Elemente** Legt fest, welche Elemente im bearbeiteten Text verbleiben, wenn der Editor speichert (die Standardregel für diese Option ist eine Mischung aus der vollständigen HTML5- und HTML4-Spezifikation).
- **Erweiterte gültige Elemente** Optionale Liste gültiger HTML-Elemente, die zum bestehenden Regelsatz hinzugefügt werden sollen.
- **Größenänderung** Aktiviert/deaktiviert die Größenänderung des Editorbereichs (vertikal und auch horizontal, wenn *Horizontale Größenänderung* aktiviert ist).
- **Horizontale Größenänderung** Aktiviert/deaktiviert die horizontale Größenänderung.
- **Elementpfad** Wenn diese Option aktiviert ist, werden die festgelegten Klassen für den markierten Text angezeigt.
- **Wortanzahl** Schaltet die Wortzählung ein oder aus.
- **Markdown** Ermöglicht die Verwendung einer Markdown-ähnlichen Syntax zum Erstellen von Links, Listen und anderen Formatierungen. Diese spezielle Syntax wird in reguläres HTML umgewandelt und gespeichert. Beispielsweise kann der Benutzer `# text` eingeben, um eine Überschrift zu erstellen, oder `**text**`, um Text fett zu formatieren.
- **Erweitertes Bild** Schaltet ein erweitertes Bilddialogfeld ein oder aus.
- **Erweiterte Liste** Schaltet die Möglichkeit ein oder aus, Zahlenformate und Aufzählungszeichen in nummerierten und nicht nummerierten Listen festzulegen.
- **Kontextmenü** Schaltet das Kontextmenü ein oder aus.
- **Benutzerdefiniertes Plugin** Fügen Sie dem Editor benutzerdefinierte TinyMCE-Plugins hinzu, indem Sie sie hier angeben.
- **Benutzerdefinierte Schaltfläche** Fügen Sie dem Editor benutzerdefinierte TinyMCE-Schaltflächen hinzu, indem Sie sie hier angeben.

*Übersetzt von openai.com*