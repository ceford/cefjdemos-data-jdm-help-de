<!--
{
    "source": "https://docs.joomla.org/Help5.x:Site_Modules:_Articles",
    "title": "Module: Beitr\u00e4ge",
    "description": " ",
    "author": ""
}
-->

## Beschreibung

Das Modul **Beiträge** zeigt eine Liste von Beiträgen an. Es ist als Ersatz für
fünf andere Beitragsmodule vorgesehen:

* [Module: Beiträge – Archiviert](jdocmanual?article=help/modules-site/site-modules-articles-archived).
* [Module: Beiträge – Kategorie](jdocmanual?article=help/modules-site/site-modules-articles-category).
* [Module: Beiträge – Neueste](jdocmanual?article=help/modules-site/site-modules-articles-latest).
* [Module: Beiträge – Meistgelesen](jdocmanual?article=help/modules-site/site-modules-articles-most-read).
* [Module: Beiträge – Newsflash](jdocmanual?article=help/modules-site/site-modules-articles-newsflash).

Die Optionen des Moduls **Beiträge** werden hauptsächlich über vier Registerkarten konfiguriert:

- Auf der Registerkarte *Filteroptionen* wird festgelegt, welche Beiträge angezeigt werden.
- Auf der Registerkarte *Anzeigeoptionen* wird festgelegt, wie die Beiträge im Modul angezeigt werden und welche Details enthalten sind.
- Auf der Registerkarte *Sortieroptionen* wird die Priorität der Beiträge konfiguriert.
- Auf der Registerkarte *Gruppierungsoptionen* wird die Priorität der Beiträge konfiguriert.

**Wichtig:** Das Modul wird nur angezeigt, wenn mindestens ein passender Beitrag vorhanden ist. Ist die Liste leer, wird das Modul nicht angezeigt.

### Allgemeine Elemente

Einige Elemente dieser Seite werden in separaten Hilfeartikeln behandelt:

* [Symbolleisten](jdocmanual?article=help/common-elements/toolbars).
* [Die Registerkarte „Module: Module“](jdocmanual?article=help/modules/modules-module-tab).
* [Die Registerkarte „Module: Menüzuweisung“](jdocmanual?article=help/modules/modules-menu-assignment-tab).
* [Die Registerkarte „Module: Erweitert“](jdocmanual?article=help/modules/modules-advanced-tab).
* [Die Registerkarte „Berechtigungen“](jdocmanual?article=help/common-elements/edit-permissions).

## Zugriff

- Wählen Sie im Administratormenü **Inhalt → Site-Module** oder **System → Verwaltung → Site-Module** aus, oder wählen Sie im Startseiten-Dashboard **Site-Bereich → Module** aus.
  Danach ...
  - So erstellen Sie ein neues Modul: Wählen Sie in der Symbolleiste der Liste *Module* die Schaltfläche **Neu** aus. Danach ...
     - Wählen Sie das Modul **Beiträge** aus.
  - So bearbeiten Sie ein vorhandenes Modul: Suchen Sie das Modul in der Liste der installierten Module und wählen Sie den Titellink in der Spalte **Titel** aus.

## Screenshot

![Formular des Beitragsmoduls – Registerkarte „Modul“](../../../de/images/modules-site/site-modules-articles/01-module-tab.png)

## Formularfelder

### Registerkarte „Modul“

#### Linkes Bedienfeld

- **Modus**
  - Im *Normalmodus* wird das Modul so konfiguriert, dass es eine statische Liste von Beiträgen anzeigt.
  - Im *Dynamischen Modus* wird das Modul so konfiguriert, dass es erkennt, ob eine Kategorieansicht verwendet wird, und die Liste der Beiträge dieser Kategorie entsprechend anzeigt. Wenn der dynamische Modus ausgewählt ist, sollte das Modul am besten so eingestellt werden, dass es auf allen Seiten angezeigt wird, da es dynamisch entscheidet, ob etwas angezeigt werden soll.
- **Anzuzeigende Beiträge** Die maximale Anzahl der anzuzeigenden Beiträge.
- **Typ der Kategoriefilterung** Legt fest, wie Beiträge anhand der im Feld *Kategorie* angegebenen Kategorien gefiltert werden.
  - *Einschließen* Es werden nur Beiträge mit den angegebenen Kategorien angezeigt.
  - *Ausschließen* Beiträge mit den angegebenen Kategorien werden ausgeschlossen.
