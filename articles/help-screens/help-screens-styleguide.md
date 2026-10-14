<!--
{
    "source": "https://docs.joomla.org/Help4.x:Help_screens_styleguide",
    "title": "Styleguide f\u00fcr Hilfeseiten",
    "description": " ",
    "author": ""
}
-->

<div class="alert alert-warning">
Dieser Styleguide gilt für die Joomla-MediaWiki-Installation (docs.joomla.org).
</div>

Dies ist eine Arbeit in Bearbeitung und sollte als Richtlinie für
die Erstellung von Hilfeseiten für **Joomla 3.x** verwendet werden. Die
Hilfeseiten, die im Joomla!-Docs-Wiki vorhanden sind, werden von jeder
Joomla!-Installation verwendet, die das standardmäßige Hilfesystem
nutzt. Durch die Befolgung dieses Styleguides kann das Joomla!-Projekt
eine einheitliche Gestaltung der Hilfeseiten gewährleisten und so eine
einfachere Navigation ermöglichen.

Wenn du eine Frage hast, veröffentliche sie bitte auf der zugehörigen
Diskussionsseite der Hilfeseite, indem du oben auf der Hilfeseitenseite
auf den Tab ***Diskussion*** klickst.

## Layout der Hilfeseite

### Beschreibung

Jede Hilfeseite sollte einen Abschnitt „**Beschreibung**“ enthalten. In
diesem wird ausführlicher beschrieben, was der Bildschirm tut, und der
Abschnitt wird in Hilfeseitentabellen im gesamten Wiki verwendet. <a
href="https://docs.joomla.org/Menu_Management#Menu_Management_Help_Screens"
class="mw-redirect" title="Menüverwaltung">Hier ist ein Anwendungsbeispiel</a>.

Für diesen Abschnitt gibt es kein bestimmtes Format, da die Beschreibung
in direktem Zusammenhang mit dem Zweck und der Funktionalität des
Bildschirms stehen sollte. Die Beschreibung kann Unterabschnitte
enthalten, die genauere Details erläutern. Versuche, die Beschreibung
kurz und präzise zu halten. Wenn die Beschreibung lang ist, solltest du
in Betracht ziehen, sie mithilfe von Aufzählungspunkten
zusammenzufassen.

## Zugriff

Jede Hilfeseite sollte einen Abschnitt **Zugriff** enthalten, der die
erforderlichen Schritte beschreibt, um den beschriebenen Bildschirm zu
erreichen. Dies kann überflüssig erscheinen, da sich ein Benutzer auf
dem Administrationsbildschirm befinden muss, um die Hilfeseite abgerufen
zu haben. Denke daran, dass Hilfeseiten auf verschiedene Arten
abgerufen werden können. Beispielsweise könnte jemand, der mithilfe
einer Suchmaschine herausfinden möchte, wie etwas erledigt wird, auf
eine Hilfeseite im Wiki stoßen, ohne jemals das Hilfesystem aufgerufen
zu haben.

#### Hinweise:

- Wenn der Bildschirm von einem anderen Bildschirm aus erreicht wird,
  sollte der Name dieses Bildschirms mit dessen Hilfeseite verlinkt
  sein.
- Auf Schaltflächen, einschließlich Symbolleistenschaltflächen, wird
  „geklickt“, während Menüeinträge „ausgewählt“ werden. Eine
  einheitliche Verwendung dieser Begriffe sollte den Benutzern helfen.
- Zur einfacheren Darstellung des rechten Pfeils ( → ) gilt:
  **Dieser Pfeil → zeigt auf jenen**.

### Screenshot

Screenshot, der das allgemeine Erscheinungsbild des Bildschirms zeigt.

#### Hinweise:

- Screenshot-Bilder können eine beliebige Breite haben, aber bei größeren
  Bildern sollte \|800px in der Quelle hinzugefügt werden.
- Der Dateiname sollte unseren
  <a href="https://docs.joomla.org/JDOC:Image_naming_convention"
  class="mw-redirect" title="JDOC:Konventionen für die Bildbenennung">Standardkonventionen für die Benennung</a>
  für Hilfeseiten folgen:
  **Help-3x-***\<menu
  system-path-in-lowercase-separated-by-dashes\>***-screen-en.png**.
  Ein Screenshot des Bildschirms der Beitragsverwaltung würde zum
  Beispiel so aussehen:
  **\[\[File:Help-3x--content-article-manager-screen-en.png\]\]**.
- Der Dateiname sollte am Ende immer einen Sprachcode enthalten; für
  Englisch wird -en hinzugefügt.
- Es können sowohl .png- als auch .jpg-Dateien verwendet werden.

## Formularfelder (nach Tab)

### Tab „Details“

Dieser Abschnitt sollte nur auf Hilfeseiten enthalten sein, die
Bildschirme mit einem Formular beschreiben. Dazu gehören alle
Hinzufügen-/Bearbeiten-Bildschirme, aber auch Bildschirme wie die
globale Konfiguration der Website und modale Popups wie <a
href="https://docs.joomla.org/Help4.x:Components_Article_Manager_Options"
title="Help4.x:Optionen der Beitragsverwaltung">Help4.x:Optionen der
Beitragsverwaltung</a>.

### Andere Tab-Typen

