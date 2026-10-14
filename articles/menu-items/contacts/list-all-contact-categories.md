<!--
{
  "source": "https://docs.joomla.org/Help4.x:Menu_Item:_List_All_Contact_Categories",
  "title": "Alle Kontaktkategorien auflisten",
  "description": "", 
  "author": ""
}
-->

## Beschreibung

Der Menüpunkt-Typ **Alle Kategorien in einem Kontaktkategorie-Baum auflisten** wird verwendet, um eine Liste von Kontaktkategorien innerhalb einer Kategorie anzuzeigen.

### Allgemeine Elemente

Einige Aspekte dieser Seite werden in separaten Hilfe-Artikeln behandelt:

* [Symbolleisten](jdocmanual?article=help/common-elements/toolbars).
* [Der Details-Tab](jdocmanual?article=help/menu-items-common/menu-item-details).
* [Der Kategorie-Tab](jdocmanual?article=help/menu-items-common/menu-item-category).
* [Der Integration-Tab](jdocmanual?article=help/menu-items-common/menu-item-integration).
* [Der Linktyp-Tab](jdocmanual?article=help/menu-items-common/menu-item-link-type).
* [Der Seitendarstellungs-Tab](jdocmanual?article=help/menu-items-common/menu-item-page-display).
* [Der Metadaten-Tab](jdocmanual?article=help/menu-items-common/menu-item-metadata).
* [Der Verknüpfungs-Tab](jdocmanual?article=help/common-elements/edit-associations).
* [Der Modulzuweisungs-Tab](jdocmanual?article=help/menu-items-common/menu-item-module-assignment).

## So greifen Sie darauf zu

Um einen neuen Menüpunkt **Alle Kontaktkategorien auflisten** zu erstellen:

- Wählen Sie **Menüs → \[Name des Menüs\]** aus dem Administrator-Menü (zum Beispiel **Menüs → Hauptmenü**).
- Wählen Sie die Schaltfläche **Neu** in der Symbolleiste.
- Wählen Sie die Schaltfläche Menüpunkt-Typ **Auswählen**. Dann...
  - Wählen Sie im Modal-Dialog den Punkt **Kontakte**, um eine Liste zu öffnen, und dann den Menüpunkt **Alle Kontaktkategorien auflisten**.

Um einen bestehenden Menüpunkt **Alle Kontaktkategorien auflisten** zu bearbeiten:

- Wählen Sie den Titel in der Liste *Menüs: Einträge*.

## Screenshot

![Menüpunkt Kontakte: Alle Kategorien-Baum Details-Tab](../../../../de/images/menu-items/contacts/list-all-contact-categories/01-details-tab.png)

## Formularfelder

### Kategorien-Tab

Die Optionen für Kategorien steuern, wie die Kategorieninformationen im Layout angezeigt werden. Folgende Optionen können angepasst werden:

![Menüpunkt Kontakte: Alle Kategorien-Baum Kategorien-Tab](../../../../de/images/menu-items/contacts/list-all-contact-categories/02-categories-tab.png)

- **Beschreibung der obersten Kategorie** Zeigt oder verbirgt die Beschreibung der obersten Kategorie oder überschreibt diese optional mit dem Text aus dem Beschreibungsfeld des Menüpunkts. Wenn "Root" als oberste Kategorie verwendet wird, muss das Beschreibungsfeld ausgefüllt sein.
- **Alternative Beschreibung** Wenn Sie hier Text eingeben, wird die Beschreibung der obersten Kategorie überschrieben, falls vorhanden.
- **Unterkategorien-Ebenen** Anzahl der anzuzeigenden Unterkategorien-Ebenen.
- **Leere Kategorien** Zeigt oder verbirgt leere Kategorien. Eine Kategorie ist nur dann leer, wenn sie keine Kontakte oder Unterkategorien enthält.
- **Unterkategorien-Beschreibungen** Zeigt oder verbirgt die Beschreibungen der Unterkategorien.
- **Anzahl der Kontakte in der Kategorie** Zeigt oder verbirgt die Anzahl der Kontakte in einer Kategorie.

### Kontaktanzeige-Optionen-Tab

Die Kontaktanzeige-Optionen steuern das Erscheinungsbild des Listenlayouts.

