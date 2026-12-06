# Übungen zum Kapitel "078 - Recap und Spring Boot kompakt"

In diesem Kapitel schreiben wir **keinen neuen Code**. Die Pizza-App läuft bereits als Spring-Boot-Anwendung: Sie startet
über `SpringApplication.run(...)`, bekommt Webserver, `DataSource` und Thymeleaf per Auto-Konfiguration und liest ihre
Einstellungen aus `application.properties`. Ihre Aufgabe ist es, **herauszufinden, was Boot dabei für Sie tut** — und
wie Sie es beeinflussen.

> **Hinweis:** Im Projekt steckt mehr Code, als wir bisher besprochen haben (JDBC-Repositories, ein Web-Controller mit
> Thymeleaf, Daten-Lader). Sie müssen ihn nicht im Detail verstehen; die Trainerin oder der Trainer gibt Ihnen vorab
> einen kurzen Überblick.

Starten Sie die Anwendung aus der IDE (Klasse `pizza.PizzaApp`) oder per Kommandozeile:

```bash
./mvnw spring-boot:run
# oder
./gradlew bootRun
```

Stellen Sie nach jeder Aufgabe den ursprünglichen Zustand wieder her.

## a) Programmstart lesen

➡️ Starten Sie die Anwendung und lesen Sie das Log von oben nach unten. Finden Sie:

- das aktive Profil (bzw. den Hinweis, dass keines aktiv ist),
- den Port, auf dem der eingebettete Tomcat lauscht,
- die H2-`DataSource`, die Boot angelegt hat,
- die Ausgabe `Using configuration: ...` — von welcher Methode stammt sie, und wann im Lebenszyklus der Bean läuft sie?
- die Tabellen `Products`, `Customers` und `Order placed` — welche Klassen erzeugen sie, und warum laufen sie
  automatisch nach dem Start?

➡️ Öffnen Sie [http://localhost:8080/web/products](http://localhost:8080/web/products) im Browser.

## b) Was steckt in `@SpringBootApplication`?

➡️ Navigieren Sie in der IDE in die Annotation `@SpringBootApplication` an `PizzaApp` (Strg- bzw. Cmd-Klick). Aus welchen
Annotationen setzt sie sich zusammen, und was bewirkt jede davon?

➡️ Warum findet der Component-Scan die Klassen in `pizza.customer`, `pizza.order` und `pizza.product`, aber nicht die in
`src/demo`?

➡️ Wozu dient `@ConfigurationPropertiesScan`? Welche Klasse im Projekt wird dadurch zur Bean?

## c) Auto-Konfiguration sichtbar machen

➡️ Starten Sie die Anwendung mit dem Argument `--debug`:

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments=--debug
# oder
./gradlew bootRun --args='--debug'
```

Im Log erscheint der **Conditions Evaluation Report**.

➡️ Suchen Sie unter **Positive matches** die Auto-Konfiguration für die `DataSource`. Welche Bedingungen waren
erfüllt?

➡️ Suchen Sie unter **Negative matches** den Eintrag `WebMvcAutoConfiguration.ProblemDetailsErrorHandlingConfiguration`.
Welche Bedingung ist nicht erfüllt? Starten Sie die Anwendung zusätzlich mit `--spring.mvc.problemdetails.enabled=true`
und prüfen Sie, wo der Eintrag jetzt steht.

> **Hinweis:** Nach JPA oder Flyway suchen Sie im Report vergeblich. Seit Spring Boot 4 liegt jede Auto-Konfiguration in
> dem Modul ihres Starters; ist der Starter nicht im Build, taucht sie gar nicht erst auf.

## d) `@Conditional` — Boot zieht sich zurück

Die Klasse `LocaleConfig` definiert eine eigene `LocaleResolver`-Bean.

➡️ Finden Sie im Conditions Evaluation Report heraus, was mit Boots eigenem `localeResolver` passiert ist. Welche
Bedingung (`@ConditionalOn...`) sorgt dafür?

➡️ Erklären Sie mit eigenen Worten das Prinzip: Wann gewinnt Ihre Bean, wann die von Boot?

## e) Konfiguration von außen überschreiben

Die Lieferzeit kommt aus `application.properties` (`app.order.delivery-time-in-minutes=12`) und wird über den Record
`OrderProperties` gebunden.

➡️ Überschreiben Sie die Lieferzeit beim Start **per Kommandozeile** auf 30 Minuten
(`--app.order.delivery-time-in-minutes=30`). Prüfen Sie die Ausgabe `Using configuration: ...` und die geschätzte
Lieferzeit in `Order placed`.

➡️ Überschreiben Sie sie stattdessen **per Umgebungsvariable** auf 25 Minuten. Wie muss die Variable heißen? (Stichwort
**Relaxed Binding**: Punkte werden zu `_`, Bindestriche fallen weg, alles in Großbuchstaben.)

➡️ Setzen Sie beides gleichzeitig. Welcher Wert gewinnt, und warum?

➡️ Starten Sie den Webserver auf Port `8081`, ohne eine Datei zu ändern.

## f) Bonus: Paketieren und starten

➡️ Bauen Sie ein ausführbares JAR (`./mvnw package` bzw. `./gradlew bootJar`) und starten Sie es mit `java -jar ...`.
Wo liegt das JAR, und warum braucht es keinen externen Tomcat?
