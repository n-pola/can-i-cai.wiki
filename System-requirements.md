Eine Sammlung von Systemanforderungen, sortiert nach Meilensteinen und Priorität.

## Version 1.0
<table class="table table-bordered table-hover table-condensed">
  <thead>
    <tr>
      <th title="Field #1">ID</th>
      <th title="Field #2">Systemanforderung</th>
      <th title="Field #3">Systembereich</th>
      <th title="Field #4">Priorität</th>
      <th title="Field #5">Abhängig von</th>
      <th title="Field #6">Voraussetzung für</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CIC-SR-1</td>
      <td>Prozess erstellen</td>
      <td>Backend, Daten, Frontend</td>
      <td>P1</td>
      <td>Bestandteil zu Prozess hinzufügen, Bestandteil in Daten erstellen</td>
      <td>
        Prozess speichern (lokal), Prozess teilen, Zusammenfassung der
        Überprüfung, Prozess Editor Fläche Zoomen, Prozess Editor Fläche Bewegen
      </td>
    </tr>
    <tr>
      <td>CIC-SR-2</td>
      <td>Bestandteil zu Prozess hinzufügen</td>
      <td>Backend, Daten, Frontend</td>
      <td>P1</td>
      <td>
        Durchsuchen von Daten nach passenden Bestandteilen, Einen custom
        Bestandteil mit eigenen Infos hinzufügen, Software / Hardwareversion
        abfragen um Kompatibilität festzustellen
      </td>
      <td>
        Parallele Bestandteile hinzufügen, Bestandteil zwischen zwei bestehenden
        hinzufügen, Prozess erstellen, Vorschläge/Kategorien für Bestandteile
        bei hinzufügen anzeigen
      </td>
    </tr>
    <tr>
      <td>CIC-SR-3</td>
      <td>Durchsuchen von Daten nach passenden Bestandteilen</td>
      <td>Backend, Daten, Frontend</td>
      <td>P1</td>
      <td></td>
      <td>Bestandteil zu Prozess hinzufügen</td>
    </tr>
    <tr>
      <td>CIC-SR-4</td>
      <td>Einen custom Bestandteil mit eigenen Infos hinzufügen</td>
      <td>Frontend</td>
      <td>P1</td>
      <td></td>
      <td>Bestandteil zu Prozess hinzufügen</td>
    </tr>
    <tr>
      <td>CIC-SR-5</td>
      <td>
        Software / Hardwareversion abfragen um Kompatibilität festzustellen
      </td>
      <td>Daten, Frontend</td>
      <td>P1</td>
      <td></td>
      <td>Bestandteil zu Prozess hinzufügen</td>
    </tr>
    <tr>
      <td>CIC-SR-7</td>
      <td>Bestandteil in Prozess bearbeiten</td>
      <td>Backend, Daten, Frontend</td>
      <td>P2</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-8</td>
      <td>Bestandteil aus Prozess entfernen</td>
      <td>Frontend</td>
      <td>P1</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-11</td>
      <td>Bestandteil zwischen zwei bestehenden hinzufügen</td>
      <td>Frontend</td>
      <td>P3</td>
      <td>Bestandteil zu Prozess hinzufügen</td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-14</td>
      <td>Gesamten Prozess löschen / clearen</td>
      <td>Frontend</td>
      <td>P2</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-15</td>
      <td>Detailinformationen zu Bestandteil anzeigen</td>
      <td>Daten, Frontend</td>
      <td>P2</td>
      <td></td>
      <td>Maintainer über Fehlinformationen informieren</td>
    </tr>
    <tr>
      <td>CIC-SR-16</td>
      <td>Vorschläge für Alternativen für nicht kompatible Bestandteile</td>
      <td>Daten, Frontend</td>
      <td>P2</td>
      <td>Zusammenfassung der Überprüfung</td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-18</td>
      <td>Maintainer über Fehlinformationen informieren</td>
      <td>Frontend</td>
      <td>P3</td>
      <td>Detailinformationen zu Bestandteil anzeigen</td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-19</td>
      <td>Zusammenfassung der Überprüfung</td>
      <td>Frontend</td>
      <td>P2</td>
      <td>Prozess erstellen</td>
      <td>Vorschläge für Alternativen für nicht kompatible Bestandteile</td>
    </tr>
    <tr>
      <td>CIC-SR-20</td>
      <td>Prozess speichern (lokal)</td>
      <td>Frontend</td>
      <td>P2</td>
      <td>Prozess erstellen, Einem Prozess einen Name vergeben</td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-21</td>
      <td>Prozess teilen</td>
      <td>Backend, Frontend</td>
      <td>P3</td>
      <td>Prozess erstellen</td>
      <td>Geteilten Prozess aufrufen</td>
    </tr>
    <tr>
      <td>CIC-SR-22</td>
      <td>Geteilten Prozess aufrufen</td>
      <td>Backend, Frontend</td>
      <td>P3</td>
      <td>Prozess teilen</td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-23</td>
      <td>Bestandteil in Daten erstellen</td>
      <td>Daten, Repository</td>
      <td>P1</td>
      <td></td>
      <td>Prozess erstellen</td>
    </tr>
    <tr>
      <td>CIC-SR-24</td>
      <td>Bestandteil in Daten bearbeiten</td>
      <td>Daten, Repository</td>
      <td>P1</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-25</td>
      <td>Sprache der Webapp auswählen</td>
      <td>Frontend</td>
      <td>P3</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-28</td>
      <td>CAI Intro/Informationen erhalten</td>
      <td>Frontend</td>
      <td>P3</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-29</td>
      <td>Einem Prozess einen Name vergeben</td>
      <td>Frontend</td>
      <td>P3</td>
      <td></td>
      <td>
        Prozess speichern (lokal), Name von lokal gespeichertem Prozess ändern
      </td>
    </tr>
    <tr>
      <td>CIC-SR-30</td>
      <td>Contribution guide</td>
      <td>Repository</td>
      <td>P3</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-32</td>
      <td>Lokal gespeicherten Prozess öffnen</td>
      <td>Frontend</td>
      <td>P2</td>
      <td>Lokal gespeicherte Prozesse anzeigen</td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-33</td>
      <td>Lokal gespeicherte Prozesse anzeigen</td>
      <td>Frontend</td>
      <td>P2</td>
      <td></td>
      <td>
        Lokal gespeicherten Prozess öffnen, Lokal gespeicherten Prozess löschen
      </td>
    </tr>
    <tr>
      <td>CIC-SR-34</td>
      <td>Lokal gespeicherten Prozess löschen</td>
      <td>Frontend</td>
      <td>P3</td>
      <td>Lokal gespeicherte Prozesse anzeigen</td>
      <td>Alle lokalen Prozesse löschen</td>
    </tr>
    <tr>
      <td>CIC-SR-35</td>
      <td>Alle lokalen Prozesse löschen</td>
      <td>Frontend</td>
      <td>P3</td>
      <td>Lokal gespeicherten Prozess löschen</td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-36</td>
      <td>Prozess Editor Fläche Zoomen</td>
      <td>Frontend</td>
      <td>P2</td>
      <td>Prozess erstellen</td>
      <td>Zoom buttons</td>
    </tr>
    <tr>
      <td>CIC-SR-37</td>
      <td>Prozess Editor Fläche Bewegen</td>
      <td>Frontend</td>
      <td>P2</td>
      <td>Prozess erstellen</td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-40</td>
      <td>Name von lokal gespeichertem Prozess ändern</td>
      <td>Frontend</td>
      <td>P3</td>
      <td>Einem Prozess einen Name vergeben</td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-41</td>
      <td>Impressum</td>
      <td>Frontend</td>
      <td>P3</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-42</td>
      <td>Datenschutzerklärung</td>
      <td>Frontend</td>
      <td>P3</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-43</td>
      <td>Cookie Banner wegen localStorage?</td>
      <td>Frontend</td>
      <td>P3</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-44</td>
      <td>Toast messages zur Kommunikation mit dem/der Nutzer:in</td>
      <td>Frontend</td>
      <td>P2</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-46</td>
      <td>Vorschläge/Kategorien für Bestandteile bei hinzufügen anzeigen</td>
      <td>Frontend</td>
      <td>P3</td>
      <td>Bestandteil zu Prozess hinzufügen</td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-47</td>
      <td>Transformation der Editorfläche resetten</td>
      <td>Frontend</td>
      <td>P3</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>


