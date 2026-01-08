## 1. Allgemein: GitHub-Projekt in SonarCloud integrieren
**Schritte zur erfolgreichen Integration**
- Projekt auf SonarCloud anlegen und mit dem GitHub Repo verbinden
- Dies ermöglicht, dass alle Commits und Pull Requests automatisch analysiert werden.
- Erstellung der Datei sonar-project.properties im Repository-Root: Hier werden Projektschlüssel,
Organisation, Source-/Test-Pfade und weitere Einstellungen zentral hinterlegt

**Konfiguration der GitHub Actions Pipeline**
- Coverage-Bericht (coverage.xml) wird nach Testausführung erzeugt (z.B. mit pytest-cov)
- SonarCloud-Scan wird anschließend als eigener Schritt gestartet

**SonarCloud-Token generieren und als Secret in GitHub speichern**
- Ein persönlicher Token von SonarCloud wird als Secret SONAR_TOKEN im GitHub-Repository hinterlegt,
damit die Analyse authentisiert abläuft.

**Vorteile dieser Maßnahme**
- Transparenz: Codequalität, Testabdeckung und Schwachstellen werden kontinuierlich sichtbar und nachvollziehbar.
- Schnelles Feedback: Fehler und Verbesserungen werden früh erkannt und können gezielt angegangen werden.
- Automatisierung: Die Pipeline prüft automatisch bei jedem Push, so dass manuelle CodeReviews effizienter werden.
- Teamorientierung: Alle Teammitglieder profitieren von konsistenten Qualitätsstandards und automatischem PR-Feedback.

Link: https://sonarcloud.io/component_measures?id=jacque-schu_MSE_eVote

## 2: Test Coverage erweitern und Code Coverage verbessern 
Diese Aufgabe ist noch fortlaufend und wird nachfolgend ergänzt, da wir zum Zeitpunkt des Schreibens dieses Dokuments (16.11.2025) noch in größeren, aktiven Änderungen im Code arbeiten. Wir werden dies schnellstmöglich, spätestens aber im nächsten Aufgabenblatt ergänzen. 

## 3: Technical Debt und Regelverletzungen mit LLM analysieren 
Für die Analyse wurde wie bereits beschrieben zum einen SonarQube als Plugin in Pycharm installiert und zum anderen das GitHub-Projekt mit der SonarQube Cloud verbunden. 
Die Analyse durch SonarQube hat 14 Issues (Stand 17.11.25) ergeben, die mit einem Aufwand von 1h 23min behoben werden können. Die 14 Issues werden kategorisiert und verschiedenen Schweregraden zugeordnet. 
**Software quality: **
1. Security (1): Es gibt ein Problem, das die Sicherheit des Codes betrifft (z. B. ein potenzielles Sicherheitsrisiko wie SQL-Injection, unsicherer Umgang mit Authentifizierung). 
2. Reliability (8): Es gibt acht Probleme, die die Zuverlässigkeit des Codes beeinflussen können (z.B. Fehleranfällige Logik, Ausnahmen, fehlerhafte Bedingungen). 
3. Maintainability (7): Es gibt sieben Probleme, die in den Bereich der Wartbarkeit fallen, also wie gut der Code gepflegt, erweitert oder gelesen werden kann (z. B. duplizierter Code, schlechte Struktur, zu hohe 
Komplexität). 

**Severity:  **
1. Blocker (1): Ein sehr schweres Problem, das sofort behoben werden sollte, da es kritische Fehler, Sicherheit oder Stabilität betrifft. 
2. High (3): Drei schwerwiegende Probleme, die möglichst schnell behoben werden sollten. 
3. Medium (11): Elf Probleme mittlerer Wichtigkeit, die zeitnah bearbeitet werden sollten. 
4. Low (1): Ein leichtes Problem, das weniger dringend behoben werden muss. 
5. Info (0): Keine reinen Hinweis-Einträge ohne Handlungsbedarf. 

**Code attribute: **
1. Consistency (6): Sechs Probleme betreffen die Konsistenz des Codes (uneinheitliche Formatierung, widersprüchliche Namensgebung oder Nutzung verschiedener Methoden für gleiche Aufgaben). 
2. Intentionality (8): Acht Probleme, bei denen die Absicht im Code nicht klar erkennbar oder nachvollziehbar dokumentiert ist (z. B. unklare Funktionen, fehlende Kommentare oder kryptische Logik). 
3. Adaptability/Responsibility (0): Keine Probleme bezüglich Anpassungsfähigkeit (wie leicht sich der Code ändern lässt) oder Verantwortlichkeit (wie sauber Zuständigkeiten und Abgrenzungen im Code sind). 

**Type:** 
1. Bug (6): Es gibt sechs klassische Fehler im Code, die zu falschem Verhalten oder Abstürzen führen können. 
2. Vulnerability (1): Ein potenzielles Sicherheitsproblem, das z. B. Hackerangriffe oder Datenverlust ermöglichen könnte. 
3. Code Smell (7): Sieben „Code Smells“ (ineffiziente, wartungsaufwändige oder schlecht lesbare Stellen, die zwar keinen Fehler erzeugen, aber künftige Probleme nach sich ziehen können) 

