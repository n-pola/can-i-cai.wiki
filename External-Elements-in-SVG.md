Informationen zur Erfüllung des PoC  [External Elements in SVG](Proof-of-concepts#external-elements-in-svg-)

***

Um Bestandteile eines Prozess frei platzieren zu können, um den Mockups gerecht zu werden und es Usern zu ermögliche die Prozessfläche zu Zoomen und zu bewegen (relevant für zukünftige Versionen mit komplexeren Workflows und kleineren Screens) galt es eine geeignete Methode zur Darstellung zu finden. Auf Basis von Erfahrungen aus dem Praxisprojekt wurde festgelegt, dass dies mit der SVG Spezifikation geschehen soll. 

Hierfür galt es herauszufinden, ob es möglich ist, die gestalteten Bestandteil Elemente mit einem akzeptablen Aufwand auf einer SVG Fläche darzustellen. Die SVG Spezifikation bietet eine Element Namens "foreignElement" an, welches es erlaubt Elemente aus einer anderen XML-Spezifikation, in diesem Fall HTML, in SVG darzustellen.

Um zu überprüfen, ob mit dieser Methode die Workflow Element korrekt dargestellt werden können, wurden diese zuerst als Komponente bestehend aus verfügbaren HTML Elementen und CSS Regeln erstellt. Daraufhin wurden diese in ein SVG eingebunden und konnten wie gewünscht dargestellt werden.

Problematisch war jedoch der Fakt, dass dem foreignElement eine genau Größe gegeben werden muss, welche zum Zeitpunkt des mountens nicht bekannt ist. Diese muss dynamisch ermittelt werden oder auf fixen Werten basieren.

=> PoC konnte erfolgreich erfüllt werden.