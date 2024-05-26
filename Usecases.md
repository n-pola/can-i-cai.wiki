* [Prozesscheck / Workflow erstellen](#prozess-erstellen)
  * [Bestandteil bearbeiten](#bestandteil-bearbeiten)
  * [Bestandteil aus Prozess entfernen](#bestandteil-entfernen)
  * [Bestandteil zwischen zwei bestehenden hinzufügen](bestandteil-zwischen-zwei-bestehenden-hinzufügen)
  * [Eigenen Bestandteil hinzufügen](#eigenen-bestandteil-hinzufügen)
* [Detailinformationen zu Bestandteil aufrufen](#detailinformationen-zu-bestandteil-aufrufen)
* [Zusammenfassung der Überprüfung erhalten](#zusammenfassung-der-überprüfung-erhalten)
* [Einem Prozess einen Namen geben](#einem-prozess-einen-namen-geben)
* [Prozess speichern (lokal)](#prozess-speichern)
* [Prozess teilen](#prozess-teilen)
* [Geteilten Prozess aufrufen](#geteilten-prozess-aufrufen)
* [Lokal gespeicherten Prozess öffnen](#lokal-gespeicherten-prozess-öffnen)
* [Lokal gespeicherte Prozesse anzeigen](#lokal-gespeicherte-prozesse-anzeigen)
* [Lokal gespeicherten Prozess löschen](#lokal-gespeicherten-prozess-löschen)
* [Alle lokalen Prozesse löschen](#alle-lokalen-prozesse-löschen)

# Prozess erstellen

<table>
  <tr>
    <th valign="top" align="left">Use Case</th>
    <td>Prozess erstellen</td>
  </tr>
  <tr>
    <th valign="top" align="left">Goal in Context</th>
    <td>Den individuellen Veröffentlichungsprozess in der Webapp abbilden, um Ihn auf Kompatibilität mit C2PA zu überprüfen</td>
  </tr>
  <tr>
    <th valign="top" align="left">Scope & Level</th>
    <td>Primary Task</td>
  </tr>
  <tr>
    <th valign="top" align="left">Preconditions</th>
    <td>Der Nutzer:in hat die Webapp geöffnet und weiß, was C2PA/CAI ist</td>
  </tr>
  <tr>
    <th valign="top" align="left">Success End Condition</th>
    <td>Veröffentlichungsprozess vollständig erstellt</td>
  </tr>
  <tr>
    <th valign="top" align="left">Failed End Condition</th>
    <td>Prozess gar nicht oder unvollständig erstellt</td>
  </tr>
  <tr>
    <th valign="top" align="left">Primary, Secondary Actors</th>
    <td>Nutzer:in, Can I CAI? - Webapp</td>
  </tr>
  <tr>
    <th valign="top" align="left">Trigger</th>
    <td>Prozess checker in Webapp starten oder bestehenden Prozess öffnen</td>
  </tr>
  <tr>
    <th valign="top" align="left">Description</th>
    <td>
      <ol>
        <li>Starten der Prozess Erstellung</li>
        <li>Aktion zum hinzufügen des ersten Bestandteils auswählen (Erstellender Bestandteil z.B. Kamera)</li>
        <li>Modal zur Auswahl des Bestandteils öffnet sich</li>
        <li>Nutzer:in gibt Namen und/oder Hersteller von Bestandteil ein</li>
        <li>Gewünschten Bestandteil auswählen</li>
        <li>ggf. Fragen zur Software/Hardwareversion beantworten</li>
        <li>Bestandteil wird zu Prozess hinzugefügt</li>
        <li>Schritte 2-7 wiederholen bis Prozess vollständig ist</li>
      </ol>
    </td>
  </tr>
  <tr>
    <th valign="top" align="left">Extensions</th>
    <td>
      <table>
        <tr>
          <th>Step</th>
          <th>Branching Action</th>
        </tr>
        <tr>
          <td>1a</td>
          <td>Es gibt lokal gespeicherte Prozess: <br> Gespeicherten Prozess öffnen oder einen neuen erstellen</td>
        </tr>
        <tr>
          <td>2</td>
          <td>...</td>
        </tr>
     </table>
    </td>
  </tr>
  <tr>
    <th valign="top" align="left">Subvariations</th>
    <td>
      <table>
        <tr>
          <th>Step</th>
          <th>Branching Action</th>
        </tr>
        <tr >
          <td>5</td>
          <td>Nutzer erstellt eigenen Bestandteil</td>
        </tr>
        <tr>
          <td>7</td>
          <td>Nutzer bricht hinzufügen ab</td>
        <tr>
          <td>8</td>
          <td>Bestandteil löschen oder bearbeiten</td>
        </tr>
     </table>
    </td>
  </tr>
  <tr>
    <th colspan="2">Related Information</th>
  </tr>
  <tr>
    <th valign="top" align="left">Priority</th>
    <td>1</td>
  </tr>
  <tr>
    <th valign="top" align="left">Performance</th>
    <td>30s, je nach Branchingaction mehr</td>
  </tr>
  <tr>
    <th valign="top" align="left">Frequency</th>
    <td>Mehrfach pro Sitzung, Schätzungsweise 5-10 mal</td>
  </tr>
  <tr>
    <th valign="top" align="left">Channels to actors</th>
    <td>interactive (Can I CAI? - Webapp), Database/Backend</td>
  </tr>
  <tr>
    <th valign="top" align="left">OPEN ISSUES</th>
    <td>
      <ul>
        <li>Datenformat / Struktur für Bestandteile</li>
        <li>Daten aggregation für Bestandteile</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th valign="top" align="left">Due Date</th>
    <td>Version 1.0</td>
  </tr>
  <tr>
    <th valign="top" align="left">Superordinates</th>
    <td>-</td>
  </tr>
  <tr>
    <th valign="top" align="left">Subordinates</th>
    <td>Bestandteil bearbeiten, Bestandteil löschen, Bestandteil zwischen zwei bestehenden hinzufügen, Eigenen Bestandteil hinzufügen</td>
  </tr>
</table>

# Bestandteil bearbeiten

<table>
<tr>
  <th valign="top" align="left">Use Case</th>
  <td>Bestandteil bearbeiten</td>
</tr>
<tr>
  <th valign="top" align="left">Goal in Context</th>
  <td>Details einen bestehenden Bestandteils bearbeiten</td>
</tr>
<tr>
  <th valign="top" align="left">Scope & Level</th>
  <td>Primary task</td>
</tr>
<tr>
  <th valign="top" align="left">Preconditions</th>
  <td>Es gibt bereits einen Prozess mit mindestens einem Bestandteil</td>
</tr>
<tr>
  <th valign="top" align="left">Success End Condition</th>
  <td>Nutzer:in hat den gewünschten Bestandteil erfolgreich verändert</td>
</tr>
<tr>
  <th valign="top" align="left">Failed End Condition</th>
  <td>Es konnte keine passende Änderung durchgeführt werden</td>
</tr>
<tr>
  <th valign="top" align="left">Primary, Secondary Actors</th>
  <td>Nutzer:in, Can I CAI? - Webapp</td>
</tr>
<tr>
  <th valign="top" align="left">Trigger</th>
  <td>Klick auf Bestandteil oder Edit Icon/CTA</td>
</tr>
<tr>
  <th valign="top" align="left">Description</th>
  <td>
    <ol>
      <li>Gewünschten Bestandteil auswählen</li>
      <li>Modal zur Bearbeitung öffnet sich</li>
      <li>Eigenschaft eines Bestandteils kann geändert werden (z.B. kleiner oder größer Softwareversion X)</li>
      <li>Änderungen speichern</li>
    </ol>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Extensions</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr>
        <td>1a</td>
        <td>Bestandteil hat keine bearbeitbaren Eigenschaften: <br> Bestandteil kann ersetzt werden </td>
      </tr>
      <tr>
        <td>4a</td>
        <td> Es handelt sich um einen zuvor gespeicherten Prozess: <br> Änderung registrieren und Nutzer:in bei verlassen der App auf ungesicherte Änderungen hinweisen. (Alternativ automatisch speichern)</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Subvariations</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr>
        <td>4</td>
        <td>Änderungen verwerfen</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th colspan="2">Related Information</th>
</tr>
<tr>
  <th valign="top" align="left">Priority</th>
  <td>2</td>
</tr>
<tr>
  <th valign="top" align="left">Performance</th>
  <td>10s</td>
</tr>
<tr>
  <th valign="top" align="left">Frequency</th>
  <td>Selten pro Session, eventuell 2-3 mal</td>
</tr>
<tr>
  <th valign="top" align="left">Channels to actors</th>
  <td>interactive (Can I CAI? - Webapp)</td>
</tr>
<tr>
  <th valign="top" align="left">OPEN ISSUES</th>
  <td>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Due Date</th>
  <td>Version 1.0</td>
</tr>
<tr>
  <th valign="top" align="left">Superordinates</th>
  <td>Prozess erstellen</td>
</tr>
<tr>
  <th valign="top" align="left">Subordinates</th>
  <td></td>
</tr>
</table>

# Bestandteil entfernen

<table>
<tr>
  <th valign="top" align="left">Use Case</th>
  <td>Bestandteil entfernen</td>
</tr>
<tr>
  <th valign="top" align="left">Goal in Context</th>
  <td>Einen Bestandteil aus dem aktuellen Prozess entfernen</td>
</tr>
<tr>
  <th valign="top" align="left">Scope & Level</th>
  <td>Primary task</td>
</tr>
<tr>
  <th valign="top" align="left">Preconditions</th>
  <td>Es existiert mindestens ein Bestandteil im Prozess</td>
</tr>
<tr>
  <th valign="top" align="left">Success End Condition</th>
  <td>Der gewünschte Bestandteil konnte aus der Prozesskette entfernt werden</td>
</tr>
<tr>
  <th valign="top" align="left">Failed End Condition</th>
  <td>Der betroffene Bestandteil ist weiterhin im Prozess zu finden</td>
</tr>
<tr>
  <th valign="top" align="left">Primary, Secondary Actors</th>
  <td>Nutzer:in, Can I CAI? - Webapp</td>
</tr>
<tr>
  <th valign="top" align="left">Trigger</th>
  <td>Klick auf löschen Icon/CTA oder in Detail-/Bearbeitenmodal</td>
</tr>
<tr>
  <th valign="top" align="left">Description</th>
  <td>
    <ol>
      <li>Löschen triggern</li>
      <li>Bestätigungsmodal anzeigen</li>
      <li>Nutzer:in bestätigt Löschen</li>
      <li>Bestandteil wird aus Prozess entfernt</li>
    </ol>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Extensions</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr>
        <td>4a</td>
        <td> Es handelt sich um einen zuvor gespeicherten Prozess: <br> Änderung registrieren und Nutzer:in bei verlassen der App auf ungesicherte Änderungen hinweisen. (Alternativ automatisch speichern)</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Subvariations</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr >
        <td>3</td>
        <td>Löschen abbrechen</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th colspan="2">Related Information</th>
</tr>
<tr>
  <th valign="top" align="left">Priority</th>
  <td>1</td>
</tr>
<tr>
  <th valign="top" align="left">Performance</th>
  <td>5s</td>
</tr>
<tr>
  <th valign="top" align="left">Frequency</th>
  <td>3-4 pro Session</td>
</tr>
<tr>
  <th valign="top" align="left">Channels to actors</th>
  <td>interactive</td>
</tr>
<tr>
  <th valign="top" align="left">OPEN ISSUES</th>
  <td>
    <ul>
    </ul>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Due Date</th>
  <td>Version 1.0</td>
</tr>
<tr>
  <th valign="top" align="left">Superordinates</th>
  <td>Prozess erstellen</td>
</tr>
<tr>
  <th valign="top" align="left">Subordinates</th>
  <td></td>
</tr>
</table>


# Bestandteil zwischen zwei bestehenden hinzufügen

<table>
<tr>
  <th valign="top" align="left">Use Case</th>
  <td>Bestandteil zwischen zwei bestehenden hinzufügen</td>
</tr>
<tr>
  <th valign="top" align="left">Goal in Context</th>
  <td>Den bestehenden Prozess durch hinzufügen eines Bestandteils zwischen zwei bestehenden Bestandteilen ergänzen</td>
</tr>
<tr>
  <th valign="top" align="left">Scope & Level</th>
  <td>Primary task</td>
</tr>
<tr>
  <th valign="top" align="left">Preconditions</th>
  <td>Es besteht ein Prozess mit mindestens zwei Bestandteilen</td>
</tr>
<tr>
  <th valign="top" align="left">Success End Condition</th>
  <td>Ein weiterer Bestandteil wurde zwischen zwei bestehenden eingefügt</td>
</tr>
<tr>
  <th valign="top" align="left">Failed End Condition</th>
  <td>Der Prozess wurde nicht um einen Bestandteil erweitert</td>
</tr>
<tr>
  <th valign="top" align="left">Primary, Secondary Actors</th>
  <td>Nutzer:in, Can I CAI? - Webapp</td>
</tr>
<tr>
  <th valign="top" align="left">Trigger</th>
  <td>Klick auf ein Icon/CTA auf einer Verbindung zwischen zwei Bestandteilen</td>
</tr>
<tr>
  <th valign="top" align="left">Description</th>
  <td>
    <ol>
      <li>Klick auf ein Icon/CTA auf einer Verbindung zwischen zwei Bestandteilen</li>
        <li>Modal zur Auswahl des Bestandteils öffnet sich</li>
        <li>Nutzer:in gibt Namen und/oder Hersteller von Bestandteil ein</li>
        <li>Gewünschten Bestandteil auswählen</li>
        <li>ggf. Fragen zur Software/Hardwareversion beantworten</li>
        <li>Neue Bestandteil zwischen den Bestandteilen der Verbindung der initialen Aktion hinzufügen</li>
    </ol>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Extensions</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr>
        <td>4a</td>
        <td>Eigenen Bestandteil hinzufügen</td>
      </tr>
      <tr>
        <td>2</td>
        <td>...</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Subvariations</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr >
        <td>6</td>
        <td>Hinzufügen abbrechen</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th colspan="2">Related Information</th>
</tr>
<tr>
  <th valign="top" align="left">Priority</th>
  <td>2</td>
</tr>
<tr>
  <th valign="top" align="left">Performance</th>
  <td>30s</td>
</tr>
<tr>
  <th valign="top" align="left">Frequency</th>
  <td>Seltener als das normale hinzufügen/erstellen</td>
</tr>
<tr>
  <th valign="top" align="left">Channels to actors</th>
  <td>interactive, database/backend</td>
</tr>
<tr>
  <th valign="top" align="left">OPEN ISSUES</th>
  <td>
    <ul>
      <li>Datenstruktur</li>
      <li>Datenaggregation</li>
    </ul>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Due Date</th>
  <td>Version 1.0</td>
</tr>
<tr>
  <th valign="top" align="left">Superordinates</th>
  <td>Prozess erstellen</td>
</tr>
<tr>
  <th valign="top" align="left">Subordinates</th>
  <td>Eigenen Bestandteil hinzufügen</td>
</tr>
</table>

# Eigenen Bestandteil hinzufügen

<table>
<tr>
  <th valign="top" align="left">Use Case</th>
  <td>Eigenen Bestandteil hinzufügen</td>
</tr>
<tr>
  <th valign="top" align="left">Goal in Context</th>
  <td>Einen custom Bestandteil mit eigenen Informationen hinzufügen, um Prozess vollständig erstellen zu können, auch wenn Software/Hardware nicht gefunden werden kann</td>
</tr>
<tr>
  <th valign="top" align="left">Scope & Level</th>
  <td>Subfunction</td>
</tr>
<tr>
  <th valign="top" align="left">Preconditions</th>
  <td>Es konnte kein passender Treffer beim Durchsuchen vorhandener Bestandteile gefunden werden.</td>
</tr>
<tr>
  <th valign="top" align="left">Success End Condition</th>
  <td>Es konnte ein eigener Bestandteil mit allen relevanten Informationen erstellt werden</td>
</tr>
<tr>
  <th valign="top" align="left">Failed End Condition</th>
  <td>Es konnte kein eigener Bestandteil hinzugefügt werden und der Prozess des/der Nutzer:in kann nicht vollständig abgebildet werden </td>
</tr>
<tr>
  <th valign="top" align="left">Primary, Secondary Actors</th>
  <td>Nutzer:in, Can I CAI? - Webapp</td>
</tr>
<tr>
  <th valign="top" align="left">Trigger</th>
  <td>"Eigenen Bestandteil erstellen" Button/CTA bei leerer Ergebnismenge bei Suche</td>
</tr>
<tr>
  <th valign="top" align="left">Description</th>
  <td>
    <ol>
      <li>Erstellung von eigenem Bestandteil starten</li>
      <li>Modal zu Erstellung eines eigenen Bestandteils öffnet sich</li>
      <li>Nutzer:in gibt Namen und Hersteller von Bestandteil ein</li>
      <li>Nutzer pflegt Typ des Bestandteils ein (z.B. Kamera, Software, Hardware)</li>
      <li>Nutzer pflegt Eigenschaft bezüglich Verarbeitung von Medien ein (Kann Inputs verarbeiten, Kann Output erzeugen, Kann beides)</li>
      <li>Nutzer pflegt Eigenschaft, ob Bestandteil Bilder verändert oder nicht</li>
      <li>Nutzer pflegt Eigenschaft bezüglich CAI Kompatibilität ein (Kompatibel, Inkompatibel, Unbekannt)</li>
      <li>Eigenen Bestandteil speichern</li>
    </ol>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Extensions</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Subvariations</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr >
        <td>8</td>
        <td>Erstellung abbrechen</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th colspan="2">Related Information</th>
</tr>
<tr>
  <th valign="top" align="left">Priority</th>
  <td>1</td>
</tr>
<tr>
  <th valign="top" align="left">Performance</th>
  <td>30s</td>
</tr>
<tr>
  <th valign="top" align="left">Frequency</th>
  <td>Idealerweise gar nicht, zu Beginn der Plattform wahrscheinlich öfters. 1-2 pro Sitzung</td>
</tr>
<tr>
  <th valign="top" align="left">Channels to actors</th>
  <td>interactive (frontend)</td>
</tr>
<tr>
  <th valign="top" align="left">OPEN ISSUES</th>
  <td>
    <ul>
      <li>Datenstruktur offen</li>
      <li>Eigenschaften eines Bestandteils offen</li>
    </ul>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Due Date</th>
  <td>Version 1.0</td>
</tr>
<tr>
  <th valign="top" align="left">Superordinates</th>
  <td>Prozess erstellen</td>
</tr>
<tr>
  <th valign="top" align="left">Subordinates</th>
  <td></td>
</tr>
</table>

# Detailinformationen zu Bestandteil aufrufen

<table>
<tr>
  <th valign="top" align="left">Use Case</th>
  <td>Detailinformationen zu Bestandteil aufrufen</td>
</tr>
<tr>
  <th valign="top" align="left">Goal in Context</th>
  <td>Weitere Informationen zu einem hinzugefügten Bestandteil aufrufen</td>
</tr>
<tr>
  <th valign="top" align="left">Scope & Level</th>
  <td>Primary task</td>
</tr>
<tr>
  <th valign="top" align="left">Preconditions</th>
  <td>Es wurde mindestens ein Bestandteil aus vorhandenen Daten zum Prozess hinzugefügt</td>
</tr>
<tr>
  <th valign="top" align="left">Success End Condition</th>
  <td>Nutzer:in konnte weitere Informationen einsehen</td>
</tr>
<tr>
  <th valign="top" align="left">Failed End Condition</th>
  <td>Es konnten keine Detailinformationen eingesehen werden</td>
</tr>
<tr>
  <th valign="top" align="left">Primary, Secondary Actors</th>
  <td>Nutzer:in, Can I CAI? - Webapp</td>
</tr>
<tr>
  <th valign="top" align="left">Trigger</th>
  <td>Klick auf Bestandteil/Information Button/CTA/Icon</td>
</tr>
<tr>
  <th valign="top" align="left">Description</th>
  <td>
    <ol>
      <li>Detailinformationen öffnen wird ausgewählt</li>
      <li>Modal zu Bestandteil öffnet sich</li>
      <li>Informationen zu Hersteller, Kompatibilität, Software/Hardwareversionen, Alternativen werden angezeigt</li>
      <li>Optionen zum melden von Fehlinformationen oder Kontakt zum Hersteller werden angezeigt</li>
      <li>Modal schließen</li>
    </ol>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Extensions</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr>
        <td>2a</td>
        <td>Es handelt sich um einen eigenen Bestandteil: <br> Eigener Bestandteil Editor wird geöffnet? Selbe wie Detailmodal nur mit veränderbaren Inputs?</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Subvariations</th>
  <td>
  </td>
</tr>
<tr>
  <th colspan="2">Related Information</th>
</tr>
<tr>
  <th valign="top" align="left">Priority</th>
  <td>2</td>
</tr>
<tr>
  <th valign="top" align="left">Performance</th>
  <td>öffnen instant, Interaktion je nachdem wie langer der User braucht </td>
</tr>
<tr>
  <th valign="top" align="left">Frequency</th>
  <td>Wahrscheinlich für jeden Bestandteil</td>
</tr>
<tr>
  <th valign="top" align="left">Channels to actors</th>
  <td>interactive, database/backend/data</td>
</tr>
<tr>
  <th valign="top" align="left">OPEN ISSUES</th>
  <td>
    <ul>
      <li>Datenstruktur</li>
      <li>Datenaggregation</li>
    </ul>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Due Date</th>
  <td>Version 1.0</td>
</tr>
<tr>
  <th valign="top" align="left">Superordinates</th>
  <td></td>
</tr>
<tr>
  <th valign="top" align="left">Subordinates</th>
  <td></td>
</tr>
</table>

# Zusammenfassung der Überprüfung erhalten
<table>
<tr>
  <th valign="top" align="left">Use Case</th>
  <td>Zusammenfassung der Überprüfung erhalten</td>
</tr>
<tr>
  <th valign="top" align="left">Goal in Context</th>
  <td>Bei der Erstellung eines Prozesse eine Zusammenfassung des aktuellen Stands der Kompatibilität anzeigen </td>
</tr>
<tr>
  <th valign="top" align="left">Scope & Level</th>
  <td>Summary/Primary Task</td>
</tr>
<tr>
  <th valign="top" align="left">Preconditions</th>
  <td>Es wurde ein Prozess mit einem Startelement und einem Veröffentlichungselement und beliebig vielen Bestandteilen dazwischen erstellt.</td>
</tr>
<tr>
  <th valign="top" align="left">Success End Condition</th>
  <td>Der Nutzer hat eine sinnvolle Zusammenfassung erhalten</td>
</tr>
<tr>
  <th valign="top" align="left">Failed End Condition</th>
  <td>Es konnte keine Aussagekräftige Zusammenfassung gebildet werden</td>
</tr>
<tr>
  <th valign="top" align="left">Primary, Secondary Actors</th>
  <td>Nutzer:in, Can I CAI? - Webapp</td>
</tr>
<tr>
  <th valign="top" align="left">Trigger</th>
  <td>Automatisch während Nutzer:in seinen Prozess erstellt</td>
</tr>
<tr>
  <th valign="top" align="left">Description</th>
  <td>
    <ol>
      <li>Nutzer erstellt/verändert Prozess</li>
      <li>Zusammenfassung wird permanent angezeigt</li>
      <li>Bei Änderungen wird Zusammenfassung aktualisiert</li>
      <li>Zusammenfassung zeigt Kompatibilität des Prozesses an</li>
      <li>Nutzer:in kann von Zusammenfassungselement aus Prozess teilen</li>
    </ol>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Extensions</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr>
        <td>1a</td>
        <td>Prozess erfüllt nicht die erforderlichen Bedingungen für eine Zusammenfassung: <br> Es wird ein Hinweis angezeigt, dass entsprechende Bestandteile hinzugefügt werden müssen</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Subvariations</th>
  <td>
    <table>
    </table>
  </td>
</tr>
<tr>
  <th colspan="2">Related Information</th>
</tr>
<tr>
  <th valign="top" align="left">Priority</th>
  <td>2</td>
</tr>
<tr>
  <th valign="top" align="left">Performance</th>
  <td>0s</td>
</tr>
<tr>
  <th valign="top" align="left">Frequency</th>
  <td>Bei jeder Änderung des Prozesses, bei jeder Session, permanent sichtbar</td>
</tr>
<tr>
  <th valign="top" align="left">Channels to actors</th>
  <td>automatic element, based on interactions in other parts</td>
</tr>
<tr>
  <th valign="top" align="left">OPEN ISSUES</th>
  <td>
    <ul>
      <li>Datenstruktur</li>
      <li>Bestimmung gesamter Kompatibilität</li>
    </ul>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Due Date</th>
  <td>Version 1.0</td>
</tr>
<tr>
  <th valign="top" align="left">Superordinates</th>
  <td>Prozess erstellen</td>
</tr>
<tr>
  <th valign="top" align="left">Subordinates</th>
  <td></td>
</tr>
</table>

# Einem Prozess einen Namen geben

<table>
<tr>
  <th valign="top" align="left">Use Case</th>
  <td>Einem Prozess einen Name geben</td>
</tr>
<tr>
  <th valign="top" align="left">Goal in Context</th>
  <td>Nutzer:innen müssen einen Prozess einen Namen geben können, um diese sinnvoll speichern und teilen zu können.</td>
</tr>
<tr>
  <th valign="top" align="left">Scope & Level</th>
  <td>Subfunction</td>
</tr>
<tr>
  <th valign="top" align="left">Preconditions</th>
  <td>Der Nutzer ist im Prozess Editor/Checker der webapp</td>
</tr>
<tr>
  <th valign="top" align="left">Success End Condition</th>
  <td>Dem Prozess konnte ein Name zugeordnet werden</td>
</tr>
<tr>
  <th valign="top" align="left">Failed End Condition</th>
  <td>Dem Prozess konnte kein Name zugeordnet werden</td>
</tr>
<tr>
  <th valign="top" align="left">Primary, Secondary Actors</th>
  <td>Nutzer:in, Can I CAI? - Webapp</td>
</tr>
<tr>
  <th valign="top" align="left">Trigger</th>
  <td>Nutzer interagiert mit Bereich zum Namen ändern, Nutzer möchte Prozess ohne Namen speichern</td>
</tr>
<tr>
  <th valign="top" align="left">Description</th>
  <td>
    <ol>
      <li>Input für Namen wird fokussiert und highlighted</li>
      <li>Nutzer:in gibt Namen für Prozess ein</li>
      <li>Nutzer:in bestätigt Eingabe</li>
      <li>Prozessname wird flüchtig in der Datenhaltung der Webapp gespeichert</li>
    </ol>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Extensions</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr>
        <td>4a</td>
        <td>Eingabe des Names wurde durch speicher Intention getriggert: <br> Prozess wird mit neuem Name gespeichert</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Subvariations</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr >
        <td>3</td>
        <td>Eingabe wird abgebrochen, Name verworfen</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th colspan="2">Related Information</th>
</tr>
<tr>
  <th valign="top" align="left">Priority</th>
  <td>3</td>
</tr>
<tr>
  <th valign="top" align="left">Performance</th>
  <td>10s</td>
</tr>
<tr>
  <th valign="top" align="left">Frequency</th>
  <td>Einmal pro Prozess, ggf. mit Änderung des Namens mehrmals</td>
</tr>
<tr>
  <th valign="top" align="left">Channels to actors</th>
  <td>interactive frontend</td>
</tr>
<tr>
  <th valign="top" align="left">OPEN ISSUES</th>
  <td>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Due Date</th>
  <td>Version 1.0</td>
</tr>
<tr>
  <th valign="top" align="left">Superordinates</th>
  <td>Prozess speichern (lokal), Prozess teilen</td>
</tr>
<tr>
  <th valign="top" align="left">Subordinates</th>
  <td></td>
</tr>
</table>

# Prozess speichern

<table>
<tr>
  <th valign="top" align="left">Use Case</th>
  <td>Prozess speichern</td>
</tr>
<tr>
  <th valign="top" align="left">Goal in Context</th>
  <td>Einen erstellten Prozess lokal im local Storage speichern, um ihn später erneut aufrufen zu können</td>
</tr>
<tr>
  <th valign="top" align="left">Scope & Level</th>
  <td>Primary task</td>
</tr>
<tr>
  <th valign="top" align="left">Preconditions</th>
  <td>Es wurde ein valider Prozess erstellt und ein Name vergeben</td>
</tr>
<tr>
  <th valign="top" align="left">Success End Condition</th>
  <td>Der Prozess wurde erfolgreich im localStorage des/der Nutzer:in gespeichert</td>
</tr>
<tr>
  <th valign="top" align="left">Failed End Condition</th>
  <td>Der Prozess konnte nicht gespeichert werden und könnte verloren gehen.</td>
</tr>
<tr>
  <th valign="top" align="left">Primary, Secondary Actors</th>
  <td>Nutzer:in, Can I CAI? - Webapp, Local storage des/der Nutzer:in</td>
</tr>
<tr>
  <th valign="top" align="left">Trigger</th>
  <td>Click auf speichern Button</td>
</tr>
<tr>
  <th valign="top" align="left">Description</th>
  <td>
    <ol>
      <li>Die Daten zum rekonstruieren eines Prozesses werden lokal gespeichert</li>
      <li>Prozess selber wird als item gespeichert und mit Referenz zu diesem in einem Übersichtseintrag gespeichert</li> 
      <li>Der/Die Nutzer:in enthält Information über den Ausgang des Prozesses</li>
    </ol>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Extensions</th>
  <td>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Subvariations</th>
  <td>
  </td>
</tr>
<tr>
  <th colspan="2">Related Information</th>
</tr>
<tr>
  <th valign="top" align="left">Priority</th>
  <td>2</td>
</tr>
<tr>
  <th valign="top" align="left">Performance</th>
  <td><1s</td>
</tr>
<tr>
  <th valign="top" align="left">Frequency</th>
  <td>Gar nicht bis mehrere mal, je nach Nutzerverhalten</td>
</tr>
<tr>
  <th valign="top" align="left">Channels to actors</th>
  <td>interactive, localStorage</td>
</tr>
<tr>
  <th valign="top" align="left">OPEN ISSUES</th>
  <td>
    <ul>
      <li>Dateistruktur gespeichert/geteilte Prozesse</li>
    </ul>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Due Date</th>
  <td>Version 1.0</td>
</tr>
<tr>
  <th valign="top" align="left">Superordinates</th>
  <td></td>
</tr>
<tr>
  <th valign="top" align="left">Subordinates</th>
  <td>Einem Prozess einen Namen geben</td>
</tr>
</table>

# Prozess teilen

<table>
<tr>
  <th valign="top" align="left">Use Case</th>
  <td>Prozess teilen</td>
</tr>
<tr>
  <th valign="top" align="left">Goal in Context</th>
  <td>Einen erstellten Prozess persistent in einer DB speichern, um diesen mit einen Link teilen zu können</td>
</tr>
<tr>
  <th valign="top" align="left">Scope & Level</th>
  <td>Primary Task</td>
</tr>
<tr>
  <th valign="top" align="left">Preconditions</th>
  <td>Es existiert ein korrekter Prozess, welcher einen Namen hat</td>
</tr>
<tr>
  <th valign="top" align="left">Success End Condition</th>
  <td>Der Prozess wurde in der DB gespeichert und der User erhält einen Link um diesen zu teilen</td>
</tr>
<tr>
  <th valign="top" align="left">Failed End Condition</th>
  <td>Der Prozess konnte nicht gespeichert werden und kann somit auch nicht geteilt werden.</td>
</tr>
<tr>
  <th valign="top" align="left">Primary, Secondary Actors</th>
  <td>Nutzer:in, Can I CAI? - Webapp, Backend</td>
</tr>
<tr>
  <th valign="top" align="left">Trigger</th>
  <td>"Teilen" Button/CTA</td>
</tr>
<tr>
  <th valign="top" align="left">Description</th>
  <td>
    <ol>
      <li>Nutzer:in klickt auf Teilen button</li>
      <li>Aktuelle Prozessdaten werden an das Backend gesendet</li>
      <li>Backend speichert Prozess in DB</li>
      <li>Backend sendet ID des Prozesses zurück</li>
      <li>Modal mit Link zum geteilten Prozess wird angezeigt</li>
      <li>Nutzer:in kann den Link direkt kopieren oder per Klick in die Zwischenablage speichern</li>
      <li>Nutzer:in kann Modal schließen</li>
      <li>Nutzer:in teilt Link</li>
    </ol>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Extensions</th>
  <td>
    <table>
    </table>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Subvariations</th>
  <td>
    <table>
    </table>
  </td>
</tr>
<tr>
  <th colspan="2">Related Information</th>
</tr>
<tr>
  <th valign="top" align="left">Priority</th>
  <td>3</td>
</tr>
<tr>
  <th valign="top" align="left">Performance</th>
  <td><1s</td>
</tr>
<tr>
  <th valign="top" align="left">Frequency</th>
  <td>Am Ende der Prozesserstellung</td>
</tr>
<tr>
  <th valign="top" align="left">Channels to actors</th>
  <td>interactive, backend</td>
</tr>
<tr>
  <th valign="top" align="left">OPEN ISSUES</th>
  <td>
    <ul>
      <li>Dateistruktur gespeichert/geteilte Prozesse</li>
    </ul>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Due Date</th>
  <td>Version 1.0</td>
</tr>
<tr>
  <th valign="top" align="left">Superordinates</th>
  <td></td>
</tr>
<tr>
  <th valign="top" align="left">Subordinates</th>
  <td>Geteilten Prozess aufrufen, Einem Prozess einen Namen geben</td>
</tr>
</table>

# Geteilten Prozess aufrufen

<table>
<tr>
  <th valign="top" align="left">Use Case</th>
  <td>Geteilten Prozess aufrufen</td>
</tr>
<tr>
  <th valign="top" align="left">Goal in Context</th>
  <td>Einen geteilten Prozess per Link aufrufen und in der Webapp angezeigt bekommen</td>
</tr>
<tr>
  <th valign="top" align="left">Scope & Level</th>
  <td>Primary task</td>
</tr>
<tr>
  <th valign="top" align="left">Preconditions</th>
  <td>Nutzer:in erhält einen validen Link mit einem geteilten Prozess</td>
</tr>
<tr>
  <th valign="top" align="left">Success End Condition</th>
  <td>Der Prozess kann im Browser des Users rekonstruiert werden und wird angezeigt</td>
</tr>
<tr>
  <th valign="top" align="left">Failed End Condition</th>
  <td>Der geteilte Prozess konnte nicht aufgerufen oder rekonstruiert werden.</td>
</tr>
<tr>
  <th valign="top" align="left">Primary, Secondary Actors</th>
  <td>Nutzer:in, Can I CAI? - Webapp, Backend</td>
</tr>
<tr>
  <th valign="top" align="left">Trigger</th>
  <td>Link mit geteiltem Prozess wird geöffnet</td>
</tr>
<tr>
  <th valign="top" align="left">Description</th>
  <td>
    <ol>
      <li>User öffnet link mit geteiltem Prozess</li>
      <li>Prozess wird geladen</li>
      <li>Prozessdaten werden rekonstruiert</li>
      <li>Prozess wird angezeigt</li>
    </ol>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Extensions</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr>
        <td>2a</td>
        <td>Prozess kann nicht gefunden werden: <br> Fehlermeldung an User</td>
      </tr>
      <tr>
        <td>3a</td>
        <td>Prozess kann im Frontend nicht geparsed werden: <br>
        Fehlermeldung an User</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Subvariations</th>
  <td>
    <table>
    </table>
  </td>
</tr>
<tr>
  <th colspan="2">Related Information</th>
</tr>
<tr>
  <th valign="top" align="left">Priority</th>
  <td>3</td>
</tr>
<tr>
  <th valign="top" align="left">Performance</th>
  <td><1s</td>
</tr>
<tr>
  <th valign="top" align="left">Frequency</th>
  <td>Einmal wenn der Link aufgerufen wird, Link wir womöglich mehrmals aufgerufen</td>
</tr>
<tr>
  <th valign="top" align="left">Channels to actors</th>
  <td>URL, interactive, backend</td>
</tr>
<tr>
  <th valign="top" align="left">OPEN ISSUES</th>
  <td>
    <ul>
      <li>Dateistruktur gespeichert/geteilte Prozesse</li>
      <li>REST API Definition</li>
    </ul>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Due Date</th>
  <td>Version 1.0</td>
</tr>
<tr>
  <th valign="top" align="left">Superordinates</th>
  <td>Prozess teilen</td>
</tr>
<tr>
  <th valign="top" align="left">Subordinates</th>
  <td>Einem Prozess einen Namen geben</td>
</tr>
</table>

# Lokal gespeicherten Prozess öffnen

<table>
<tr>
  <th valign="top" align="left">Use Case</th>
  <td>Lokal gespeicherten Prozess öffnen</td>
</tr>
<tr>
  <th valign="top" align="left">Goal in Context</th>
  <td>Einen lokal gespeicherten Prozess aus dem local storage laden und in der webapp anzeigen</td>
</tr>
<tr>
  <th valign="top" align="left">Scope & Level</th>
  <td>Primary Task</td>
</tr>
<tr>
  <th valign="top" align="left">Preconditions</th>
  <td>Es existiert mindestens ein gespeicherter Prozess im Localstorage</td>
</tr>
<tr>
  <th valign="top" align="left">Success End Condition</th>
  <td>Der Prozess konnte erfolgreich geladen und dargestellt werden</td>
</tr>
<tr>
  <th valign="top" align="left">Failed End Condition</th>
  <td>Der Prozess konnte nicht geladen oder dargestellt werden</td>
</tr>
<tr>
  <th valign="top" align="left">Primary, Secondary Actors</th>
  <td>Nutzer:in, Can I CAI? - Webapp</td>
</tr>
<tr>
  <th valign="top" align="left">Trigger</th>
  <td>Klick auf ein gespeicherten Prozess</td>
</tr>
<tr>
  <th valign="top" align="left">Description</th>
  <td>
    <ol>
      <li>Prozess aus localstorage laden</li>
      <li>...</li>
    </ol>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Extensions</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr>
        <td>1a</td>
        <td>condition causing branching: <br> action or name of sub.use case</td>
      </tr>
      <tr>
        <td>2</td>
        <td>...</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Subvariations</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr >
        <td>1</td>
        <td>list of variations</td>
      </tr>
      <tr>
        <td>2</td>
        <td>...</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th colspan="2">Related Information</th>
</tr>
<tr>
  <th valign="top" align="left">Priority</th>
  <td>how critical to your system / organization</td>
</tr>
<tr>
  <th valign="top" align="left">Performance</th>
  <td>the amount of time this use case should take</td>
</tr>
<tr>
  <th valign="top" align="left">Frequency</th>
  <td>how often it is expected to happen</td>
</tr>
<tr>
  <th valign="top" align="left">Channels to actors</th>
  <td>e.g. interactive, static files, database, timeouts</td>
</tr>
<tr>
  <th valign="top" align="left">OPEN ISSUES</th>
  <td>
    <ul>
      <li>list of issues awaiting decision affecting this use case</li>
    </ul>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Due Date</th>
  <td>date or release needed</td>
</tr>
<tr>
  <th valign="top" align="left">...any other management information...</th>
  <td>...as needed</td>
</tr>
<tr>
  <th valign="top" align="left">Superordinates</th>
  <td>optional, name of use case(s) that includes this one</td>
</tr>
<tr>
  <th valign="top" align="left">Subordinates</th>
  <td>optional, depending on tools, links to sub.use cases</td>
</tr>
</table>

# Lokal gespeicherte Prozesse anzeigen

<table>
<tr>
  <th valign="top" align="left">Use Case</th>
  <td>the name is the goal as a short active verb phrase</td>
</tr>
<tr>
  <th valign="top" align="left">Goal in Context</th>
  <td>a longer statement of the goal in context if needed</td>
</tr>
<tr>
  <th valign="top" align="left">Scope & Level</th>
  <td>what system is being considered black box under design <br> one of : Summary, Primary Task, Subfunction</td>
</tr>
<tr>
  <th valign="top" align="left">Preconditions</th>
  <td>what we expect is already the state of the world</td>
</tr>
<tr>
  <th valign="top" align="left">Success End Condition</th>
  <td>the state of the world upon successful completion</td>
</tr>
<tr>
  <th valign="top" align="left">Failed End Condition</th>
  <td>the state of the world if goal abandoned</td>
</tr>
<tr>
  <th valign="top" align="left">Primary, Secondary Actors</th>
  <td>a role name or description for the primary actor <br> other systems relied upon to accomplish use case</td>
</tr>
<tr>
  <th valign="top" align="left">Trigger</th>
  <td>the action upon the system that starts the use case</td>
</tr>
<tr>
  <th valign="top" align="left">Description</th>
  <td>
    <ol>
      <li>step by step actions</li>
      <li>...</li>
    </ol>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Extensions</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr>
        <td>1a</td>
        <td>condition causing branching: <br> action or name of sub.use case</td>
      </tr>
      <tr>
        <td>2</td>
        <td>...</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Subvariations</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr >
        <td>1</td>
        <td>list of variations</td>
      </tr>
      <tr>
        <td>2</td>
        <td>...</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th colspan="2">Related Information</th>
</tr>
<tr>
  <th valign="top" align="left">Priority</th>
  <td>how critical to your system / organization</td>
</tr>
<tr>
  <th valign="top" align="left">Performance</th>
  <td>the amount of time this use case should take</td>
</tr>
<tr>
  <th valign="top" align="left">Frequency</th>
  <td>how often it is expected to happen</td>
</tr>
<tr>
  <th valign="top" align="left">Channels to actors</th>
  <td>e.g. interactive, static files, database, timeouts</td>
</tr>
<tr>
  <th valign="top" align="left">OPEN ISSUES</th>
  <td>
    <ul>
      <li>list of issues awaiting decision affecting this use case</li>
    </ul>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Due Date</th>
  <td>date or release needed</td>
</tr>
<tr>
  <th valign="top" align="left">...any other management information...</th>
  <td>...as needed</td>
</tr>
<tr>
  <th valign="top" align="left">Superordinates</th>
  <td>optional, name of use case(s) that includes this one</td>
</tr>
<tr>
  <th valign="top" align="left">Subordinates</th>
  <td>optional, depending on tools, links to sub.use cases</td>
</tr>
</table>

# Lokal gespeicherten Prozess löschen

<table>
<tr>
  <th valign="top" align="left">Use Case</th>
  <td>the name is the goal as a short active verb phrase</td>
</tr>
<tr>
  <th valign="top" align="left">Goal in Context</th>
  <td>a longer statement of the goal in context if needed</td>
</tr>
<tr>
  <th valign="top" align="left">Scope & Level</th>
  <td>what system is being considered black box under design <br> one of : Summary, Primary Task, Subfunction</td>
</tr>
<tr>
  <th valign="top" align="left">Preconditions</th>
  <td>what we expect is already the state of the world</td>
</tr>
<tr>
  <th valign="top" align="left">Success End Condition</th>
  <td>the state of the world upon successful completion</td>
</tr>
<tr>
  <th valign="top" align="left">Failed End Condition</th>
  <td>the state of the world if goal abandoned</td>
</tr>
<tr>
  <th valign="top" align="left">Primary, Secondary Actors</th>
  <td>a role name or description for the primary actor <br> other systems relied upon to accomplish use case</td>
</tr>
<tr>
  <th valign="top" align="left">Trigger</th>
  <td>the action upon the system that starts the use case</td>
</tr>
<tr>
  <th valign="top" align="left">Description</th>
  <td>
    <ol>
      <li>step by step actions</li>
      <li>...</li>
    </ol>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Extensions</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr>
        <td>1a</td>
        <td>condition causing branching: <br> action or name of sub.use case</td>
      </tr>
      <tr>
        <td>2</td>
        <td>...</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Subvariations</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr >
        <td>1</td>
        <td>list of variations</td>
      </tr>
      <tr>
        <td>2</td>
        <td>...</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th colspan="2">Related Information</th>
</tr>
<tr>
  <th valign="top" align="left">Priority</th>
  <td>how critical to your system / organization</td>
</tr>
<tr>
  <th valign="top" align="left">Performance</th>
  <td>the amount of time this use case should take</td>
</tr>
<tr>
  <th valign="top" align="left">Frequency</th>
  <td>how often it is expected to happen</td>
</tr>
<tr>
  <th valign="top" align="left">Channels to actors</th>
  <td>e.g. interactive, static files, database, timeouts</td>
</tr>
<tr>
  <th valign="top" align="left">OPEN ISSUES</th>
  <td>
    <ul>
      <li>list of issues awaiting decision affecting this use case</li>
    </ul>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Due Date</th>
  <td>date or release needed</td>
</tr>
<tr>
  <th valign="top" align="left">...any other management information...</th>
  <td>...as needed</td>
</tr>
<tr>
  <th valign="top" align="left">Superordinates</th>
  <td>optional, name of use case(s) that includes this one</td>
</tr>
<tr>
  <th valign="top" align="left">Subordinates</th>
  <td>optional, depending on tools, links to sub.use cases</td>
</tr>
</table>

# Alle lokalen Prozesse löschen

<table>
<tr>
  <th valign="top" align="left">Use Case</th>
  <td>the name is the goal as a short active verb phrase</td>
</tr>
<tr>
  <th valign="top" align="left">Goal in Context</th>
  <td>a longer statement of the goal in context if needed</td>
</tr>
<tr>
  <th valign="top" align="left">Scope & Level</th>
  <td>what system is being considered black box under design <br> one of : Summary, Primary Task, Subfunction</td>
</tr>
<tr>
  <th valign="top" align="left">Preconditions</th>
  <td>what we expect is already the state of the world</td>
</tr>
<tr>
  <th valign="top" align="left">Success End Condition</th>
  <td>the state of the world upon successful completion</td>
</tr>
<tr>
  <th valign="top" align="left">Failed End Condition</th>
  <td>the state of the world if goal abandoned</td>
</tr>
<tr>
  <th valign="top" align="left">Primary, Secondary Actors</th>
  <td>a role name or description for the primary actor <br> other systems relied upon to accomplish use case</td>
</tr>
<tr>
  <th valign="top" align="left">Trigger</th>
  <td>the action upon the system that starts the use case</td>
</tr>
<tr>
  <th valign="top" align="left">Description</th>
  <td>
    <ol>
      <li>step by step actions</li>
      <li>...</li>
    </ol>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Extensions</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr>
        <td>1a</td>
        <td>condition causing branching: <br> action or name of sub.use case</td>
      </tr>
      <tr>
        <td>2</td>
        <td>...</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Subvariations</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr >
        <td>1</td>
        <td>list of variations</td>
      </tr>
      <tr>
        <td>2</td>
        <td>...</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th colspan="2">Related Information</th>
</tr>
<tr>
  <th valign="top" align="left">Priority</th>
  <td>how critical to your system / organization</td>
</tr>
<tr>
  <th valign="top" align="left">Performance</th>
  <td>the amount of time this use case should take</td>
</tr>
<tr>
  <th valign="top" align="left">Frequency</th>
  <td>how often it is expected to happen</td>
</tr>
<tr>
  <th valign="top" align="left">Channels to actors</th>
  <td>e.g. interactive, static files, database, timeouts</td>
</tr>
<tr>
  <th valign="top" align="left">OPEN ISSUES</th>
  <td>
    <ul>
      <li>list of issues awaiting decision affecting this use case</li>
    </ul>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Due Date</th>
  <td>date or release needed</td>
</tr>
<tr>
  <th valign="top" align="left">...any other management information...</th>
  <td>...as needed</td>
</tr>
<tr>
  <th valign="top" align="left">Superordinates</th>
  <td>optional, name of use case(s) that includes this one</td>
</tr>
<tr>
  <th valign="top" align="left">Subordinates</th>
  <td>optional, depending on tools, links to sub.use cases</td>
</tr>
</table>

# Template

<table>
<tr>
  <th valign="top" align="left">Use Case</th>
  <td>the name is the goal as a short active verb phrase</td>
</tr>
<tr>
  <th valign="top" align="left">Goal in Context</th>
  <td>a longer statement of the goal in context if needed</td>
</tr>
<tr>
  <th valign="top" align="left">Scope & Level</th>
  <td>what system is being considered black box under design <br> one of : Summary, Primary Task, Subfunction</td>
</tr>
<tr>
  <th valign="top" align="left">Preconditions</th>
  <td>what we expect is already the state of the world</td>
</tr>
<tr>
  <th valign="top" align="left">Success End Condition</th>
  <td>the state of the world upon successful completion</td>
</tr>
<tr>
  <th valign="top" align="left">Failed End Condition</th>
  <td>the state of the world if goal abandoned</td>
</tr>
<tr>
  <th valign="top" align="left">Primary, Secondary Actors</th>
  <td>a role name or description for the primary actor <br> other systems relied upon to accomplish use case</td>
</tr>
<tr>
  <th valign="top" align="left">Trigger</th>
  <td>the action upon the system that starts the use case</td>
</tr>
<tr>
  <th valign="top" align="left">Description</th>
  <td>
    <ol>
      <li>step by step actions</li>
      <li>...</li>
    </ol>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Extensions</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr>
        <td>1a</td>
        <td>condition causing branching: <br> action or name of sub.use case</td>
      </tr>
      <tr>
        <td>2</td>
        <td>...</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Subvariations</th>
  <td>
    <table>
      <tr>
        <th>Step</th>
        <th>Branching Action</th>
      </tr>
      <tr >
        <td>1</td>
        <td>list of variations</td>
      </tr>
      <tr>
        <td>2</td>
        <td>...</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <th colspan="2">Related Information</th>
</tr>
<tr>
  <th valign="top" align="left">Priority</th>
  <td>how critical to your system / organization</td>
</tr>
<tr>
  <th valign="top" align="left">Performance</th>
  <td>the amount of time this use case should take</td>
</tr>
<tr>
  <th valign="top" align="left">Frequency</th>
  <td>how often it is expected to happen</td>
</tr>
<tr>
  <th valign="top" align="left">Channels to actors</th>
  <td>e.g. interactive, static files, database, timeouts</td>
</tr>
<tr>
  <th valign="top" align="left">OPEN ISSUES</th>
  <td>
    <ul>
      <li>list of issues awaiting decision affecting this use case</li>
    </ul>
  </td>
</tr>
<tr>
  <th valign="top" align="left">Due Date</th>
  <td>date or release needed</td>
</tr>
<tr>
  <th valign="top" align="left">...any other management information...</th>
  <td>...as needed</td>
</tr>
<tr>
  <th valign="top" align="left">Superordinates</th>
  <td>optional, name of use case(s) that includes this one</td>
</tr>
<tr>
  <th valign="top" align="left">Subordinates</th>
  <td>optional, depending on tools, links to sub.use cases</td>
</tr>
</table>
