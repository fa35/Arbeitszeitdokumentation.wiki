# Arbeitszeitdokumentation
Von Michael Große, Judith Neugebauer und Philipp Leschke
## Kontext
### 3-Schichten
Das Drei-Schichten-Modell ist eine Software-Architektur, die drei unterschiedliche Schichten - die Schicht der Benutzeroberfläche, die Fachkonzeptschicht und eine Datenhaltungsschicht - unterscheidet.
Die Schicht der Benutzeroberfläche bildet die Funktionalität einer grafischen oder textuellen Benutzeroberfläche ab. Auf dieser Schicht wäre auch die Implementation einer API denkbar. Die Aufgabe der Fachkonzeptschicht ist die Realisierung der eigentlichen fachlichen Anforderungen und der entsprechenden Schnittstelle, um auf die darunterliegende Datenhaltungsschicht zugreifen zu können. Die Datenhaltungsschicht trägt die Verantwortung für das Speichern und Laden der Daten.
Die Schichten sind durch Interfaces lediglich lose gekoppelt.
Die Fachkonzeptschicht und die Datenhaltungsschicht können also nicht auf die Schicht der Benutzeroberfläche zugreifen. Keine der beiden Schichten hat explizites Wissen über die Benutzeroberfläche. Umgekehrt hat das UI a priori kein spezifischens Wissen über die darunter liegenden Schichten.
Die Software wird in 3-Schichtenarchitektur implementiert um auf geänderte Anforderungen flexibel reagieren zu können. Ein Teil der Funktionalität der Fachkonzeptschicht wird mit Hilfe des "Decorator" Design-Patterns umgesetzt.

### Das Decorator Entwurfsmuster
Der Zweck des Decorator-Musters ist es eine Klasse um Funktionalität zu erweitern bzw. verändern ohne Unterklassen zu bilden und die öffentliche API der Klasse beizubehalten. Auf diese Art und Weise können voneinander unabhängige Funktionalitäten zu einer Klasse hinzugefügt werden ohne für jede Kombination Unterklassen bilden zu müssen.

Im Allgemeinen besteht diese Klasse aus einer abstrakten Decorator-Basisklasse welche von der zu erweiternden Klasse bzw. Interface erbt und einer Anzahl von konkreten Decorator-Klasses welche von dieser Decorator-Basisklasse erben. Die Basisklasse erhält im Konstruktor eine Instanz der zu erweiternden Klasse und leitet alle Methodenaufrufe an diese Klasse weiter und gibt die entsprechenden Rückgabewerte selbst unverändert zurück. Konkrete Dekoratoren überschreiben dann nur die für sie relevanten Methoden.

Ein verbreitetes Beispiel wäre ein Objekt des GUI welches um einen Rahmen und eine Scrollbar erweitert werden soll. Ohne das Decorator-Muster müssten dafür 4 Unterklassen gebildet werden: Für das Objekt nur mit Scrollbar, für das Objekt mit Scrollbar innerhalb des Rahmens, für das Objekt mit Scrollbar außerhalb des Rahmens und für das Objekt nur mit Rahmen. Mit dem Decorator-Muster lässt sich das mit einem Decorator für "Zeichne einen Rahmen um das Objekt" und "Zeichen eine Scrollbar an das Objekt" lösen.

### Aufgabe der Software
Der Kunde benötigt eine Software um die Arbeitszeiten der Mitarbeiter an bestimmten Projekten abzuspeichern und anzeigen zu lassen.

## konkretes Produkt
### Architektur
#### Übersicht
![](https://github.com/fa35/Arbeitszeitdokumentation/blob/master/doc/Klassendiagramm.png)

#### GUI
![](https://github.com/fa35/Arbeitszeitdokumentation/blob/master/doc/Klassendiagramm_GUI.png)

#### TUI
![](https://github.com/fa35/Arbeitszeitdokumentation/blob/master/doc/Klassendiagramm_TUI.png)

#### Fachkonzeptschicht
![](https://github.com/fa35/Arbeitszeitdokumentation/blob/master/doc/Klassendiagramm_FK.png)

#### Datenhaltungsschicht
![](https://github.com/fa35/Arbeitszeitdokumentation/blob/master/doc/Klassendiagramm_DH.png)

#### Containerklassen und Main-Klasse:
![](https://github.com/fa35/Arbeitszeitdokumentation/blob/master/doc/Klassendiagramm_extra.png)

### User Interfaces
![](https://github.com/fa35/Arbeitszeitdokumentation/blob/master/doc/GUI.png)
![](https://github.com/fa35/Arbeitszeitdokumentation/blob/master/doc/GUI2.png)
![](https://github.com/fa35/Arbeitszeitdokumentation/blob/master/doc/TUI.png)

### Datenhaltungen
Die Datenhaltung ist auf SQL-Basis mit Firebird implementiert. Eine weitere XML-basierte Datenhaltung ist unfertig. Außerdem existiert noch die zu Beginn erstellte Klasse `MockStorage` welche das Interface `IStorage` ebenfalls vollständig implementiert, aber die Daten nicht persistent speichert, sonder nur im Arbeitsspeicher hält.

### Implementation des Design-Patterns im Projekt
In diesem Projekt wurde die Sortierung von Mitarbeitern und Projekten mit dem Decorator Entwurfsmuster umgesetzt. Als abstrakte Basisklasse erbt `AbstractBusinessLogicDecorator` von dem Interface `IBusinessLogic`. Diese Klasse erwartet in ihrem Konstruktor ein Objekt welches ebenfalls `IBusinessLogic` implementiert und es delegiert alle Aufrufe standardmäßig an dieses Objekt.
Von dieser Basisklasse erbt nun wiederum der konkrete Decorator `SortedBusinessLogic`. `SortedBusinessLogic` überschreibt die Methoden `GetEmployees` und `GetProjects`. Zwar leitet es weiterhin die Aufrufe an das dekorierte Objekt weiter, aber es sortiert dessen Rückgabewerte bevor es diese ebenfalls an das aufrufende Objekt zurückgegeben werden.

### Schichtenkommunikation
exemplarisches Sequenzdiagramm
![](https://github.com/fa35/Arbeitszeitdokumentation/blob/master/doc/sequence-diagram-GetEmployees.png)