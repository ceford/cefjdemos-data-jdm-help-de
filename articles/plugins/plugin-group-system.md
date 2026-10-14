<!--
{
    "source": "https://docs.joomla.org/Chunk4x:Extensions_Plugin_Manager_Edit_System_Group",
    "title": "Systemgruppe",
    "description": " ",
    "author": ""
}
-->

## Gruppenbeschreibung

### System – Zusätzliche Barrierefreiheitsfunktionen

Dieses Plugin fügt Ihrer Website eine Symbolleiste für Barrierefreiheit mit zusätzlichen Optionen für Barrierefreiheit hinzu.

![Formular für zusätzliche Barrierefreiheitsfunktionen des Systems](../../../en/images/plugins/plugin-group-system/01-additional-accessibility-features.png)

### System – Debug

Dieses Plugin stellt Debugging-Informationen bereit. Der Bericht wird unterhalb des Hauptbildschirms der Frontend- und Backend-Oberflächen einer Joomla!-Installation angezeigt.

#### Plugin-Tab

![Formular für das System-Debugging, Plugin-Tab](../../../en/images/plugins/plugin-group-system/02-debug-plugin-tab.png)

- **Zulässige Gruppen** Benutzergruppen, die die Debugging-Informationen sehen, wenn diese aktiviert sind.
- **Profiling anzeigen** Gibt an, ob die Informationen zu den Profiling-Messpunkten angezeigt werden sollen.
- **Abfragen anzeigen** Gibt an, ob das SQL-Abfrageprotokoll in die Debugging-Informationen aufgenommen werden soll.
- **Speichernutzung anzeigen** Gibt an, ob Daten zur Speichernutzung in die Debugging-Informationen aufgenommen werden sollen.

#### Sprach-Tab

![Formular für das System-Debugging, Sprach-Tab](../../../en/images/plugins/plugin-group-system/03-debug-language-tab.png)

- **Fehler beim Parsen von Sprachdateien anzeigen** Gibt an, ob eine Liste von Sprachdateien mit Fehlern angezeigt werden soll, die nicht der Spezifikation für Joomla!-Sprachdateien entsprechen.
- **Sprachdateien anzeigen** Gibt an, ob die Sprachdateien angezeigt werden sollen, die zum Erzeugen der Seite geladen wurden.
- **Sprachzeichenfolge anzeigen** Gibt an, ob nicht definierte Sprachzeichenfolgen in die Debugging-Informationen aufgenommen werden sollen.
- **Erstes Wort entfernen** Gibt an, ob bei Zeichenfolgen mit mehreren Wörtern immer das erste Wort entfernt werden soll.
- **Vom Anfang entfernen** Entfernt die angegebenen Wörter vom Anfang der Sprachzeichenfolge. Bei mehreren Wörtern jedes Wort durch das Pipe-Zeichen ( | ) trennen, zum Beispiel: word1|word2
- **Vom Ende entfernen** Entfernt die angegebenen Wörter vom Ende der Sprachzeichenfolge. Bei mehreren Wörtern jedes Wort durch das Pipe-Zeichen ( | ) trennen, zum Beispiel: word1|word2

#### Protokollierungs-Tab

![Formular für das System-Debugging, Protokollierungs-Tab](../../../en/images/plugins/plugin-group-system/04-debug-logging-tab.png)

### System – Felder

Das Systemfelder-Plugin, das zur Anzeige der benutzerdefinierten Felder erforderlich ist.

### System – HTTP-Header

Dieses Plugin kann HTTP-Sicherheitsheader festlegen. Weitere Informationen zu diesem Plugin finden Sie in der Dokumentation zur Verwaltung von HTTP-Headern.

![Formular für System-HTTP-Header](../../../en/images/plugins/plugin-group-system/05-http-headers.png)

### System – Hervorheben

System-Plugin zum Hervorheben angegebener Begriffe.

### System – Job-Zeitplan

Dieses Plugin sucht nach auszuführenden Aufgaben von Job-Plugins.

![Formular für den System-Job-Zeitplan](../../../en/images/plugins/plugin-group-system/06-job-scheduler.png)

