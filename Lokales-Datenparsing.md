Informationen zur Erfüllung des PoC [Parse data from local files](Proof-of-concepts#parse-data-from-local-files)

***

Da das Projekt opensource sein soll und somit ausstehenden Contributors dazu beitragen sollen, ist ein klassisches CMS mit einer Datenbank nicht geeignet. Denn so sie die gepflegten Daten selber nicht öffentlich und aussenstehende Personen bräuchte erst einmal Zugriff zu dem CMS, um Daten zu ändern und hinzuzufügen. Zudem bräuchte das CMS einen Reviewprozess, der es erlaubt vorgeschlagene Änderungen zu verifizieren und zu übernehmen.

Um der Anforderung, dass die Daten auch im Repository vorhanden sein sollen, gerecht zu werden wurden zunächst sogenannte Flatfile CMS-Systeme, also Systeme welche ihre Daten in Form von Dateien in einem Filesystem speichern, anstatt in einer Datenbank, in Betracht gezogen. Unter anderem wurden Systeme wie Kirby, Statamic oder Jekyll untersucht, aber aus folgenden Gründen für nicht geeignet bewertet:

* Kirby kosten Geld
* Öffentlicher Zugang für Contributors schlecht abbildbar
* Feste daten/file strukturen
* Jekyll generiert statische daten, die nicht durchsuchbar sind
* Anforderung des Teilens benötigt sowieso eigenes Backend


Um Daten im repo nach Anforderungen und Vorstellungen pflegen zu können wurde entschieden, diese in Form von Markdown Dateien im Repository zu pflegen, wobei diese Dateien an dem Front-matter Format von Jekyll angelehnt sind, welches es erlaubt auch YAML in einer Markdown datei zu platzieren. Dieser YAML Bereich wird für die strukturierten Informationen einer Kategorie oder einer Komponente genutzt und der eigentliche Markdown Bereich erlaubt das pflegen von individuellen Inhalten.

Diese Markdown files werden mit Hilfe eines eigenen Parsers in eine mongodb populated.
Um die sicherzustellen, dass die Markdown Dateien syntaktisch und semantisch korrekt sind wurde eine Validator erstellt, welcher die Dateien bei jedem Pullrequest überprüft.

=> PoC konnte erfolgreich erfüllt werden.