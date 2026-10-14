<!--
{
    "source": "https://docs.joomla.org/Chunk4x:Extensions_Plugin_Manager_Edit_User_Group",
    "title": "Benutzergruppe",
    "description": " ",
    "author": ""
}
-->

## Gruppenbeschreibung

### Benutzer – Kontaktersteller

![Formular zum Erstellen eines Benutzerkontakts](../../../en/images/plugins/plugin-group-user/01-contact-creator.png)

- **Automatische Webseite** Eine formatierte Zeichenfolge zum automatischen Erstellen der Webseite eines Kontakts. [name] wird durch den Namen, [username] durch den Benutzernamen, [userid] durch die Benutzer-ID und [email] durch die E-Mail-Adresse ersetzt.
- **Kategorie** Kategorie, der Kontakte standardmäßig zugewiesen werden.
- **Kontakt automatisch veröffentlichen** Optional kann der automatisch erstellte Kontakt als veröffentlicht festgelegt und für Websitebesucher sichtbar gemacht werden.

### Benutzer – Joomla-API-Token

Ermöglicht die Verwaltung von Sicherheitstoken, die zur Authentifizierung bei der Joomla-API-Anwendung (Zugriff auf entfernte Websites) verwendet werden. Diese Token sind ausschließlich persönlich. Sie können Ihr eigenes Token anzeigen, aber die Token anderer Benutzer nur deaktivieren oder zurücksetzen.

![Formular für Joomla-API-Token des Benutzers](../../../en/images/plugins/plugin-group-user/02-joomla-api-token.png)

- **Erlaubte Benutzergruppen** Wählen Sie eine oder mehrere Gruppen aus, um einer Gruppe die Authentifizierung bei der Joomla-API-Anwendung mithilfe von Joomla-Token zu erlauben.

### Benutzer – Joomla!

![Joomla-Formular des Benutzers](../../../en/images/plugins/plugin-group-user/03-joomla.png)

- **Benutzer automatisch erstellen** Gibt an, ob registrierte Joomla!-Benutzer nach Möglichkeit automatisch erstellt werden. Der Standardwert ist *Ja*.
- **Benachrichtigungs-E-Mail an den Benutzer** Wenn ein Administrator ein Benutzerkonto erstellt, wird hiermit festgelegt, ob eine E-Mail mit dem Benutzernamen und Passwort an den Benutzer gesendet wird.
- **Abmeldung für alle Sitzungen erzwingen?** Auf „Nein“ setzen, um dies zu deaktivieren.

### Benutzer – Profil

Dieses Plugin fügt einer Website die Möglichkeit für Benutzerprofile hinzu. Websitebenutzer können Profilfelder ausfüllen, die im Optionsbereich dieses Plugins aktiviert wurden. Es ermöglicht die Steuerung, welche Profilfelder im Formular zur Registrierung neuer Benutzer und/oder auf dem bearbeitbaren Profilbildschirm jedes Benutzers angezeigt werden. Um festzulegen, welche Felder im Formular zur Registrierung neuer Benutzer angezeigt werden, legen Sie die Feldoptionen im Abschnitt „Bei der Registrierung erforderliche Benutzerprofilinformationen“ fest. Für Profilfelder, die im Profilbildschirm des Benutzers angezeigt werden und nach der Anmeldung bearbeitbar sind, legen Sie die Feldoption im Optionsbereich „Erforderliche Benutzerprofilinformationen“ fest. Für jedes Feld stehen die folgenden Optionen zur Verfügung:

- **Erforderlich** Das Feld ist in Benutzerprofilen sichtbar und muss von den Benutzern ausgefüllt werden.
- **Optional** Das Feld ist in Benutzerprofilen sichtbar, aber optional und muss von den Benutzern nicht ausgefüllt werden.
- **Deaktiviert** Das Feld ist deaktiviert und in Benutzerprofilen nicht sichtbar.

![Benutzerprofilformular](../../../en/images/plugins/plugin-group-user/04-profile.png)

- **Alle Felder** Die drei Optionen sind verfügbar, mit Ausnahme des Feldes für die Nutzungsbedingungen, bei dem zwischen *Erforderlich* und *Deaktiviert* gewählt werden kann.

### Benutzer – Nutzungsbedingungen

Dieses Plugin ermöglicht die Erfassung der Zustimmung der Benutzer zu den Nutzungsbedingungen der Website.

![Formular für die Nutzungsbedingungen des Benutzers](../../../en/images/plugins/plugin-group-user/05-terms-and-conditions.png)

- **Kurze Nutzungsbedingungen** Ermöglicht die Eingabe einer Zusammenfassung der Nutzungsbedingungen oder die Verwendung der Standardsprache.
- **Beitrag zu den Nutzungsbedingungen** Wählen oder erstellen Sie einen Beitrag zu den Nutzungsbedingungen, auf den im Formular des Benutzers verlinkt werden soll.
*Übersetzt von openai.com*