- **Intervall (in Minuten)** Auf null setzen, um das Plugin bei jedem Laden einer Seite auszuführen (zu Testzwecken).
- **Webcron** Auf „Ja“ setzen, um es als CLI-Befehl aufzurufen. Weitere Informationen finden Sie unter Eine CLI-Anwendung schreiben.
- **Aktivierungsschlüssel** Der Schlüssel, der in einem Webcron-Befehl übergeben werden soll.

### System – Joomla!-Statistiken

![Formular für Joomla!-Systemstatistiken](../../../en/images/plugins/plugin-group-system/07-joomla-statistics.png)

- **Eindeutige ID** Eine Kennung, mit der das Joomla!-Projekt eindeutige Installationen des Plugins zählen kann. Diese wird zusammen mit den Statistiken an den Server gesendet.
- **Intervall (Stunden)** Statistiken werden alle X Stunden gesendet. Der Standardwert ist 12.
- **Modus** Wählen Sie aus, wie die Statistiken gesendet werden sollen.

### System – Joomla!-Aktualisierungsbenachrichtigung

![Formular für Joomla!-Systemaktualisierungsbenachrichtigungen](../../../en/images/plugins/plugin-group-system/08-joomla-update-notification.png)

- **E-Mail-Adressen der Super User** Eine durch Kommas getrennte Liste der E-Mail-Adressen, die die E-Mails mit Aktualisierungsbenachrichtigungen erhalten. Die Adressen in der Liste MÜSSEN zu vorhandenen Benutzern Ihrer Website gehören, die über die Berechtigung „Super User“ verfügen. Wenn keine der aufgelisteten E-Mail-Adressen zu Super Usern gehört oder das Feld leer gelassen wird, erhalten alle Super User dieser Website die E-Mail mit der Aktualisierungsbenachrichtigung.
- **E-Mail-Sprache** Wenn Sie „Automatisch“ (Standard) auswählen, wird die E-Mail mit der Aktualisierungsbenachrichtigung an Super User in der Sprache der Website gesendet, die zum Zeitpunkt der Ausführung des Plugins aktiv ist. Durch die Auswahl einer Sprache wird erzwungen, dass die E-Mails mit Aktualisierungsbenachrichtigungen in dieser Sprache gesendet werden.

### System – Sprachcode

Ermöglicht das Ändern des Sprachcodes im generierten HTML-Dokument zur Verbesserung der SEO. Die Felder werden angezeigt, wenn das Plugin aktiviert und gespeichert wurde. Weitere Informationen finden Sie auf W3.org.

### System – Sprachfilter

![Formular für den System-Sprachfilter](../../../en/images/plugins/plugin-group-system/09-language-filter.png)

- **Sprachauswahl für neue Besucher** Legt fest, ob die Standardsprache der Website ausgewählt oder die Browsereinstellungen automatisch erkannt werden sollen.
- **Automatischer Sprachwechsel** Diese Option ändert automatisch die im Frontend verwendete Inhaltssprache, wenn die Sprache der Website durch einen Benutzer geändert wird.
- **Zuordnungen** Ermöglicht die Zuordnung von Beiträgen beim Wechsel von einer Sprache zu einer anderen.
- **Alternative Meta-Tags hinzufügen** Fügt alternative Meta-Tags für Menüeinträge hinzu, denen Menüeinträge in anderen Sprachen zugeordnet sind.
- **x-default-Meta-Tag hinzufügen** Fügt ein x-default-Meta-Tag hinzu, um die SEO zu verbessern.
- **x-default-Sprache** Wählen Sie Ihre x-default-Sprache.
- **Sprachcode aus URL entfernen** Legt fest, ob der definierte URL-Sprachcode (z. B. your_domain_name/en) der Inhaltssprache entfernt werden soll, die der Standardsprache der Website entspricht, wenn SEF-URLs auf *Ja* gesetzt sind.
- **Cookie-Lebensdauer** Sprach-Cookies können so eingestellt werden, dass sie am Ende der *Sitzung* oder nach einem *Jahr* ablaufen.

### System – Protokollrotation

![Formular für die System-Protokollrotation](../../../en/images/plugins/plugin-group-system/10-log-rotation.png)

