<!--
{
    "source": "https://docs.joomla.org/Chunk4x:Extensions_Plugin_Manager_Edit_Authentication_Group",
    "title": "Authentifizierungsgruppe",
    "description": " ",
    "author": ""
}
-->

## Gruppenbeschreibung

Die Plugins in dieser Gruppe werden für die standardmäßige Benutzeranmeldung an den Site- oder Administrator-Oberflächen verwendet. Standardmäßig wird die Joomla-Authentifizierung verwendet. Die Methode *Cookie* wird nur für die Site-Anmeldung in Verbindung mit der Funktion *Angemeldet bleiben* verwendet. Das Cookie wird nach der ersten Anmeldung mit einer der anderen Methoden gesetzt.

## Authentifizierung – Cookie

![Cookie-Authentifizierungs-Plugin](../../../en/images/plugins/plugin-group-authentication/01-authentication-cookie-plugin-tab.png)

- **Cookie-Lebensdauer** Die Anzahl der Tage, bis das Authentifizierungs-Cookie abläuft. Andere Faktoren können dazu führen, dass es früher abläuft. Längere Zeiträume sind weniger sicher.
- **Schlüssellänge** Die Länge des Schlüssels, der zur Verschlüsselung des Cookies verwendet wird. Längere Schlüssel sind sicherer, verlangsamen jedoch die Leistung.

## Authentifizierung – Joomla

Dieses Plugin verarbeitet die standardmäßige Benutzerauthentifizierung in Joomla. Es verfügt über keine Optionen.

## Authentifizierung – LDAP

Dieses Plugin verarbeitet die Benutzerauthentifizierung gegenüber einem LDAP-Server.

![LDAP-Authentifizierungs-Plugin](../../../en/images/plugins/plugin-group-authentication/02-authentication-ldap-plugin-tab.png)

- **Host** Die Host-URL. Beispiel: `openldap.mycompany.org`.
- **Port** Die Portnummer. Der Standardwert ist 389.
- **LDAP V3** Gibt an, ob dieser Host LDAP Version 3 verwendet. Der Standardwert ist LDAP v2.
- **TLS aushandeln** Gibt an, ob die TLS-Verschlüsselung mit diesem Host verwendet werden soll. Bei der Einstellung *Ja* muss der gesamte Datenverkehr zu diesem Server und von diesem Server verschlüsselt werden.
- **Verweise verfolgen** Gibt an, ob das LDAP_OPT_REFERRALS-Flag auf Ja oder Nein gesetzt werden soll. Bei Windows-2003-Hosts muss dies auf Nein gesetzt werden.
- **Autorisierungsmethode** *Direkt als Benutzer binden* oder *Binden und suchen*.
- **Basis-DN** Der Basis-DN Ihres LDAP-Servers.
- **Suchzeichenfolge** Eine Abfragezeichenfolge, die zur Suche nach einem bestimmten Benutzer verwendet wird. Das Schlüsselwort `[search]` wird durch den vom Benutzer eingegebenen Anmeldenamen ersetzt. Beispiel: `uid=[search]`. Es können mehrere Suchzeichenfolgen eingegeben werden. Trennen Sie diese jeweils durch ein Semikolon `;`. Dies wird nur bei der Suche verwendet.
- **DN des Benutzers** Das Schlüsselwort `[username]` wird dynamisch durch den vom Benutzer eingegebenen Benutzernamen ersetzt. Eine Beispielzeichenfolge ist: `uid=[username], dc=[my-domain], dc=[com]`. Es können mehrere Zeichenfolgen eingegeben werden. Trennen Sie diese jeweils durch ein Semikolon `;`. Dies wird nur verwendet, wenn die oben genannte Autorisierungsmethode auf *Direkt als Benutzer binden* eingestellt ist.
- **Verbindungsbenutzername und Verbindungspasswort** Diese legen die Verbindungsparameter für die DN-Suchphase fest. Für eine anonyme Suche lassen Sie beide Felder leer. Für eine administrative Verbindung ist der *Verbindungsbenutzername* der Benutzername eines Administratorkontos (zum Beispiel *Administrator*). In diesem Fall ist das *Verbindungspasswort* das tatsächliche Passwort dieses Administratorkontos.
- **Zuordnung: Vollständiger Name** Das LDAP-Attribut, das den vollständigen Namen des Benutzers enthält.
- **Zuordnung: E-Mail** Das LDAP-Attribut, das die E-Mail-Adresse des Benutzers enthält.
- **Zuordnung: Benutzer-ID** Das LDAP-Attribut, das die Anmelde-ID des Benutzers enthält. Für Active Directory ist dies `sAMAccountName`.
- **Debug** Aktiviert das Debugging fest auf Stufe 7.

*Übersetzt von openai.com*