![Menüpunkt Kontakte: Alle Kategorien-Baum Kontaktanzeige-Optionen-Tab](../../../../de/images/menu-items/contacts/list-all-contact-categories/03-contact-display-options.png)

- **Kontakts-Kategorie** Zeigt oder verbirgt die Anzeige der Kontakts-Kategorie.
    - *Global verwenden* Verwendet den Standardwert aus den Kontakteinstellungen.
    - *Ausblenden* Zeigt den Kategorienamen der Kontakte nicht an.
    - *Anzeigen ohne Link* Zeigt den Kategorienamen der Kontakte als nur mit Text formatierte Überschrift an.
    - *Anzeigen mit Link* Zeigt den Kategorienamen der Kontakte als mit Text formatierte und verlinkte Überschrift an.
- **Kontaktauswahlliste** Ermöglicht es dem Benutzer, eine Dropdown-Liste aller Kontakte in einer Kontaktkategorie zu verwenden.
- **Name** Zeigt den *Namen* des Kontakts an.
- **Tags** Zeigt die *Tags* des Kontakts an.
- **Kontaktinformationen** Wenn auf Anzeigen gesetzt, sind folgende Felder verfügbar:
  - **Position des Kontakts** Zeigt oder verbirgt die *Position des Kontakts*.
  - **E-Mail** Zeigt oder verbirgt die *E-Mail-Adresse* des Kontakts.
  - **Straßenadresse** Zeigt oder verbirgt die *Straßenadresse* des Kontakts.
  - **Stadt oder Vorort** Zeigt oder verbirgt die *Stadt oder den Vorort* des Kontakts.
  - **Bundesland oder Landkreis** Zeigt oder verbirgt das *Bundesland oder den Landkreis* des Kontakts.
  - **Postleitzahl** Zeigt oder verbirgt die *Postleitzahl* des Kontakts.
  - **Land** Zeigt oder verbirgt das *Land* des Kontakts.
  - **Telefon** Zeigt oder verbirgt das *Telefon* des Kontakts.
  - **Mobiltelefon** Zeigt oder verbirgt das *Mobiltelefon* des Kontakts.
  - **Fax** Zeigt oder verbirgt das *Fax* des Kontakts.
  - **Webseite** Zeigt oder verbirgt die *Webseite* des Kontakts.
  - **Bild** Zeigt oder verbirgt das *Bild* des Kontakts.
- **vCard** Zeigt oder verbirgt die *vCard* des Kontakts.
- **Sonstige Informationen** Zeigt oder verbirgt die *sonstigen Informationen* des Kontakts.
- **Benutzerartikel** Zeigt oder verbirgt die *Artikel* des Kontakts.
- **\# Artikel anzeigen** Gibt die Anzahl der anzuzeigenden Artikel des Kontakts an.
- **Kontaktlinks** Zeigt oder verbirgt die *zusätzlichen Links* des Kontakts. Diese könnten Links zu Social-Media-Konten wie Twitter, Facebook, Skype usw. sein.
- **Link \<Buchstabe\> Bezeichnung** Bezeichnungen (A bis E) zum Überschreiben der angezeigten Link-Bezeichnungen.

### E-Mail-Optionen-Tab

![Menüpunkt Kontakte: Alle Kategorien-Baum E-Mail-Optionen-Tab](../../../../de/images/menu-items/contacts/list-all-contact-categories/04-mail-options-tab.png)

- **Kontaktformular** Zeigt oder verbirgt das *Kontaktformular* des Kontakts.
- **Kopie an Ab

sender senden** Zeigt oder verbirgt ein Kontrollkästchen, um dem Absender zu ermöglichen, sich eine Kopie der E-Mail zu senden.
- **Sitzungsprüfung** Prüft auf das Vorhandensein eines Sitzungscookies. Benutzer ohne aktivierte Cookies können keine E-Mails senden.
- **Benutzerdefinierte Antwort** Aktiviert oder deaktiviert eine benutzerdefinierte Antwortnachricht an den Absender des Kontaktformulars.
- **Kontakt-Weiterleitung** Geben Sie eine alternative URL ein, um den Absender nach dem Versand der E-Mail weiterzuleiten.
