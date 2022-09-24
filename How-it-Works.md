(Thomas)
Oberflächliches Klassendiagramm
Erläuterung des Sequenzfluss (eventeull Sequenzflussdiagramm)

## Anwendungsfalldiagramm

![Klassendiagramm - Anwendungsfalldiagramm (1)](https://user-images.githubusercontent.com/104866616/192085262-e6ab9b94-4abb-4d8a-8f33-8dea5fee21bb.png)

## Aufbau des Programms

### DataManager und DataLoader
Der zentrale Baustein des Programms ist der DataManger. Hier werden zunächst nach Aufrufen der Funktion init() über den DataLoader alle Daten der Trips, User etc., welche in JSON Files gespeichert sind, geladen, in entsprechende DataFields der Klassen Trip, User etc. umgewandelt und dann in Arrays gespeichert. Außerdem hält sich der DataManger eine Instanz der RiskManager Klasser, über diese erhält er Zugriff auf die Risiken der verschiedenen Daten, zu ihren jeweiligen Sichtbarkeiten und zu den passenden Erklärungs-Strings. Im DataPackege befindet sich je der passende Trip und das Vehicle zu den aktuell abgefragten Daten. Mit diesen lassen sich auch die anderen Informationen finden.
![Klassendiagramm - Copy of Klassendiagramm (1)](https://user-images.githubusercontent.com/104866616/192083206-d1f94e35-ac31-4880-a724-33280237908e.png)

### RiskManager
Der RiskManager verwaltet alles, was mit den verschiedenen Risikostufen und Erklärungstexten zu den verschiedenen Daten zu tun hat. Dazu beinhaltet er ein Array mit allen möglichen Instanzen der Klasse Risk. In jeder Instanz von Risk ist ein DataType und eine Role enthalten. Außerdem sind dort die zum DataType gehörende RiskExplanation, die Sichtbarkeit betrachtet von der enthaltenen Rolle, und das passende RiskLevel. Die RiskExplanation-Klasse stellt einen String mit der Erklärung zu dem Datum bereit, von diesem gibt es je zwei Versionen, eine, falls das Datum sichtbar ist, und eine, falls nicht.
![Klassendiagramm - Copy of Klassendiagramm (3)](https://user-images.githubusercontent.com/104866616/192084669-276c60b7-f32c-4b61-89e2-e3a2d25701ca.png)

### DataFields
Es gibt vier verschieden Kategorien von DataFields: User, Payment, Trip und Vehicle. Jedes DataField kann über eine id identifiziert werden. Dabei kennt jeweils der Trip die ids der zu ihm gehörgien anderen DataFields. Von den Klassen Payment und Vehicle existieren jeweils Unterklassen. So kann zwischen verschiedenen Zahlungsarten und Fahrzeugen differenziert werden. 
![Klassendiagramm - Copy of Klassendiagramm (4)](https://user-images.githubusercontent.com/104866616/192085474-4d35d98b-af67-400e-89ac-89003fb1d1aa.png)

## Erklärung des Sequenzflusses