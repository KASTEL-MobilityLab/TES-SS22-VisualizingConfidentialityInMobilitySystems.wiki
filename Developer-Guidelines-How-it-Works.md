## Anwendungsfalldiagramm

![Klassendiagramm - Anwendungsfalldiagramm (2)](https://user-images.githubusercontent.com/104866616/192095008-b050da58-70b5-442c-9baa-3cc2d0e03034.png)

## Aufbau des Programms

### DataManager und DataLoader

Der zentrale Baustein des Programms ist der DataManager. Hier werden zunächst nach Aufrufen der Funktion init() über den DataLoader alle Daten der Trips, User etc., welche in JSON Files gespeichert sind, geladen, in entsprechende DataFields der Klassen Trip, User etc. umgewandelt und dann in Arrays gespeichert. Außerdem hält sich der DataManager eine Instanz der RiskManager Klasse. Über diese erhält er Zugriff auf die Risiken der verschiedenen Daten, auf ihre jeweiligen Sichtbarkeiten und zu den passenden Erklärungs-Strings. Im DataPackage befindet sich jeweils der passende Trip und das passende Vehicle zu den aktuell abgefragten Daten. Mit diesen lassen sich auch die anderen Informationen finden.
![Klassendiagramm - Copy of Klassendiagramm (1)](https://user-images.githubusercontent.com/104866616/192083206-d1f94e35-ac31-4880-a724-33280237908e.png)

### RiskManager

Der RiskManager verwaltet alles, was mit den verschiedenen Risikostufen und Erklärungstexten zu den verschiedenen Daten zu tun hat. Dazu beinhaltet er ein Array mit allen möglichen Instanzen der Klasse Risk. In jeder Instanz von Risk ist ein DataType und eine Role enthalten. Außerdem befindet sich dort die zum DataType gehörende RiskExplanation, die Sichtbarkeit betrachtet von der enthaltenen Rolle, und das passende RiskLevel. Die RiskExplanation-Klasse stellt einen String mit der Erklärung zu dem Datum bereit, von diesem gibt es je zwei Versionen, eine, falls das Datum sichtbar ist, und eine, falls nicht.
![Klassendiagramm - Copy of Klassendiagramm (3)](https://user-images.githubusercontent.com/104866616/192084669-276c60b7-f32c-4b61-89e2-e3a2d25701ca.png)

### DataFields

Es gibt fünf verschieden Kategorien von DataFields: User, Payment, Trip, Vehicle und Company. Jedes DataField kann über eine id identifiziert werden. Dabei kennt jeweils der Trip die ids des zu ihm gehörgien User, Payment und Vehicle. Von den Klassen Payment und Vehicle existieren jeweils Unterklassen. So kann zwischen verschiedenen Zahlungsarten und Fahrzeugen differenziert werden.
![Klassendiagramm - Copy of Klassendiagramm (5)](https://user-images.githubusercontent.com/104866616/192095173-d82ee9a0-c1a9-4a26-98eb-b1c6dc9f0a0f.png)