- **Kategorie** Zeigt Beiträge mit den ausgewählten Kategorien an oder schließt diese aus. Dies funktioniert zusätzlich zu anderen Filterparametern.
- **Beiträge aus Unterkategorien** Nur sichtbar, wenn der Parameter *Beiträge ausschließen oder einschließen* auf *Einschließen* gesetzt ist. Schließt Beiträge aus Kategorien ein oder aus, die Unterkategorien der im Feld *Kategorie* angegebenen Kategorien sind.
- **Kategorietiefe** Nur sichtbar, wenn der Parameter *Beiträge aus Unterkategorien* auf *Einschließen* gesetzt ist. Legt fest, wie viele Ebenen von Unterkategorien verwendet werden.
- **Beiträge ausschließen oder einschließen** Schließt bestimmte Beiträge ein oder aus.
- **Einzuschließende Beiträge** Nur sichtbar, wenn der Parameter *Beiträge ausschließen oder einschließen* auf *Einschließen* gesetzt ist. Wenn das Feld leer ist, werden alle Beiträge eingeschlossen – andernfalls werden nur die ausgewählten Beiträge eingeschlossen.
- **Aktuellen Beitrag ausschließen** Nur sichtbar, wenn der Parameter *Beiträge ausschließen oder einschließen* auf *Ausschließen* gesetzt ist. Schließt den aktuellen Beitrag ein oder aus.
- **Auszuschließende Beiträge** Nur sichtbar, wenn der Parameter *Beiträge ausschließen oder einschließen* auf *Ausschließen* gesetzt ist. Legt fest, welche Beiträge aus der Liste ausgeschlossen werden.

### Tab „Anzeigeoptionen“

![Formular-Tab des Beitragsmoduls](../../../de/images/modules-site/site-modules-articles/02-display-options-tab.png)

- **Nur Titel (Listen)** (*Ja/Nein*). Wenn *Ja*, besteht die Liste der Beiträge nur aus den mit dem Beitrag verknüpften Beitragstiteln. Alle anderen Optionen werden ausgeblendet.
- **Layout**
  - *Vertikal* Beiträge werden in einer einzigen vertikalen Spalte angezeigt.
  - *Horizontal* Beiträge werden abhängig von der Modulbreite in maximal 1–4 vertikalen Spalten angezeigt; die Modulbreite wird durch die Modulposition, das Seitenlayout, das Template, die Bildschirmbreite, die Anzeigebreite des Browsers und andere Faktoren bestimmt.
- **Max. Anzahl der Spalten** Diese Option wird nur angezeigt, wenn das Layout auf „Horizontal“ gesetzt ist. Sie gibt die maximale Anzahl der Spalten in einem horizontalen Layout an (*2–4*).
- **Beitragstitel** Blendet den Beitragstitel ein oder aus.
- **Überschriftenebene** Diese Option wird nur angezeigt, wenn *Beitragstitel* auf *Anzeigen* gesetzt ist. Sie gibt die HTML-Überschriftenebene des Beitragstitels an (*h1–h5, keine*).
- **Titel verlinken** Diese Option wird nur angezeigt, wenn *Beitragstitel* auf *Anzeigen* gesetzt ist.
  - *Ja* Der Titel ist ein Hyperlink zum Beitrag.
  - *Nein* Der Titel ist kein Hyperlink zum Beitrag.
- **Autor** Blendet den Autor des Beitrags ein oder aus.
- **Kategorie** Blendet die Kategorie des Beitrags ein oder aus.
- **Kategorielink** Wird nur angezeigt, wenn *Kategorie* angezeigt wird.
  - *Anzeigen* Verlinkt den Kategorietitel mit der Kategorieseite.
  - *Ausblenden* Zeigt den Kategorietitel an, verlinkt ihn jedoch nicht.