## Version 2.0

<table class="table table-bordered table-hover table-condensed">
  <thead>
    <tr>
      <th title="Field #1">ID</th>
      <th title="Field #2">Systemanforderung</th>
      <th title="Field #3">Systembereich</th>
      <th title="Field #4">Priorität</th>
      <th title="Field #5">Abhängig von</th>
      <th title="Field #6">Voraussetzung für</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CIC-SR-6</td>
      <td>Parallele Bestandteile hinzufügen</td>
      <td>Frontend</td>
      <td></td>
      <td>Bestandteil zu Prozess hinzufügen</td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-9</td>
      <td>Mehrere Bestandteile auf einmal löschen</td>
      <td>Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-10</td>
      <td>Mehrere Bestandteile auswählen</td>
      <td>Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-12</td>
      <td>Prozess in Phasen aufteilen (visuell)</td>
      <td>Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-17</td>
      <td>Hersteller kontaktieren</td>
      <td>Daten, Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-27</td>
      <td>Tutorial zur Webapp</td>
      <td>Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-31</td>
      <td>Sammeln von fehlerhaften Suchen für Maintainer</td>
      <td>Backend, Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-38</td>
      <td>Paginierung der Ergebnisse bei Bestandteil suche</td>
      <td>Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-39</td>
      <td>Bestandteil kopieren/duplizieren</td>
      <td>Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-45</td>
      <td>Time to live für geteilte Prozesse in DB</td>
      <td>Backend, Daten</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-48</td>
      <td>Mobile Version</td>
      <td>Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-49</td>
      <td>Vertikaler Workflow je nach Auflösung</td>
      <td>Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-50</td>
      <td>Mobile Summary</td>
      <td>Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-51</td>
      <td>High Contrast mode</td>
      <td>Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-52</td>
      <td>Bestandteile können Plugins haben</td>
      <td>Backend, Daten, Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-53</td>
      <td>Zoom buttons</td>
      <td>Frontend</td>
      <td>P3</td>
      <td>Prozess Editor Fläche Zoomen</td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-56</td>
      <td>Additional Info in allen Sprachen</td>
      <td>Daten, Backend, Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>CIC-SR-57</td>
      <td>Aktionen Rückgängig machen/wiederholen (strg + z)</td>
      <td>Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

## Version X
<table class="table table-bordered table-hover table-condensed">
  <thead>
    <tr>
      <th title="Field #1">ID</th>
      <th title="Field #2">Systemanforderung</th>
      <th title="Field #3">Systembereich</th>
      <th title="Field #5">Priorität</th>
      <th title="Field #6">Abhängig von</th>
      <th title="Field #7">Voraussetzung für</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CIC-SR-26</td>
      <td>Bild auf C2PA Daten überprüfen, um Workflow zu bestätigen</td>
      <td>Frontend</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
