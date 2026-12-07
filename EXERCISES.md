# Übungen zu 011 - Bean Container (Demo)

Zu diesem Branch gibt es **keine Übung**: Die Trainerin oder der Trainer programmiert hier gemeinsam mit Ihnen live einen
eigenen, einfachen Bean Container. Er heißt „Summer“ (kommt nach Spring) und liegt im Package `summer`.

Wenn Sie mitprogrammieren möchten: Die Stellen im Code sind mit `TODO Demo <Schritt>` markiert, in IntelliJ listet sie
das Tool-Fenster „TODO“ (View → Tool Windows → TODO) der Reihe nach. Den Ablauf der Demo Schritt für Schritt finden Sie
in [`src/main/java/summer/DEMO.md`](src/main/java/summer/DEMO.md).

Am Ende der Demo kann der Container

* Beans per Name und per Typ ausliefern (`getBean(String)`, `getBean(Class)`),
* Beans über ihren Konstruktor erzeugen und deren Abhängigkeiten dabei selbst auflösen,
* die Erzeugungsreihenfolge aus den Abhängigkeiten bestimmen.

Enthält Ihr Repository den Branch `011-beanContainer-exercise`, finden Sie dort die Übung dazu: die Pizza-App auf den
Summer-Container umstellen.
