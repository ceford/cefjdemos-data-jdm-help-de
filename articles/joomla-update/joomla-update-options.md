<!--
{
    "source": "https://docs.joomla.org/Help4.x:Joomla_Update:_Options",
    "title": "Joomla-Aktualisierung: Optionen",
    "description": " ",
    "author": ""
}
-->

## Beschreibung

Die Seite „Joomla-Aktualisierung: Optionen“ wird verwendet, um Parameter zur Steuerung des 
Joomla-Kernaktualisierungsprozesses festzulegen.

### Allgemeine Elemente

Einige Aspekte dieser Seite werden in separaten Hilfe-Beiträgen behandelt:

* [Symbolleisten](jdocmanual?article=help/common-elements/toolbars)

## Zugriff

- Im Administrationsmenü **System → Aktualisierungsübersicht → Joomla** auswählen. Dann ...
  - In der Symbolleiste die Schaltfläche **Optionen** auswählen.

## Screenshot

![Joomla-Aktualisierung Optionen Aktualisierungsquelle](../../../de/images/joomla-update/joomla-update-options/01-update-source.png)

## Formularfelder

### Registerkarte „Aktualisierungsquelle“

- **Aktualisierungskanal**
  - **Standard** Diese Einstellung bewirkt, dass Joomla eine Benachrichtigung anzeigt, wenn eine neue Neben- oder Patch-Version für die aktuelle Hauptversion verfügbar ist. 
  - **Joomla Next** Diese Einstellung bewirkt, dass Joomla eine Benachrichtigung anzeigt, wenn eine neue stabile Hauptversion verfügbar ist und alle vorhandenen Nebenversionen und Erweiterungen aktuell sind.
  - **Benutzerdefinierte URL** Für Joomla-Entwickler. Weitere Felder werden angezeigt.
- **Mindeststabilität** Die Mindeststabilität der Erweiterungsaktualisierungen, die angezeigt werden sollen. Development ist die am wenigsten stabile Stufe, Stable entspricht Produktionsqualität. Wenn eine Erweiterung keine Stufe angibt, wird sie als Stable angenommen.
  - **Development** Für Websites von Joomla-Entwicklern.
  - **Alpha** Für Alpha-Test-Websites.
  - **Beta** Für Beta-Test-Websites.
  - **Release Candidate** Für Release-Candidate-Websites.
  - **Stable** Für Produktions-Websites.
- **Benutzerdefinierte URL** Wenn im Aktualisierungskanal eine benutzerdefinierte URL ausgewählt wurde, wird hier ein Feld zur Eingabe der URL angezeigt.
- **Kontrollkästchen für potenziell inkompatible Erweiterungen** Zeigt die Auswahl im Vorab-Aktualisierungscheck an, wenn eine der auf der Website installierten Erweiterungen potenziell inkompatibel mit der Joomla-Version ist, auf die aktualisiert wird. 
  *Hinweis:* Das Kontrollkästchen wird angezeigt, wenn auf eine neue Joomla-Versionsfamilie (Neben- oder Hauptversion) aktualisiert wird.
- **Kontrollkästchen „Sicherung bestätigen“** Zeigt das Kontrollkästchen an, um zu bestätigen, dass eine Sicherung erstellt wurde und die Aktualisierung bereit ist, bevor sie tatsächlich angewendet wird. 

### Registerkarte „Automatische Aktualisierungen“

*Automatische Aktualisierungen sind ab Joomla 5.4 für Websites verfügbar, die öffentlich im Internet erreichbar sind. Wenn sich die Website hinter einer Firewall befindet oder nicht öffentlich erreichbar ist, beispielsweise in einer lokalen Testumgebung, muss die Aktualisierung manuell durchgeführt werden.*

![Joomla-Aktualisierung Optionen Aktualisierungsquelle](../../../de/images/joomla-update/joomla-update-options/02-automated-updates.png)

- **Automatische Aktualisierung** Bei der Einstellung *Ja* wird die Website automatisch auf die neueste Neben- oder Patch-Version (einschließlich Sicherheits-Patches) aktualisiert, sobald diese verfügbar ist. Hauptversionen sind nicht enthalten.
- **Aktualisierungstoken** Dies ist ein Token, das diese Website identifiziert. Es wird vom entfernten Joomla-Aktualisierungsserver erstellt und kann vom Benutzer nicht geändert werden.
- **Zuletzt geprüft** Das Datum, an dem die Website zuletzt den Aktualisierungsserver kontaktiert hat.
- **E-Mail an Benutzergruppen senden** Alle Benutzer in den ausgewählten Gruppen erhalten E-Mails über erfolgreiche oder fehlgeschlagene automatische Aktualisierungen. Wenn keine Benutzer gefunden werden, werden die E-Mails an alle Super-Benutzer gesendet. Die Empfänger müssen die Option „System-E-Mails empfangen“ aktiviert haben.

Weitere Informationen finden Sie über die Schaltfläche *Inline-Hilfe umschalten*.

*Übersetzt von openai.com*