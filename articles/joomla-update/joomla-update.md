<!--
{
    "source": "https://docs.joomla.org/Help4.x:Joomla_Update",
    "title": "Joomla-Aktualisierung: Einf\u00fchrung",
    "description": " ",
    "author": ""
}
-->

## Beschreibung

Diese Seite ermöglicht die Aktualisierung von Joomla! mithilfe eines Aktualisierungspakets aus dem Joomla!-Code-Repository. Es ist am besten und sichersten, Joomla mit dieser Methode selbst zu aktualisieren.

## Zugriff

Im **Startseiten-Dashboard → Benachrichtigungsfeld** wird das Joomla-Symbol eine von zwei Meldungen anzeigen:
- **Joomla ist aktuell**
- **X.Y.Z verfügbar – Jetzt aktualisieren!**

Wählen Sie das Symbol aus.

Außerdem zeigt **System → Aktualisierungsfeld → Joomla** entweder ein Häkchen an, das bedeutet, dass Joomla aktuell ist, oder eine Versionsnummer, die bedeutet, dass eine neue Version verfügbar ist.

## Screenshot

Wenn Ihre Website aktuell ist, wird dieser Bildschirm angezeigt:

![Hochladen & Aktualisieren – aktuell](../../../en/images/joomla-update/joomla-update/01-upload-update-up-to-date.png)

Wenn eine Aktualisierung verfügbar ist, wird dieser Bildschirm angezeigt:

![Hochladen & Aktualisieren – Aktualisierung verfügbar](../../../en/images/joomla-update/joomla-update/02-upload-update-available.png)

Wenn Sie eine Haupt- oder Nebenversion aktualisieren, wird ein Bildschirm zur Prüfung vor der Aktualisierung angezeigt:

![Hochladen & Aktualisieren – Prüfung vor der Aktualisierung](../../../en/images/joomla-update/joomla-update/03-upload-update-pre-update-check.png)

Wählen Sie jeden der drei Menüpunkte aus, um zu sehen, ob Aufmerksamkeit erforderlich ist.

## Aktualisierung starten

Wenn Sie nicht die neueste Version von Joomla verwenden, können Sie die neueste Aktualisierung von dieser Seite installieren. Stellen Sie dazu sicher, dass Sie eine Sicherung erstellt haben, und aktivieren Sie das Kontrollkästchen **Ich bin mir bewusst ...**, um anzugeben, dass Sie dies getan haben. Wählen Sie anschließend die Schaltfläche **Aktualisierung starten** aus. Joomla installiert dann die neueste Version.

Der Aktualisierungsbildschirm zeigt während des Aktualisierungsvorgangs einen Fortschrittsbalken an.

### Hochladen und Aktualisieren

Mit dieser Schaltfläche können Sie Joomla aktualisieren, wenn sich Ihr Server hinter einer Firewall befindet oder aus anderen Gründen keine Verbindung zu den Aktualisierungsservern herstellen kann. Laden Sie zunächst das Joomla-Aktualisierungspaket im ZIP-Format von der offiziellen Joomla-Downloadseite herunter.

Sie müssen *upload_max_filesize* und *post_max_size* in PHP auf 64 MB setzen und das PHP-Speicherlimit auf 256 MB festlegen. Andernfalls kann die Aktualisierung fehlschlagen. Ein guter Grund, diese Sicherung zu erstellen!

![Hochladen & Aktualisieren – hochladen und installieren](../../../en/images/joomla-update/joomla-update/04-upload-update-upload-install.png)

## Aktualisierungsoptionen

Mit der Schaltfläche „Optionen“ in der Werkzeugleiste können Sie den Aktualisierungstyp auswählen:

- **Standard** Dies wird für Websites verwendet, die bei der installierten Version bleiben sollen.
- **Joomla Next** Dies wird für Websites verwendet, die normalerweise auf die nächste Hauptversion wechseln, sobald eine stabile Version veröffentlicht wird.
- **Benutzerdefinierte URL** Für Entwickler zur Auswahl einer Aktualisierungsquelle.

*Übersetzt von openai.com*