- **Protokollrotation (in Tagen)** Wie häufig sollen die Protokolle rotiert werden?
- **Maximale Anzahl von Protokollen** Die maximale Anzahl alter Protokolle, die aufbewahrt werden sollen.

### System – Abmelden

Das Plugin für die Systemabmeldung ermöglicht es Joomla, den Benutzer auf die Startseite umzuleiten, wenn er sich abmelden möchte, während er sich auf einer geschützten Zugriffsseite befindet.

### System – Seitencache

Dieses Plugin aktiviert das Seiten-Caching. Durch das Seiten-Caching kann der Webserver Schnappschüsse von Seiten speichern und bei der Bereitstellung von Webseiten verwenden. Dies verbessert die Leistung Ihrer Website und verringert die Arbeitslast des Servers. Dieses Plugin bietet folgende Optionen:

![Formular für den System-Seitencache](../../../en/images/plugins/plugin-group-system/11-page-cache.png)

- **Browser-Caching verwenden** Legt fest, ob der Mechanismus zum Speichern eines Seiten-Caches im lokalen Browser verwendet werden soll. Standard ist *Nein*.
- **Menüeinträge ausschließen** Wählen Sie die Menüeinträge aus, die vom Caching ausgeschlossen werden sollen.

### System – Zustimmung zum Datenschutz

Dieses Plugin ermöglicht es, die Zustimmung Ihrer Benutzer zur Datenschutzrichtlinie der Website einzuholen und den Ablauf der Zustimmung zu verwalten.

![Formular für die System-Zustimmung zum Datenschutz](../../../en/images/plugins/plugin-group-system/12-privacy-consent.png)

- **Kurze Datenschutzrichtlinie** Ermöglicht Ihnen, eine Zusammenfassung Ihrer Datenschutzrichtlinie einzugeben oder die vorhandene beizubehalten.
- **Datenschutztyp** Wählen Sie zwischen Beitrag und Menüeintrag. Je nach Auswahl wird eines der beiden folgenden Felder angezeigt.
- **Datenschutzbeitrag** Wählen oder erstellen Sie einen Beitrag für Ihre Datenschutzrichtlinie, auf den im Formular des Benutzers verlinkt wird.
- **Datenschutz-Menüeintrag** Wählen oder erstellen Sie einen Menüeintrag, der mit einem Beitrag verknüpft ist, der Ihre Datenschutzrichtlinie enthält.
    - *Hinweis:* Gehen Sie bei mehrsprachigen Websites besonders sorgfältig vor. Stellen Sie am besten sicher, dass der Beitrag oder Menüeintrag in allen Sprachen als Zuordnung vorhanden ist.
- **Weiterleitungshinweis** Die Nachricht, die bei der Weiterleitung angezeigt wird. Geben Sie Ihre eigene Nachricht ein oder behalten Sie die vorhandene bei.

![Ablauf-Registerkarte des Formulars für die System-Zustimmung zum Datenschutz](../../../en/images/plugins/plugin-group-system/13-consent-expiration.png)

- **Aktivieren** (Ja/Nein) Der Ablauf ist standardmäßig deaktiviert. Aktivieren Sie ihn, wenn Sie die Gültigkeit von Datenschutzzustimmungen überprüfen möchten.
- **Regelmäßige Prüfung (Tage)** (0 bis 120 Tage) Standardmäßig 30 Tage. Wenn der Ablauf aktiviert ist, legen Sie die Anzahl der Tage fest, nach denen die Prüfung durchgeführt werden soll.
- **Ablauf** (180 bis 720 Tage) Standardmäßig 360 Tage. Wenn der Ablauf aktiviert ist, legen Sie die Anzahl der Tage fest, nach denen die Datenschutzzustimmung abläuft.
- **Erinnern** (0 bis 120 Tage) Standardmäßig 30 Tage. Wenn der Ablauf aktiviert ist, legen Sie die Anzahl der Tage fest, vor denen eine Erinnerung vor dem Ablauf der Datenschutzzustimmung gesendet werden soll.

### System – Weiterleitung

![Formular für die System-Weiterleitung](../../../en/images/plugins/plugin-group-system/14-redirect.png)

