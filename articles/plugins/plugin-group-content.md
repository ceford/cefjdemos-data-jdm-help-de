<!--
{
    "source": "https://docs.joomla.org/Chunk4x:Extensions_Plugin_Manager_Edit_Content_Group",
    "title": "Inhaltsgruppe",
    "description": " ",
    "author": ""
}
-->

## Gruppenbeschreibung

### Inhalt – Zustimmung bestätigen

![Plugin „Zustimmung bestätigen“ für Inhalte](../../../de/images/plugins/plugin-group-content/01-confirmconsent.png)

- **Kurze Datenschutzerklärung** Kurzer Hinweis auf den Text, der über dem Kontrollkästchen für die Datenschutzzustimmung angezeigt wird.
- **Datenschutzbeitrag** Wählen/erstellen Sie bei Bedarf Ihren Datenschutzbeitrag, der mit Ihrem Formular verknüpft werden soll.

Weitere Informationen finden Sie unter Datenschutzzustimmung – Plugin-Konfiguration

### Inhalt – Kontakt

![Kontakt-Plugin für Inhalte](../../../de/images/plugins/plugin-group-content/02-contact.png)

- **Weiterleitung** Sie können den Namen des Autors verknüpfen mit:
  - Zugehöriger Kontaktseite.
  - Auf der zugehörigen Kontaktprofilseite angegebenen Webseite.
  - Im zugehörigen Kontaktprofil angegebenen E-Mail-Adresse.
- **Link auch auf Aliasnamen anwenden** Verknüpft die tatsächlichen Benutzerdaten, auch wenn in den Beitragsoptionen ein Autorenalias festgelegt ist.

### Inhalt – E-Mail-Verschleierung

Dieses Plugin verschleiert alle E-Mail-Adressen in Inhalten mithilfe von JavaScript, um Spambots abzuwehren. Dies hilft zu verhindern, dass in Beiträgen enthaltene E-Mail-Adressen zu Spam-E-Mail-Listen hinzugefügt werden. Sie können die E-Mail-Verschleierung innerhalb eines Beitrags deaktivieren, indem Sie {emailcloak=off} an beliebiger Stelle in den Beitragstext einfügen. In diesem Fall werden keine E-Mail-Adressen im Beitrag durch dieses Plugin verschleiert.

![Plugin „E-Mail-Verschleierung“ für Inhalte](../../../de/images/plugins/plugin-group-content/03-emailcloak.png)

- **Modus** Legt fest, wie die E-Mail-Adressen angezeigt werden. Die Optionen sind *Als verknüpfte mailto-Adresse* oder als *Nicht verknüpfbarer Text*.

### Inhalt – Felder

Dieses Plugin ermöglicht es Ihnen, ein benutzerdefiniertes Feld anzuzeigen, das mit dem Plugin *Schaltfläche – Felder* oder mithilfe der Syntax `{field #}` direkt im Editorbereich eingefügt wurde. 

![Inhalt felder plugin](../../../de/images/plugins/plugin-group-content/04-fields.png)

Syntax:

- **`{field 1}`** zeigt das Feld mit der ID 1 an.
- **`{field 1,foo}`** zeigt das ausgewählte Feld mithilfe des alternativen Layouts `foo` an.
- **`{fieldgroup 2}`** zeigt alle Felder innerhalb der Feldgruppe mit der ID 2 an.

### Inhalt – Intelligente Suche

Änderungen an den Inhalten aktualisieren den Index der Intelligenten Suche nicht, wenn Sie dieses Plugin nicht aktivieren.

![Inhalt intelligente suche plugin](../../../de/images/plugins/plugin-group-content/05-finder.png)

### Inhalt – Joomla

![Joomla-Plugin für Inhalte](../../../de/images/plugins/plugin-group-content/06-joomla.png)

- **Löschen von Kategorien prüfen** Prüft, ob Kategorien vollständig leer sind, bevor sie gelöscht werden.
- **E-Mail bei neuem Websitebeitrag** Sendet Benutzern eine E-Mail, wenn *E-Mail senden* auf *Ein* steht und ein neuer Beitrag über das Frontend eingereicht wurde.

