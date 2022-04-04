## Grundlagen

Bei dem Trainer handelt es sich um einen regulären JavaScript *Express*-Server. 

Als Templating-Engine wurde `Pug` und für Code-Quality `ESLint` verwendet.

Neben dem Server wird eine Oracle-Datenbank zur Ausführung der PLSQL-Statements der Nutzer benötigt (siehe [[Verwendung]]).

## Ordnerstruktur

Grundsätzlich teilt sich die Applikation in eine Hauptkomponente und drei Router für die jeweiligen Sub-Trainer auf. 
Sowohl die Hauptkomponente als auch die Sub-Trainer bestehen jeweils aus einem Router (`app.js` oder `router.js`) in welchem die eigentliche Server-Logik liegt, sowie zugehörigen `Datenbank.js` und `Service.js` Dateien in welchen die Verbindung mit der Datenbank gehändelt wird.

Außerdem gibt es für seitenübergreifende Funktionen, sowie Bilder und zusätzliche (externe-) JavaScript Dateien entsprechende Ordner.