- **URLs sammeln** Diese Option steuert das Sammeln von URLs. Dies ist nützlich, um eine unnötige Belastung der Datenbank zu vermeiden.
- **Domainnamen in abgelaufenen URLs einschließen** Speichert die abgelaufene URL als absolute URL (Domain einschließen) oder als relative URL (Domain ausschließen).
- **URLs ausschließen** Legen Sie reguläre Ausdrücke oder Begriffe fest, die beim Speichern ausgeschlossen werden sollen.

### System – Angemeldet bleiben

Dieses Plugin stellt die Funktion *Angemeldet bleiben* bereit. Dadurch kann sich die Website Ihren Benutzernamen und Ihr Passwort merken, sodass Sie bei Ihrer Rückkehr zur Website automatisch angemeldet werden können. Dieses Plugin verfügt über keine Optionen.

### System – SEF

Dieses Plugin fügt Links im Dokument SEF-Unterstützung hinzu. Es arbeitet direkt mit dem HTML und benötigt kein spezielles Tag. Es bietet folgende Optionen:

![SEF-Formular des Systems](../../../en/images/plugins/plugin-group-system/15-sef.png)

- **Website-Domain** Wenn Ihre Website über mehr als eine Domain erreichbar ist, geben Sie hier die bevorzugte (manchmal als kanonisch bezeichnete) Domain ein. Hinweis: https://example.com und https://www.example.com sind unterschiedliche Domains.

### System – Sitzungsdatenbereinigung

![Formular zur Bereinigung von Sitzungsdaten](../../../en/images/plugins/plugin-group-system/16-session-data-purge.png)

- **Bereinigung von Sitzungsdaten aktivieren** Wenn diese Option aktiviert ist, versucht dieses Plugin, abgelaufene Daten entsprechend der anhand der Wahrscheinlichkeit und des Teilers berechneten Häufigkeit zu bereinigen.
- **Bereinigung von Sitzungsmetadaten aktivieren** Wenn diese Option aktiviert ist, bereinigt dieses Plugin optionale Sitzungsmetadaten aus der Datenbank. Beachten Sie, dass dieser Vorgang nicht ausgeführt wird, wenn der Datenbank-Handler verwendet wird, da diese Daten im Rahmen der Bereinigung der Sitzungsdaten gelöscht werden.
- **Wahrscheinlichkeit** In Kombination mit dem Feld „Teiler“ werden diese beiden Felder verwendet, um die Häufigkeit zu bestimmen, mit der die Bereinigung der Sitzungsdaten bei einer Anfrage ausgelöst wird.
- **Teiler** In Kombination mit dem Feld „Wahrscheinlichkeit“ werden diese beiden Felder verwendet, um die Häufigkeit zu bestimmen, mit der die Bereinigung der Sitzungsdaten bei einer Anfrage ausgelöst wird. Die Wahrscheinlichkeit wird anhand von Wahrscheinlichkeit/Teiler berechnet. 1/100 bedeutet beispielsweise, dass bei jeder Anfrage eine Wahrscheinlichkeit von 1 % besteht, dass der Vorgang ausgeführt wird.

### System – Zur Navigation springen

Das Plugin erstellt ein Dropdown-Menü mit Links zu den wichtigen Bereichen einer bestimmten Webseite. Dadurch können Tastatur- und Screenreader-Benutzer schneller zur gewünschten Stelle springen, indem sie diese aus der Liste der Optionen auswählen.

![Formular „Zur Navigation springen“ des Systems](../../../en/images/plugins/plugin-group-system/17-skip-to-navigation.png)

### System – Protokoll der Benutzeraktionen

![Formular für das Protokoll der Benutzeraktionen des Systems](../../../en/images/plugins/plugin-group-system/18-user-actions-log.png)

- **Protokolle löschen nach** Geben Sie an, wie viele Tage Protokolle aufbewahrt werden sollen, bevor sie gelöscht werden. Geben Sie 0 ein, wenn Sie die Protokolle nicht löschen möchten.

### System – Benutzerprotokoll

![Formular für das Benutzerprotokoll des Systems](../../../en/images/plugins/plugin-group-system/19-user-log.png)

- **Benutzernamen protokollieren** Mit dieser Option wird der verwendete Benutzername protokolliert, wenn eine Authentifizierung fehlschlägt.

*Übersetzt von openai.com*