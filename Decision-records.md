<table>
  <tr>
    <th>2024-07-11</th>
    <th>Type Erklärung</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>In dieser Version der Applikation kann noch keine "Tutorial" implementiert werden. Dennoch sollte es Nutzer möglich sein zu verstehen, was mit den Typen eines Bestandteils gemeint ist.</td>
    </td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Type Erklärung via Modal in custom component dialog und add component dialog einbinden.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Erstellung des Erklärungsmodal, Anpassung der bestehenden Modals</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-07-10</th>
    <th>Komponenten Daten sollten Quelle beinhalten</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>In diesem Projekt werden Informationen zur Kompatibilität von Komponenten mit den CAI/C2PA Standards aus verschiedenen Quellen zusammengetragen. Wenn eine Behauptung aufgestellt wird, ein Produkt sein kompatibel, sollte diese mit einer Referenz zu einer Quelle hinterlegt sein.</td>
    </td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Wenn eine Komponente kompatibel ist, muss sie eine Quelle enthalten oder die Information, dass die Behauptung der Kompatibilität geprüft wurde.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Anpassungen der Daten, Vaildators, Types und Schemas und anzeigen der Quelle/Überprüfung im Frontend</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-06-30</th>
    <th>Keine Select/Move tools auf mobile</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Durch die Touch eingabe ist ein selektieren zwischen move und select tool nicht nötig. Zudem gibt es im mobile design zusätzlich tools, wodurch mehr platz gebraucht wird.</td>
    </td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Mobile keine select/move tools</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Es ändert sich nichts für Nutzer:innen, aber es gibt mehr Platz für weitere tools</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-06-30</th>
    <th>Mobile Version umsetzen</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Eine mobile Version war in der initialen Planung der Systemanforderungen aus zeitlichen Gründen erst für die Version 2 nach der Arbeit vorgesehen.</td>
    </td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Da mobiler Traffic eine zu große Rolle in der Nutzung des Internets spielt, wurde entschieden diese dennoch (soweit wie möglich) umzusetzen. Hierbei sind besonders die Touchinteraktionen zu beachten.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Die Webapp ist auch auf mobilen Geräten nutzbar.</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-06-20</th>
    <th>Component types als array</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Ursprünglich waren die types 'input', 'output' und 'input-output' vorgesehen, um alle Komponenten zu klassifizieren. Hier war die Idee, dass zb Photoshop mit input-output auch beschreibt, dass man in Photoshop Bilder erstellen kann. Jedoch hätte ein CLI Tool auch den type input-output, welches aber einen input braucht um einen Output zu generieren. So war es nicht möglich im Frontend die geeigneten Komponenten anzuzeigen.</td>
    </td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Der Typ einer Komponenten ist ein array aus möglichen Optionen, sodass präziser die Funktion einer Komponente dargestellt werden kann.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Anpassungen in allen Services der Anwendung. Präzisere Daten.</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-06-20</th>
    <th>Category types in parser bestimmen</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Um im Frontend Kategorien anzeigen zu können, welche für einen bestimmte position im Workflow erlaubt sind/sinnvoll sind muss es Information darüber geben, welche Typen die Komponenten einer Kategorie haben. Der erste Ansatz war es, dies via mongodb aggregation pipelines (ähnlich SQL joins) zu aggregieren, was funktioniert, aber eher umständlich ist. Da beim parsen bereits alle Komponenten einmal verarbeitet werden könnte dies bereits hier geschehen.</td>
    </td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Eine Kategorie erhält ein Array von Types, welches beim parsen erstellt wird und nicht erst später via aggregations</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Die Typen sind statisch in der db abrufbar und auch theoretisch filterbar.</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-06-18</th>
    <th>Custom component categories nicht populaten</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Workflows können im localStorage und in der der DB gespeichert werden. Dabei werden jeweils nur die ID zu den Kategorien gespeichert, da diese referenziert werden können und so Daten gespart werden können und immer der aktuellste Stand der Kategorie kommuniziert werden kann. Grundsätzlich kann man diese ID im backend direkt mit der vollen Kategorie "populaten", sodass ein Category object an dessen stelle geliefert wird. Das unterscheidet sich jedoch von dem im local storage gespeicherten Zustand, bei dem nur die ID vorhanden ist. So müsste der reconsturction Prozess zusätzlich angepasst werden.</td>
    </td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Die category wird nicht im Backend popualted für custom components, sodass der reconstrcution prozess für Workflows aus localstorage und aus DB/backend gleich sind.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Das Frontend muss verfügbare Kategorien laden.</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-06-15</th>
    <th>Lokale IDs nicht in URL anzeigen</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Workflows werden im localStorage gespeichert und mit einer uuid versehen. Um diese aufzurufen/zu laden gab es eine Route im Frontend, welche die ID an nimmt und den entsprechenden Workflow lädt/rekonstruiert. Durch das anzeigen in der URL könnte für Nutzer:innen der Eindruck entstehen, dass sie den Link teilen könnten und andere Nutzer:innen diesen dann aufrufen können.</td>
    </td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Die ID sollte bei lokal gespeicherten Versionen nicht in der URL angezeigt werden, um Missverständnisse zu vermeiden.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Nach dem Laden wird wieder auf `/check` weitergeleitet oder das Laden wird vollständig intern durchgeführt</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-06-09</th>
    <th>Persistent IDs in Daten</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>In der initialen Version des Parsers werden die Collection der Komponenten, Kategorien und Hersteller komplett geleert und mit neuen Objekten befüllt. Dabei bekommen diese all eine neue ObjectId von der mongodb zugewiesen. Gespeicherte Workflows verweisen jedoch auf diese Ids. Zudem könnte die Webapp nicht nutzbar sein, wenn ein User während einer neuen Datenausspielung die Webapp nutzt, welchen dann noch auf altes Ids verweist.</td>
    </td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Die IDs werden vom Parser an die Markdown files attached, falls diese noch keine haben, und die gespeicherte ID wird beim nächsten Durchlauf genutzt. Der Validator prüft auch, ob alle files eine _id haben und diese eine valide ObjectId ist.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Komponenten und Kategorien bekommen eindeutige IDs, welche auch zwischen Ausspielungen konsistent bleiben, sodass diese sinnvoll referenziert werden können.</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-06-06</th>
    <th>Individuelle Komponenten und bekannte Komponenten in gespeichertem Workflow trennen</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Im initialen Datenmodell war vorgesehen, dass komplett individuelle Bestandteile und bereits vorhandenen (nur deren ID) in der selben "nodes" property gespeichert werden. Das lässt sich aber nur schwer bis gar nicht in einem Mongoose schema definieren, da dies zwei grundverschiedenen Typen sind.</td>
    </td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Die Bestandteile (Nodes) getrennt voneinander speichern, um die Typen klar definieren und validieren zu können. Die Verbindungen zwischen den Nodes sind in den Edges definiert, also ist das kein Problem.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Types und Schema anpassen, aufwendigerer (de)serialization Prozess im frontend. Besser type safety und daten struktur beim speichern / im backend</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-06-06</th>
    <th>Komponenten eines Workflows als Objekte speichern</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Die Bestandteile eines Workflows (Edges, Nodes, Adjacencies) sollen nach aktuellem Datenmodell im Frontend als JS Maps geführt werden, da diese genau für solche Zwecke gedacht sind. Jedoch lassen sich Maps nicht in JSON parsen (zur Übertragung) oder direkt in der MongoDB speichern. Es ist möglich Maps zu zwei dimensionalen Arrays zu parsen oder in Objekte. In der ersten Iteration waren zwei dimensionale Arrays angedacht, bei denen der erste Wert der Key ist und der zweit Wert die Daten. Jedoch lassen sich solche 2d Arrays sind gut in mongoose schemas definieren/typisieren.</td>
    </td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Beim Speichern und Übertragen von Workflows werden die properties, welche Maps sind, zu Objekten geparsed.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Eindeutig typisierbar in mongoose schemas, besser lesbar für Entwickler. Anpassung der Types</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-06-03</th>
    <th>Eigenes Datenformat/Dataparsing</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Die Daten zu Bestandteilen der Workflows sollen in diesem Projekt im Repository gepflegt werden, um so den Opensource spirit den CAI/C2PA Projekt weiter zu führen. So können andere Contributors Informationen hinzufügen oder aktualisieren. <br> Dabei stellte sich die Frage, ob in Flatfile CMS wie Kirby, Statmic oder Jekyll genutzt werden kann oder ob ein eigenes Fromat/Logik genutzt werden sollte.</td>
    </td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Flatfile CMS Systeme eignen sich zwar grundsätzlich, um Daten im Repository zu verwalten, für Kirby bräuchte man jedoch eine Lizenz, Jekyll erstellt nur statische Daten (und wir brauchen theoretisch bei steigender Datenmenge dynamisch abfragbare Inhalte) und in jedem Fall müsste sowieso noch ein Backend für die Share Funktionalität aufgebaut werden. Zudem führe alle System noch einen gewissen overhead und Abhängigkeit ein. Deswegen wurde sich dafür entschieden, mit Hilfe des aus Jekyll bekannten Front-matter Formats die Bestandteile als Markdown files im Repo zu pflegen und diese mit einen eigenen NodeJS Parser in die Datenbank zu importieren.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Komplette Kontrolle über Prozess, human readable files, präzise eigene Definitionen möglich</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-06-01</th>
    <th>Speichern/Teilen in mobiler Version</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Das die Zusammenfassung des Workflows nicht mehr permanent vollständig angezeigt wird, sondern erst nach einen ausklappen, haben Nutzer:innen keinen dauerhaften Zugriff auf die Share/Save Funktionen</td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Share/Save Funktionen in mobil aus der Zusammenfassung entfernen und als extra funktionen in die Toolbar integrieren.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Share/Save permanent verfügbar</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-06-01</th>
    <th>Löschen von Bestandteilen in der mobilen Version</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Die "löschen" Interaktion an Bestandteilen eines Workflows ist in der Desktopversion an ein Hover event geknüpft. Auf Touch-devices gibt es keine Hover events. Bei jeden Bestandteil das "Löschen" icon anzuzeigen überlädt die Ansicht und wirkt redundant.</td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Einen extra "löschen" modus in den Tools hinzufügen, welcher aktiviert werden kann.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Ein löschen auf mobil ist sinnvoll möglich ohne die Darstellung zu beeinflussen.</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-06-01</th>
    <th>Custom select dropdwon</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>In der Webapp wird es einen Select dropdown geben, welcher idealerweise an das Design der ganzen App angepasst werden soll. Allerdings stellen komplett eigens erstellt Dropdowns immer einen gewissen Aufwand dar und können zu Problemen führen.</td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Es wird der native select dropdown genutzt, um die Barrierefreiheit beizubehalten, den nativen support nicht zu verändern und den Nutzer:innen so ein gewohntes Erlebnis zu vermitteln.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Nur der "Dropdown head" muss erstellt und designed werde, das dropdown selber ist nativ</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-05-31</th>
    <th>Orientierung Workflow Desktop</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>In erster Instanz war der Gedanke, den erstellten Workflow von links nach rechts anzuzeigen, entlang der Leserichtung westlicher Nutzer. Allerdings entsteht so im aktuellen Status sehr viel Whitespaces und der Workflow kollidiert schnell mit einem Zusammenfassungselement am rechten Bildrand.</td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>In dieser Version wird der Workflow in der Desktop Ansicht auch vertikal dargestellt, um so Kollidierung zu vermeiden und die Fläche besser nutzen zu können. Zudem kann diese Darstellung so direkt für eine mobile Version genutzt werden. Wenn in Version 2.0 parallel Workflows gebaut werden sollen, gilt es diese Entscheidung zu überdenken.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Bessere Darstellung, Workflow universell auch für mobil einsetzbar</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-05-31</th>
    <th>Parallele / Lineare Workflows</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Es wäre wünschenswert, wenn Nutzer:innen workflows erstellen können, bei denen es zum Beispiel am Anfang mehrere Kameras gibt oder in dem ein Schritt mit zwei unterschiedlichen Sofwares dargestellt werden kann. Allerdings steigt dadurch die Komplexität des Designs, der Daten und der Umsetzung stark an.</td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Feature für eine Version 2.0, in der ersten Version werden nur linear Workflows supported</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>-</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-05-31</th>
    <th>Verfügbare Sprachen</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Die Webapp soll grundsätzlich in verschiedenen Sprachen vorhanden sein. Das ist beim Design und der Umsetzung zu beachten. Viele Sprachen zu pflegen ist zeitaufwendig und nicht im Fokus des Projekts.</td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Frontend mit Internationalization vorbereiten, primär erstmal Englisch, wenn überhaupt noch Deutsch dazu</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Ready for i18n, aber überschaubarer Aufwand</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-05-30</th>
    <th>Aggregieren von Smartphonedaten</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Ähnlich wie bei allgemeiner Software und Kameras ist es praktisch nicht möglich einen Überblick über alle Smartphone Modelle zu erhalten. Dennoch sind Smartphones laut Interviews ein großer Bestandteil der Workflows.</td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Smartphones werden nur per Betriebssystem (nur IOS und Android) gepflegt und es werden Apps für die Systeme gelistet, da aktuell kein nativer Support vorhanden ist.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Recherche von Apps, Betriebssysteme in Kategorie "Smartphone" pflegen</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-05-30</th>
    <th>Aggregation von Daten (Umfang)</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Alle Kameras auf dem Markt und alle möglichen Softwares zu aggregieren und zu pflegen ist praktisch unmöglich, besonders in dem gegebene Zeitrahmen. Zudem ist die Menge an aktuell kompatiblen Bestandteilen deutlich geringen als die Menge an nicht kompatiblen, wodurch es sich lohnt gezielt diese zu berücksichtigen.</td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>In der App werden nur aktuell kompatible Bestandteile gepflegt, alle anderen Bestandteile sind implizit als nicht kompatible anzusehen. Zudem werden gängige Bestandteile aus den Interviews gepflegt, um die Datenbasis etwas zu vergrößern. Um trotzdem einen Workflow aufbauen zu können, sollen Nutzer:innen in der Lage sein eigenen Bestandteile im Frontend hinzuzufügen</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Nutzer:innen müssen eigenen Bestandteile pflegen können, Datenbasis wird präzise sein und Komponenten der Medienschaffenden aus den Interviews abdecken</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-05-30</th>
    <th>Nutzung von Logos</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Das Anzeigen von passenden Icons/Logos/Artikelbildern der Softwareprodukte, Hersteller und Plattformen könnte den Nutzer:innen bei schnellen erkennen eines Workflows helfen. Jedoch ist es rechtlich und Copyright technisch ein Wagnis und zudem potentiell mit mehr Pflegeaufwand verknüpft.</td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Verschiedenen Bestandteile werden lediglich mithilfe von Icons aus einem Iconset symbolisiert, um trotzdem einen visuelle Identifikation zu gewährleisten, aber keinen rechtlichen Gefahren ausgesetzt zu sein.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Passendes Iconset suchen</td>
  </tr>
