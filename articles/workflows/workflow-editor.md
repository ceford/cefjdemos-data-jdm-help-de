<!--
{
  "source": "https://guide.joomla.org/help-pages-references/workflows/workflow-editor",
  "title": "Workflow-Editor",
  "description": "",
  "author": ""
}
-->

## Beschreibung

Der Workflow-Editor zeigt einen Workflow als Diagramm. Die Phasen sind Kästen, die Übergänge sind die Linien dazwischen. Sie können Phasen und Übergänge im Diagramm hinzufügen, bearbeiten, verschieben und entfernen, statt in den einzelnen Listen.

### Tutorials

* [Publishing-Workflow](jdocmanual?article=user/workflows/workflow).
* [Workflow-Szenarien](jdocmanual?article=user/workflows/workflow-scenarios).

### Verwandte Hilfeseiten

* [Workflows](jdocmanual?article=help/workflows/workflows).
* [Phasen](jdocmanual?article=help/workflows/stages-basic-workflow).
* [Übergänge](jdocmanual?article=help/workflows/transitions-basic-workflow).

## Zugriff

- Aktivieren Sie Workflows in **Inhalt → Artikel → Optionen → Integrations-Tab** im Administrator-Menü. Dann...
- Wählen Sie **Inhalt → Workflows** im Administrator-Menü.
- Wählen Sie die Schaltfläche in der Spalte **Diagramm** des Workflows.

## Screenshot

![Workflow-Editor mit drei Phasen und drei Übergängen](../../../de/images/workflows/workflow-editor/01-workflow-editor.png)

## Das Diagramm

Über dem Diagramm sehen Sie den Namen des Workflows, ob er aktiviert ist und die Anzahl der Phasen und Übergänge.

- **Phase** Ein Kasten mit dem Namen der Phase und ihrem Status: Aktiviert oder Deaktiviert. Die Phase für neue Einträge ist mit Standard gekennzeichnet.
- **Übergang** Eine Linie mit einem Pfeil von der aktuellen Phase zur Zielphase. Der Name des Übergangs steht auf der Linie. Ein deaktivierter Übergang hat eine gestrichelte Linie.
- **aus jeder Phase** Dieser violette Kasten ist keine Phase. Linien von diesem Kasten sind Übergänge, die in jeder Phase verwendet werden können.

## Eine Phase hinzufügen

1. Wählen Sie **Phase erstellen**.
2. Füllen Sie das Formular aus und wählen Sie **Speichern & Schließen**.
3. Ziehen Sie die neue Phase an die richtige Stelle.

## Einen Übergang hinzufügen

Dafür gibt es zwei Möglichkeiten:

- Zeigen Sie auf eine aktivierte Phase. An ihrem Rand erscheinen grüne Punkte. Ziehen Sie von einem Punkt zu einer anderen aktivierten Phase. Das Formular öffnet sich, beide Phasen sind bereits eingetragen.
- Wählen Sie **Übergang erstellen** und im Formular die **Aktuelle Phase** und die **Zielphase**. Wählen Sie **Alle** als aktuelle Phase für einen Übergang aus jeder Phase.

Füllen Sie den Rest des Formulars aus und wählen Sie **Speichern & Schließen**. Im Formular legen Sie auch fest, was der Übergang bewirkt und wer ihn verwenden darf.

## Eine Phase oder einen Übergang bearbeiten oder entfernen

Zeigen Sie auf die Phase oder den Namen des Übergangs und wählen Sie die Schaltfläche mit den drei Punkten. Wählen Sie dann Bearbeiten oder Entfernen.

![Menü einer Phase mit den Optionen Phase bearbeiten und Phase entfernen](../../../de/images/workflows/workflow-editor/02-workflow-editor-menu.png)

- Die Standardphase kann nicht entfernt werden. Legen Sie zuerst eine andere Phase als Standard fest.
- Eine Phase mit Übergängen kann nicht entfernt werden. Entfernen Sie zuerst ihre Übergänge.
- Entfernte Phasen und Übergänge kommen in den Papierkorb und werden nicht mehr im Diagramm angezeigt. Um sie wiederherzustellen oder endgültig zu löschen, öffnen Sie die Liste der Phasen oder Übergänge, wählen Sie **Filter-Optionen** und dann den Status **Papierkorb**.

## Das Diagramm anordnen

- **Eine Phase verschieben** Ziehen Sie die Phase. Die neue Position wird nach einigen Sekunden automatisch gespeichert. Warten Sie oben rechts auf die Meldung **Alle Änderungen gespeichert.**, bevor Sie den Editor schließen.
- **Die Ansicht verschieben** Ziehen Sie den Hintergrund oder ziehen Sie in der kleinen Übersicht unten links.
- **Zoomen** Verwenden Sie die Plus- und die Minus-Schaltfläche unten rechts. Die Schaltfläche darunter, **Ansicht anpassen**, zeigt das ganze Diagramm.
- **Übersicht** Wählen Sie die Schaltfläche an der Übersicht, um sie aus- oder einzublenden.

Die Positionen ändern nur das Aussehen des Diagramms, nicht die Funktion des Workflows.

## Das Diagramm in einem Beitrag ansehen

Auch Autoren und Redakteure können das Diagramm sehen, ohne den Workflow ändern zu können. Öffnen Sie einen Beitrag im Administrationsbereich oder auf der Website und wählen Sie **Diagrammansicht** neben **Workflow-Phase**. Das Diagramm zeigt, wohin der Beitrag als Nächstes gehen kann.

## Werkzeugleiste

- **Schließen** Führt zurück zur Liste der Workflows.
- **Hilfe** Öffnet diese Hilfeseite.
- **Tastenkombinationen** Zeigt die Tastenkombinationen.

## Tastenkombinationen

| Taste | Aktion |
| --- | --- |
| Alt + N | Eine Phase hinzufügen |
| Alt + M | Einen Übergang hinzufügen |
| Tab | Zur nächsten Gruppe gehen: Schaltflächen, Phasen, Übergänge |
| Pfeiltasten | Zum nächsten oder vorherigen Element der Gruppe gehen |
| Eingabetaste oder Leertaste | Die Phase oder den Übergang auswählen und das Menü öffnen |
| E | Die ausgewählte Phase oder den ausgewählten Übergang bearbeiten |
| Entf oder Rücktaste | Die ausgewählte Phase oder den ausgewählten Übergang entfernen |
| Umschalt + Pfeiltasten | Die ausgewählte Phase verschieben. Wenn nichts ausgewählt ist: die Ansicht verschieben |
| Escape | Die Auswahl aufheben |
| `+` oder `=` | Vergrößern |
| `-` oder `_` | Verkleinern |
| F | Das ganze Diagramm in die Ansicht einpassen |

## Tipps

- Was Sie tun können, hängt von Ihren Berechtigungen ab. Wenn Sie im Workflow keine Einträge erstellen dürfen, werden die Schaltflächen **Phase erstellen** und **Übergang erstellen** nicht angezeigt.
- Der Editor ist ab Joomla 6.1 verfügbar.