Wenn Felder in Fieldsets oder Tabs gruppiert sind, gruppiere die Felder
unter Zwischenüberschriften.

### Spaltenüberschriften

Dieser Abschnitt sollte nur auf Hilfeseiten enthalten sein, die
Verwaltungsbildschirme des Backends beschreiben, also Bildschirme, auf
denen eine Liste von Einträgen angezeigt wird. In diesem Abschnitt
sollte jede Listenspalte beschrieben werden.

### Listenfilter

Dieser Abschnitt sollte nur auf Hilfeseiten enthalten sein, die
Verwaltungsbildschirme des Backends beschreiben, also Bildschirme, auf
denen eine Liste von Einträgen angezeigt wird. In diesem Abschnitt
sollte beschrieben werden, wie die Listenfilter verwendet werden, um
den Inhalt des Bildschirms zu filtern. Siehe als Beispiel aus 1.5
<a href="https://docs.joomla.org/Screen.content.15#List_Filters"
title="Screen.content.15">Screen.content.15#List_Filters</a>.

### Optionen

Dieser Abschnitt sollte nur auf Hilfeseiten enthalten sein, auf denen der Bildschirm
eine Schaltfläche **Optionen** in der Symbolleiste besitzt, die einen modalen
Unterbildschirm mit Optionen öffnet. Wenn es viele Optionen gibt und die Hilfeseite
übermäßig lang werden würde, wenn sie hier beschrieben würden, verlinken Sie
stattdessen auf eine separate Hilfeseite mit dem Suffix „\_Options“. Siehe zum
Beispiel <a
href="https://docs.joomla.org/Help4.x:Components_Article_Manager_Options"
title="Help4.x:Components Article Manager Options">Optionen des
Komponenten-Managers für Beiträge</a>.

Da der modale Bildschirm „Optionen“ normalerweise über Registerkarten verfügt,
sollten Sie unter diesem Abschnitt für jede Registerkarte einen Unterabschnitt
hinzufügen. Wenn es beispielsweise eine Registerkarte mit der Bezeichnung
„Bearbeitungslayout“ gibt, sollten Sie eine Überschrift der dritten Ebene mit
diesem Namen hinzufügen und in diesem Unterabschnitt jedes der verfügbaren
Felder beschreiben. Jeder Unterabschnitt sollte mit einem Screenshot des
entsprechenden Optionen-Bereichs beginnen.

### Symbolleiste

Dieser Abschnitt sollte natürlich nur auf Hilfeseiten enthalten sein, auf denen
eine Symbolleiste vorhanden ist.

Beschreibt die verfügbaren Schaltflächen und die zugehörigen Funktionen. Verwenden Sie
hier **Chunks**, da viele für verschiedene Bildschirme gleich sein werden.
Am besten fügen Sie ein Bild der Symbolleiste hinzu.

Das erste Wort sollte immer ein Verb sein und, sofern es sich nicht um ein
unregelmäßiges Verb handelt, außerdem mit dem Buchstaben „s“ enden. Das bedeutet,
dass Sie die Beschreibung so formulieren sollten, als würden Sie das Wort
„dies“ als Subjekt verwenden, das Subjekt jedoch aus dem Satz weglassen. Dadurch
wird der Satz tatsächlich zu einem Satzfragment. Zum Beispiel:

- Statt „Um vergrabene Schätze zu finden, klicken Sie auf diese Schaltfläche.“
  - Sagen Sie: „Findet vergrabene Schätze.“
- Statt „Sie können auf diese Schaltfläche klicken, um ein Bild von John
  Stamos in das aktuelle Dokument einzufügen.“
  - Sagen Sie: „Fügt ein Bild von John Stamos ein.“
- Statt „Informieren Sie sich darüber, dass ein Bild von John Stamos dasselbe
  ist wie ein vergrabener Schatz.“
  - Sagen Sie: „Informiert Sie darüber, dass ein Bild von John Stamos dasselbe
    ist wie ein vergrabener Schatz.“

Da viele Symbolleisten auf mehreren Bildschirmen gleich sind, soll die
Benennungskonvention für Symbolleistendateien die möglichst einfache
Wiederverwendung von Symbolleistenbildern erleichtern. Symbolleistenbilder sollten
dieser Benennungskonvention folgen: Help\<version\>-Toolbar-\<iconslist\>.png, wobei
\<iconslist\> eine durch „-“ getrennte Liste der Bezeichnungen der
Symbolleistensymbole ist. Jedes Wort sollte großgeschrieben werden, Leerzeichen
und „&“ werden entfernt. Zum Beispiel:
Help30-Toolbar-New-Edit-Delete-Options-Help.png

### Stapelverarbeitung

Dieser Abschnitt sollte nur auf Hilfeseiten enthalten sein, auf denen der Bildschirm
über eine Funktion zur Stapelverarbeitung verfügt. Siehe zum Beispiel
<a href="https://docs.joomla.org/Help4.x:Components_Banners_Categories"
title="Help4.x:Components Banners Categories">Kategorien des
Banner-Komponenten-Managers</a>.

### Tipps

Wie der Name schon sagt, sollte dieser Abschnitt Tipps, Hinweise und
Vorschläge enthalten, die Benutzer bei der Ausführung von Aufgaben im
Zusammenhang mit dem Bildschirm unterstützen können.

*Übersetzt von openai.com*