</table>

<table>
  <tr>
    <th>2024-05-26</th>
    <th>Daten aus Repository in DB parsen</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>Das Projekt soll opensource sein, dazu müssen die Daten für Bestandteile der Workflows im Repository pflegbar sein. Auf diese Daten muss dann im Frontend zugegriffen werden können. Dabei ist die Frage, ob aus den textuellen Daten im Repository ein großer Blob als Output erstellt werden soll (im Zweifel json), welcher dann im Frontend geladen und durchsucht wird oder das Ganze in eine DB geparsed wird.</td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>Um für eine steigende Anzahl an Daten gerüstet zu sein und im Frontend nicht ein unnötige großes JSON geladen werden muss, bei welchem nur ein Bruchteil der Daten tatsächlich genutzt werden müssten und das Frontend selber diese durchsuchen müsste, werden die textuellen Daten in DB geparsed werden müssen.</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>Es muss recherchiert und entschieden werden, welches Format sich für das Vorhaben eignet und wie aus den textuellen Daten robust eine DB befüllt werden kann.</td>
  </tr>
</table>


### Template
<table>
  <tr>
    <th>2024-00-00</th>
    <th>Template</th>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Accepted|In Discussion|Rejected</td>
  </tr>
  <tr>
    <td>Context:</td>
    <td>tbd</td>
  </tr>
  <tr>
    <td>Decision:</td>
    <td>tbd</td>
  </tr>
  <tr>
    <td>Consequences:</td>
    <td>tbd</td>
  </tr>
</table>