**Type Severity:** 
1. Blocker (1): Ein sehr schwerwiegendes Problem, das die Ausführung oder Sicherheit kritisch beeinflusst und sofort gelöst werden sollte. 
2. Critical (3): Drei kritische Issues, die schnell behandelt werden sollten (können z. B. Ausfälle oder größere Schwachstellen verursachen). 
3. Major (9): Neun bedeutende aber nicht sofort kritische Probleme. 
4. Minor (1): Ein kleines oder weniger dringendes Problem. 
5. Info (0): Keine reinen Hinweise ohne Handlungsbedarf.

In SonarQube Cloud ist eine komplette Dokumentation von Issues gegeben. Sie werden kategorisiert, genau benannt, erklärt, warum es sich um eine Regelverletzung handelt, es wird ein Verbesserungsvorschlag aufgezeigt und 
benannt, wie viel Zeit benötigt wird, die Regelverletzung zu beheben. Die aufgezeigten Verbesserungevorschläge können zusätzlich noch mit einem LLM untersucht werden. 

Das LLM Perplexity pro hat dazu folgende Antwort: 
Das Issue und der Lösungsvorschlag auf dem Screenshot zeigen ein typisches Beispiel dafür, wie SonarQube auf ein konkretes Problem im Code aufmerksam macht und zugleich eine sinnvolle Lösung anbietet. 

**Bedeutung des SonarQube-Vorschlags **
1. Problem (Issue): <br>
Die Methode versucht, auf ein Attribut oder eine Methode eines Objekts (data.plot_graph()) zuzugreifen, das möglicherweise den Wert None hat. Das führt in Python zu einem Laufzeitfehler (AttributeError). 
SonarQube erkennt dieses Risiko und meldet eine Verletzung bzgl. Zuverlässigkeit („Reliability“, Medium Severity). 
2. Nicht-konformer Code: <br>
Der alte Code greift ungeprüft auf das Objekt zu: data.plot_graph() # Noncompliant 
Falls data vorher None ist, gibt es einen Fehler. 
3. Konformer Lösungsvorschlag: <br>
Die von SonarQube empfohlene Änderung prüft, ob data nicht None ist, bevor die Methode aufgerufen wird: 
if data is not 
None: data.plot_graph() 
else: print("No data available.") 
So wird der Laufzeitfehler sauber vermieden. 

**Erklärung**: SonarQube liefert im unteren Bereich eine verständliche Erklärung, warum diese Änderung notwendig ist und wie sie funktioniert. Dadurch wird der Code robuster und weniger fehleranfällig. 

**Fazit **
Der gezeigte SonarQube-Vorschlag ist absolut sinnvoll: 
1. Er entspricht den Best Practices für Python und andere Programmiersprachen. 
2.  Das Problem wird korrekt erkannt und die Lösung ist direkt anwendbar. 
3. Auch die Zusatzinfos („Effort“, „Line affected“, „Tags“) machen die Umsetzung einfach planbar. 

Solche Vorschläge von SonarQube verbessern aktiv die Codequalität und sind empfehlenswert umzusetzen, sofern sie zum Kontext und zur Situation im Projekt passen. 

## 4: Frontend-Entwicklung und Erweiterung der Anwendung 
Im weiteren Verlauf wurde für die Aufgabe 4 Frontend-Entwicklung und Erweiterung der Anwendung eine soweit noch simple, aber leicht anpassbare Maske/Startseite erstellt, die sowohl zur Registrierung als auch zur Abstimmung führt. Nach Auswahl „Zur Registrierung“ gelangt man zu einem Formular, um sich zu registrieren. Dies bildet aktuell die Grundlage für weitere Entwicklungen, die wir in sehr naher Zeit vornehmen werden. 

## 5: Reflexion zum Einsatz von Metriken und LLM 
Der gezielte Einsatz eines LLM hat allgemein unseren Entwicklungsprozess spürbar beschleunigt und qualitativ verbessert, weil aus Analyseergebnissen unmittelbar umsetzbare Schritte wurden. Der größte Mehrwert lag in der Übersetzung von Befunden in klare Maßnahmen für Refactoring und Testentwurf wodurch die Umsetzung konsistenter und zielgerichteter erfolgte. Konkret half das LLM, aus auffälligen Stellen im Code sinnvolle Vereinfachungen und 
Modularisierungen abzuleiten, ohne lange Iterationen in der Ideensuche, was die Kluft zwischen Diagnose und Änderung merklich verkleinerte. Für die Qualitätssicherung lieferte das LLM systematische Testideen und Edge Cases für komplexe Funktionen, die die Abdeckung zielgerichtet erhöhten und Regressionen vorbeugten. Wichtig war dennoch eine kritische Prüfung: Vorschläge des LLM wurden nur übernommen, durch Tests belegbar waren und zu bestehenden 
Architekturentscheidungen passten. 

So entstand ein produktiver **Arbeitsmodus**: 
- Erkenntnisse strukturieren, 
- das LLM für Alternativen und Edge Cases nutzen, 
- Änderungen minimalinvasiv umsetzen und sofort über Reviews und Tests absichern. <br>

Insgesamt hat das LLM die Kognitionslast reduziert, Feedbackzyklen verkürzt und das Verständnis über Code vertieft.  
Dennoch ist es uns gemeinsam als Gruppe teils schwergefallen, die schieren Masse an Code zu den jeweiligen Aufgaben jederzeit selber zu verstehen, damit jedes Teammitglied über jede Aufgabe bestmöglich informiert ist.