- **Datum** Blendet das Datum des Beitrags ein oder aus.
- **Datumsfeld** Diese Option wird nur angezeigt, wenn *Datum* auf *Anzeigen* gesetzt ist. Sie gibt an, welches Beitragsdatum angezeigt wird: *Erstellungsdatum/Änderungsdatum/Startdatum der Veröffentlichung*.
- **Datumsformat** Diese Option wird nur angezeigt, wenn *Datum* auf *Anzeigen* gesetzt ist. Sie gibt das Datumsformat an, zum Beispiel Y-m-d H-i-s. Informationen zur Formatierung finden Sie im [PHP-Handbuch](https://www.php.net/manual/en/datetime.format.php).
- **Aufrufe** Blendet die Anzahl der Aufrufe des Beitrags ein oder aus.
- **Layout der Beitragsinformationen** Wird nur angezeigt, wenn eines der oben genannten Metadatenfelder (*Autor, Kategorie, Datum oder Aufrufe*) angezeigt wird. Gibt an, wie die Metadaten des Beitrags angezeigt werden:
  - *Mehrzeilig* Jeder Parameter wird in einer eigenen Zeile angezeigt.
  - *Einzeilig* Die Parameter werden in einer einzigen Zeile nebeneinander angezeigt, die abhängig von ihrer Größe und der Modulbreite umgebrochen werden kann.
- **Schlagwörter** Blendet die Schlagwörter eines Beitrags ein oder aus.
- **Plugin-Ereignisse auslösen** Auf *Ja* setzen, um zusätzliche Plugin-Ereignisse auszulösen und zusätzliche Inhalte wie benutzerdefinierte Felder oder Abstimmungsinformationen anzuzeigen.
- **Einleitungstext** Blendet den Einleitungstext des Beitrags ein oder aus. Die angezeigte Textmenge wird durch den Parameter *Begrenzung des Einleitungstexts (Zeichen)* gesteuert.
- **Begrenzung des Einleitungstexts (Zeichen)** Diese Option wird nur angezeigt, wenn *Einleitungstext* auf *Anzeigen* gesetzt ist. Sie gibt die Anzahl der angezeigten einleitenden Zeichen an. Bei einem Wert von 0 wird der Text des gesamten Beitrags angezeigt.
- **Beitragsbilder anzeigen** Diese Option wird nur angezeigt, wenn *Einleitungstext* auf *Anzeigen* und *Begrenzung des Einleitungstexts (Zeichen)* auf null gesetzt ist (wodurch der vollständige Beitragstext angezeigt wird). Bei Auswahl von *Anzeigen* werden die Bilder des Beitrags zusammen mit dem Text angezeigt.
- **Einleitungs-/Vollbild anzeigen** Zeigt das Einleitungsbild, das vollständige Bild oder kein Bild des Beitrags über dem Beitragstitel und den Beitragsdetails an.
- **Link „Weiterlesen“** Blendet einen Link „Weiterlesen“ unter den Beitragsdetails ein oder aus.
- **„Weiterlesen“ mit Titel** Diese Option wird nur angezeigt, wenn die Option *Weiterlesen* auf *Anzeigen* gesetzt ist. Sie fügt den Titel zum Link *Weiterlesen* hinzu.
- **Begrenzung „Weiterlesen“ (Zeichen)** Diese Option wird nur angezeigt, wenn die Option *„Weiterlesen“ mit Titel* auf *Anzeigen* gesetzt ist. Sie gibt die maximale Anzahl der Zeichen im Titel an, die im Link *Weiterlesen* angezeigt werden.

### Tab „Filteroptionen“

![Formulartab des Beitragsmoduls](../../../de/images/modules-site/site-modules-articles/03-filtering-options-tab.png)

- **Hervorgehobene Beiträge**
  - *Anzeigen* Ermöglicht das Anzeigen hervorgehobener Beiträge in der Liste.
  - *Ausblenden* Schließt hervorgehobene Beiträge aus der Liste aus.
  - *Nur* Zeigt nur hervorgehobene Beiträge in der Liste an.
- **Archivierte Beiträge** Gibt an, wie archivierte Beiträge in der Liste angezeigt werden.
  - *Keine* Schließt archivierte Beiträge aus der Liste aus.
  - *Nur* Zeigt nur archivierte Beiträge in der Liste an.
- **Tags** Wenn angegeben, wird die Liste auf Beiträge beschränkt, die mindestens einen der angegebenen Tags besitzen.
- **Filtertyp für Autoren** Filtert die Liste nach Autor.
  - *Einschließlich* Beschränkt die Liste auf Beiträge der angegebenen Autoren.
  - *Ausschließlich* Schließt Beiträge der angegebenen Autoren aus.
  - *Nur vom aktuellen Benutzer* Zeigt nur Beiträge an, die vom aktuellen Benutzer verfasst wurden.
- **Autoren** Liste der einzuschließenden oder auszuschließenden Autoren. 
- **Filtertyp für Autoren-Alias** Filtert die Liste nach Autoren-Alias.
  - *Einschließlich* Beschränkt die Liste auf Beiträge der angegebenen Autoren-Aliase.
  - *Ausschließlich* Schließt Beiträge der angegebenen Autoren-Aliase aus.
- **Autoren-Aliase** Liste der einzuschließenden oder auszuschließenden Autoren-Aliase. 
- **Datumsfilterung** Gibt an, wie Beiträge nach Datum gefiltert werden.
  - *Aus* Keine Datumsfilterung.
  - *Datumsbereich* Beschränkt die Liste auf Beiträge mit Daten innerhalb des angegebenen Datumsbereichs. 
  - *Relatives Datum* Beschränkt die Liste auf Beiträge, die innerhalb einer angegebenen Anzahl von Tagen ab dem aktuellen Datum liegen.
- **Feld für Datumsbereich** Diese Option wird nur angezeigt, wenn *Datumsfilterung* auf *Datumsbereich* oder *Relatives Datum* eingestellt ist. Gibt an, welches Beitragsdatum für die Datumsfilterung verwendet werden soll (*Erstellungsdatum/Änderungsdatum/Startdatum der Veröffentlichung*).
- **Start des Datumsbereichs** Diese Option wird nur angezeigt, wenn *Datumsfilterung* auf *Datumsbereich* eingestellt ist. Gibt das Startdatum und die Startzeit des Filters für den Datumsbereich an.
- **Bis Datum** Diese Option wird nur angezeigt, wenn *Datumsfilterung* auf *Datumsbereich* eingestellt ist. Gibt das Enddatum und die Endzeit des Filters für den Datumsbereich an.
- **Relatives Datum** Diese Option wird nur angezeigt, wenn *Datumsfilterung* auf *Relatives Datum* eingestellt ist. Gibt die Anzahl der Tage relativ zum aktuellen Datum an, die in die Beitragsliste aufgenommen werden sollen.

### Tab „Sortieroptionen“

![Formulartab des Beitragsmoduls](../../../de/images/modules-site/site-modules-articles/04-ordering-options-tab.png)

- **Beitragsfeld, nach dem sortiert werden soll**
  - *Beitragsreihenfolge* Die Reihenfolge, in der die Beiträge im Administrationsbereich unter *Inhalt > Beiträge* manuell angeordnet werden.
  - *Reihenfolge hervorgehobener Beiträge* Die Reihenfolge, in der hervorgehobene Beiträge im Administrationsbereich unter *Inhalt > Hervorgehobene Beiträge* angeordnet werden.
  - *Aufrufe* Sortierung nach der Anzahl der Seitenaufrufe (Aufrufe).
  - *Titel* Sortierung nach dem Beitragstitel.
  - *ID* Sortierung nach der Beitrags-ID-Nummer.
  - *Alias* Der Navigationsalias des Beitrags.
  - *Erstellungsdatum/Änderungsdatum/Startdatum der Veröffentlichung/Enddatum der Veröffentlichung* Sortierung nach dem Beitragsdatum.
  - *Zufällig* Zufällige Sortierung bei jedem Aufruf oder jeder Aktualisierung der Seite. *Sortierrichtung* wird ignoriert.

### Tab „Gruppierungsoptionen“

![Formulartab des Beitragsmoduls](../../../de/images/modules-site/site-modules-articles/05-grouping-options-tab.png)

Das *Feld für die Datumsgruppierung* und das *Anzeigeformat für Monat und Jahr* sind nur sichtbar, wenn eine datumsbezogene Gruppierung ausgewählt wurde.

- **Beitragsgruppierung**
  - *Keine* Keine Gruppierung.
  - *Jahr* Zeigt das Jahr als Überschrift an.
  - *Monat und Jahr* Zeigt Monat und Jahr als Überschrift an.
  - *Autor* Zeigt *Autoren-Alias* oder *Autor* als Überschrift an. 
  - *Kategorie* Kategorien werden als Überschriften angezeigt.
  - *Tags* Tags werden als Überschriften angezeigt. Beiträge mit mehreren Tags werden unter mehreren Überschriften angezeigt.
- **Feld für die Datumsgruppierung** Wird nur angezeigt, wenn *Jahr* oder *Monat und Jahr* ausgewählt ist. Das Beitragsdatum, nach dem gruppiert werden soll (*Erstellungsdatum/Änderungsdatum/Startdatum der Veröffentlichung*).
- **Anzeigeformat für Monat und Jahr** Wird nur angezeigt, wenn *Jahr* oder *Monat und Jahr* ausgewählt ist. Gibt an, wie die Überschrift für Monat und Jahr angezeigt werden soll. Informationen zur Formatierung finden Sie im [PHP-Handbuch](https://www.php.net/manual/en/datetime.format.php).
- **Gruppierungsrichtung** Gibt an, wie die Gruppenüberschriften sortiert werden sollen (*Aufsteigend/Absteigend*).

## Frontend-Screenshot

*Die Beispielbilder der Frontend-Website wurden mit dem Cassiopeia-Template erstellt.*

Beiträge-Modul in der rechten Seitenleiste, das nur Titel anzeigt.

![Screenshot der Website mit einem Modul, das nur Beitragstitel anzeigt](../../../en/images/modules-site/site-modules-articles/06-site-titles.png)

Beiträge-Modul in der rechten Seitenleiste, das Titel, Autor und Datum anzeigt.

![Screenshot der Website mit einem Modul, das Beitragstitel, Autor und Datum anzeigt](../../../en/images/modules-site/site-modules-articles/07-title-author-date.png)

Beiträge-Modul im oberen Hauptbereich, das Einleitungstext und Bild sowie eine Schaltfläche *Weiterlesen* anzeigt.

![Screenshot der Website mit einem Modul im oberen Bereich und der Schaltfläche „Weiterlesen“](../../../en/images/modules-site/site-modules-articles/08-top-text-image-readmore.png)

Beiträge-Modul im oberen Hauptbereich, das für ein horizontales Layout mit Einleitungstext und Bild sowie einer Schaltfläche *Weiterlesen* konfiguriert ist.

![Screenshot der Website mit einem Modul mit Einleitungstext, Bild und „Weiterlesen“](../../../en/images/modules-site/site-modules-articles/09-text-image-readmore.png)

## Konfigurationsbeispiele

Das Beiträge-Modul zeigt eine Liste von Beiträgen in verschiedenen Formaten und Layouts an. Es wurde mit dem Ziel entwickelt, ein einzelnes, hochgradig konfigurierbares Modul bereitzustellen, das die eingeschränkte Funktionalität von fünf separaten Beitragsmodulen ersetzen kann. Dieser Abschnitt enthält einfache Beispiele für die Konfiguration des Moduls für jede dieser Aufgaben.

## Beiträge – Archiviert

Das Modul *Beiträge – Archiviert* zeigt eine Liste von Monats-/Jahresüberschriften für Monate an, die archivierte Beiträge enthalten. Die Überschrift ist ein Link zur Ansicht der archivierten Beiträge, in der die einzelnen Beiträge angezeigt werden. Das *Beiträge*-Modul kann so konfiguriert werden, dass ein ähnliches Ergebnis erzielt wird.

**Konfigurationseinstellungen**

| Tab               | Parameter          | Einstellung |
|-------------------|--------------------|---------|
| Anzeigeoptionen   | Nur Titel (Listen) | Ja     |
| Filteroptionen | Archivierte Beiträge  | Nur    |
| Gruppierungsoptionen  | Beitragsgruppierung   | Monat und Jahr |
| Gruppierungsoptionen  | Anzeigeformat für Monat und Jahr | F, Y |

![Vergleich der archivierten Beiträge mit den beiden Methoden](../../../en/images/modules-site/site-modules-articles/10-config-archived.png)

<big>*Hinweise*</big>

Das Modul *Beiträge – Archiviert* zeigt einen einzelnen Link zu einer Seite mit archivierten Beiträgen an, auf der die Liste der archivierten Beiträge zusammen mit der Möglichkeit zur Anpassung des Archivdatums angezeigt wird. Das *Beiträge*-Modul zeigt die Liste der Beiträge direkt an – eine Gruppierung nach Monat und Jahr ist optional. Die Liste kann mithilfe der zahlreichen verfügbaren Steuerelemente präzise gefiltert werden, und es steht eine große Auswahl an Anzeigeoptionen zur Verfügung, um zusätzliche Beitragsdetails anzuzeigen. 

## Beiträge – Kategorie

Das Modul *Beiträge – Kategorie* zeigt eine Liste von Links zu Beiträgen innerhalb einer angegebenen Kategorie an.

**Konfigurationseinstellungen**

| Tab             | Parameter          | Einstellung |
|-----------------|--------------------|----|
| Modul          | Kategorie           | [gewünschte Kategorie und Unterkategorien angeben]|
| Anzeigeoptionen | Nur Titel (Listen) | Ja |

![Vergleich der Beiträge nach Kategorie mit den beiden Methoden](../../../en/images/modules-site/site-modules-articles/11-config-category.png)

## Beiträge – Neueste

Das Modul *Beiträge – Neueste* zeigt eine Liste von Links zu den neuesten Beiträgen an.

**Konfigurationseinstellungen**

| Tab              | Parameter          | Einstellung |
|------------------|--------------------|----|
| Anzeigeoptionen  | Nur Titel (Listen) | Ja |
| Sortieroptionen | Beitragsfeld, nach dem sortiert werden soll | Veröffentlichungsbeginn|
| Sortieroptionen | Sortierrichtung | Absteigend |

![Vergleich der neuesten Beiträge mit den beiden Methoden](../../../en/images/modules-site/site-modules-articles/12-config-latest.png)

<big>*Hinweise*</big>

Das *Beiträge*-Modul bietet nicht die Sortierung *Zuletzt bearbeitet*, die im Modul *Beiträge – Neueste* verfügbar ist, verfügt jedoch über mehrere Sortieroptionen, die im Modul *Beiträge – Neueste* nicht verfügbar sind. 

## Beiträge – Meistgelesen

Das Modul *Beiträge – Meistgelesen* zeigt eine Liste von Links zu Beiträgen mit den meisten Zugriffen an.

**Konfigurationseinstellungen**

| Tab              | Parameter          | Einstellung |
|------------------|--------------------|----|
| Anzeigeoptionen  | Nur Titel (Listen) | Ja |
| Sortieroptionen | Beitragsfeld, nach dem sortiert werden soll | Zugriffe |
| Sortieroptionen | Sortierrichtung | Absteigend |

![Vergleich der meistgelesenen Beiträge mit den beiden Methoden](../../../en/images/modules-site/site-modules-articles/13-config-most-read.png)

## Beiträge – Newsflash

Das Modul *Beiträge – Newsflash* zeigt den Text eines oder mehrerer Beiträge an. Standardmäßig wird nur der Beitragstext angezeigt. Es kann jedoch so konfiguriert werden, dass der Titel, Bilder, Weiterlesen-Links und mehr angezeigt werden. Hier ist es so konfiguriert, dass der Titel und Text mehrerer Beiträge angezeigt werden. In diesem Beispiel ist das Modul *Beiträge* so konfiguriert, dass dieses grundlegende Verhalten nachgebildet wird.

**Konfigurationseinstellungen**

| Tab                 | Parameter                            | Einstellung |
|---------------------|--------------------------------------|-------------|
| Sortieroptionen     | Beitragsfeld für Sortierung          | Veröffentlichungsdatum |
| Sortieroptionen     | Sortierrichtung                      | Absteigend |
| Anzeigeoptionen     | Nur Titel (Listen)                   | Nein |
| Anzeigeoptionen     | Titellink                            | Nein |
| Anzeigeoptionen     | Einleitungstext                      | Anzeigen |
| Anzeigeoptionen     | Begrenzung des Einleitungstexts (Zeichen) | 0 (für unbegrenzten Text) |

![Vergleich von Beiträgen im Newsflash mit den einzelnen Methoden](../../../en/images/modules-site/site-modules-articles/14-config-news-flash.png)

*Übersetzt von openai.com*