### Inhalt – Module laden

Dieses Plugin ermöglicht es, ein Modul mit der Syntax `{loadposition xx}` innerhalb eines Beitrags zu platzieren, wobei `xx` ein benutzerdefinierter Positionscode ist. Wenn Sie beispielsweise ein Modul mit dem Positionswert `myposition1` erstellen, wird durch die Eingabe des Textes `{loadposition myposition1}` innerhalb eines Beitrags das Modul an dieser Stelle im Beitrag angezeigt.

![Plugin „Module laden“ für Inhalte](../../../de/images/plugins/plugin-group-content/07-loadmodule.png)

- **Stil** Der Stil für das geladene Modul.

### Inhalt – Seitenumbruch

Dieses Plugin fügt einem in Seiten unterteilten Beitrag eine Inhaltsverzeichnisfunktion hinzu. Dies geschieht automatisch durch die Verwendung der Schaltfläche „Seitenumbruch“, die im unteren Bereich des Textfelds in einem Beitrag hinzugefügt wird. Der HTML-Code ist hier als Referenz für die verfügbaren Optionen enthalten. Der Seitenumbruch wird selbst im Textfenster als einfache horizontale Linie angezeigt.

![Plugin „Seitenumbruch“ für Inhalte](../../../de/images/plugins/plugin-group-content/08-pagebreak.png)

- **Seitentitel anzeigen** Legt fest, ob die Titel- und Überschriftenattribute des Plugins zum Seitentitel-Tag hinzugefügt werden.
- **Überschrift des Beitragsindex** Blendet die Überschrift des Beitragsindex ein oder aus. Die Überschrift wird über dem Inhaltsverzeichnis angezeigt.
- **Benutzerdefinierte Überschrift des Beitragsindex** Geben Sie einen benutzerdefinierten Text für die Überschrift des Beitragsindex ein. Wenn das Feld leer ist, wird der Standardtext verwendet.
- **Inhaltsverzeichnis** Legt fest, ob ein Inhaltsverzeichnis für mehrseitige Beiträge ausgeblendet oder angezeigt wird.
- **Alle anzeigen** Legt fest, ob Benutzern die Option angeboten wird, alle Seiten eines Beitrags anzuzeigen.
- **Darstellungsstil** Zeigt den Beitrag auf separaten Seiten, in Registerkarten oder in Slidern an.

### Inhalt – Seitennavigation

Dieses Plugin ermöglicht es Ihnen, Navigationslinks „Nächster“ und „Vorheriger“ zu Beiträgen hinzuzufügen, beispielsweise bei Verwendung eines Blog- oder Listenlayouts. Diese Funktion kann mit den folgenden Joomla!-Parametern gesteuert werden:

- **Navigation anzeigen** im Bildschirm „Beitrag – Globale Konfiguration“
- **Navigation anzeigen** im Abschnitt „Parameter – Komponente“ des Bildschirms „Menüeintrag – Neu/Bearbeiten – Parameter – Komponente“ für Beitragslayouts.

Beachten Sie, dass bei Deaktivierung des Plugins „Seitennavigation“ in diesem Bildschirm keine Seitennavigation angezeigt wird und die oben genannten Parametereinstellungen keine Wirkung haben.

![Plugin „Seitenumbruch“ für Inhalte](../../../de/images/plugins/plugin-group-content/09-pagenavigation.png)

- **Position** Position des Navigationslinks. Die Optionen sind *Über dem Beitrag* oder *Unter dem Beitrag*.
- **Relativ zu** Legt die relative Position für die Positionsparameter fest. „Text“ platziert den Link direkt über oder unter dem Beitragsinhalt. „Vollständiger Beitrag“ platziert ihn über oder unter der vollständigen Anzeige einschließlich Titel und „Weiterlesen“.
- **Linktext** Wählen Sie aus, was als Linktext angezeigt werden soll.

### Inhalt – Abstimmung

![Plugin für Inhaltsabstimmungen](../../../de/images/plugins/plugin-group-content/10-vote.png)

- **Position** Position der Abstimmung.

*Übersetzt von openai.com*