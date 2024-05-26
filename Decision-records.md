# Daten aus Repository in DB parsen

Date: 2024-05-26

* ## Status
  * Accepted

* ## Context
  * Das Projekt soll opensource sein, dazu müssen die Daten für Bestandteile der Workflows im Repository pflegbar sein. Auf diese Daten muss dann im Frontend zugegriffen werden können. Dabei ist die Frage, ob aus den textuellen Daten im Repository ein großer Blob als Output erstellt werden soll (im Zweifel json), welcher dann im Frontend geladen und durchsucht wird oder das Ganze in eine DB geparsed wird.

* ## Decision
  * Um für eine steigende Anzahl an Daten gerüstet zu sein und im Frontend nicht ein unnötige großes JSON geladen werden muss, bei welchem nur ein Bruchteil der Daten tatsächlich genutzt werden müssten und das Frontend selber diese durchsuchen müsste, werden die textuellen Daten in DB geparsed werden müssen.

* ## Consequences
  * Es muss recherchiert und entschieden werden, welches Format sich für das Vorhaben eignet und wie aus den textuellen Daten robust eine DB befüllt werden kann.

# Template title

Date: 0000-00-00

* ## Status
  * (Accepted|In Discussion|Rejected)

* ## Context
  * tbd

* ## Decision
  * tbd

* ## Consequences
  * tbd