# 1. Projektziele und Kontext 
## 1.1 Zielsetzung 
Ziel des Projekts ist die Entwicklung einer digitalen Bürgerabstimmungsplattform (eVote), die 
als sicheres Online-Abstimmungssystem für Bürgerbefragungen dient. Bürger können über 
städtische Entscheidungen oder Projekte abstimmen. 
Funktionale Anforderungen: 
1. Nutzerregistrierung und Authentifizierung 
2. Abstimmungsübersicht 
3. Abstimmungsmechanismus 
4. Ergebnisübersicht  
5. Abstimmungssicherheit 

## 1.2 Technologie-Stack 
Für die Umsetzung wurde folgender Technologie-Stack gewählt: <br>
1. Programmiersprache: Python, Fast API (Flexibilität, umfangreiche Libraries)   
2. Entwicklungsumgebung: PyCharm (integrierte Git-Unterstützung, Debugging)  
3. Testing Framework: pytest (TDD-Unterstützung, parametrisierte Tests)    
4. CI/CD: GitHub Actions (nahtlose GitHub-Integration)    
5. Code-Qualität: SonarCloud (automatische Analyse, Technical Debt Tracking)  
6. Validierung: Pydantic (Type Safety, automatische Validierung) 

# 2. Versionskontrolle mit Git (Übung 1)
Im Rahmen der ersten Übung wurde ein gemeinsames Git-Repository angelegt und ein 
Git-Handout für Anfänger erstellt. Die Arbeit erfolgte nach folgender Struktur: 
1. Repository-Setup: Zentrales GitHub-Repository mit Zugriffsrechten für alle Teammitglieder 
2. Branch-Strategie: Jedes Teammitglied erstellte einen eigenen Feature-Branch 
3. Collaborative Workflow: Jeder Commit repräsentiert eine logisch abgeschlossene Änderung 
4. Pull Requests (PR) für jeden Beitrag 
5. Code Reviews durch andere Teammitglieder vor dem Merge 

# 3. Domain-Driven Design (Übung 3) 
## 3.1 Event Storming  
Basierend auf Event Storming wurden vier zentrale Domain Events identifiziert. Bürger 
registriert, Abstimmung erstellt, Stimme abgegeben und Ergebnis berechnet.

## 3.2 DDD-Struktur 
<img width="752" height="417" alt="image" src="https://github.com/user-attachments/assets/59f2423e-bac3-4916-b89e-a75c6f8360d0" />

Es existieren zwei Bounded Contexts (BC): 
1. Im **BC Bürgerverwaltung** liegt die fachliche Domäne mit einem Domain Service „Bürger validieren“ und dem Aggregat „Bürger“, dessen Aggregate Root die Methode editiereDaten() bereitstellt. Die Domäne bildet hier den fachlichen Kern und enthält alle Regeln, die direkt die Konsistenz und Integrität des Bürgers betreffen. Außerhalb der Domäne befinden sich der Application Service „registrieren“ und der Technical Service „Authentifizieren“, die beide nicht zur fachlichen Logik gehören: Der Application Service orchestriert den Ablauf der Registrierung, während der Technical Service die technische Umsetzung der Authentifizierung übernimmt. Auch die Infrastruktur, 
dargestellt durch db.json, liegt außerhalb der Domain, da sie lediglich Persistenz sicherstellt 
und keinen fachlichen Inhalt modelliert. 
2. Im **BC Abstimmungsmanagement** existieren zwei Aggregate: „Abstimmung“ und „Ergebnis“. 
Das Aggregat „Abstimmung“ enthält den Aggregate Root Abstimmung mit den Methoden stimmeAbgeben() und anzahlStimmen(), einschließlich der Regel „jeder nur eine Stimme“. Das Aggregat „Ergebnis“ stellt berechneErgebnis() und getErgebnisDetails() bereit. Die Domäne umfasst zudem die Domain Services „QuotenService“ und die Policy „Nur wahlberechtigte Bürger“, welche fachliche Regeln implementieren. Die Application Services 
„Abstimmungsservice“ und „AbstimmungsübersichtsService“ liegen außerhalb der Domain, da sie lediglich Abläufe orchestrieren, z. B. das Sammeln von Stimmen und die Darstellung von Übersichten, ohne eigene fachliche Logik. <br>

Die beiden BCs sind über das Event „Bürger stimmt ab“ gekoppelt, wodurch Aktionen in der 
Bürgerverwaltung fachlich relevante Folgen im Abstimmungsmanagement auslösen. 
Dadurch bleibt die fachliche Domäne innerhalb jedes BCs konsistent, während Application- 
und Technical Services die Abläufe und technischen Anforderungen orchestrieren. 

# 4. Test-Driven Development und LLM-gestütztes Entwickeln (Übung 4) 
## 4.1 TDD-Zyklus: Red-Green-Refactor 
Im Projekt wird die Implementierung der Fachlogik durch Test-Driven Development (TDD) gesteuert. Dabei kommt ein kurzer, wiederholbarer Zyklus zum Einsatz, der aus den drei Schritten Red, Green und Refactor besteht. 
Im eVote-Projekt wird dieser Zyklus zunächst bei der Ausgestaltung der Aggregate Buerger, Abstimmung und Ergebnis angewendet. <br>

Ein vollständiges Beispiel (Name-Validierung) illustriert den Ablauf konkret, während weitere Testarten – etwa für Datumsfeldern, Statusübergänge und Stimmenzählung – in komprimierter Form den breiten Einsatz des TDD-Ansatzes zeigen. 
Beispiel: Name-Validierung 

<img width="785" height="357" alt="image" src="https://github.com/user-attachments/assets/f5c77510-1c10-4e33-ac8e-2651816b0b14" />

Implementierung der Validierungslogik in der Buerger-Klasse buerger.py: 

<img width="756" height="245" alt="image" src="https://github.com/user-attachments/assets/d8134d4d-cbf4-4e26-96e8-215223c7dd44" />

In den Modulen abstimmung.py und ergebnis.py wurden analog zur Bürgerverwaltung ebenfalls umfangreiche Tests implementiert, die z.B. Titel‑ und Beschreibungsvalidierung, konsistente Zeiträume, korrekte Statusübergänge, zulässige Stimmoptionen, nicht‑negative und vollständige Stimmzahlen sowie die fehlerfreie Berechnung und Ausgabe der Abstimmungsergebnisse absichern.

## 4.2 LLM-Einsatz in der Entwicklung 

In unserem aktuellen Projektstand setzen wir Large Language Models (LLMs) gezielt für Codegenerierung, Refactoring und Testunterstützung ein. Am Beispiel der Domänenklasse “Ergebnis” hat das LLM zunächst beim Entwurf geholfen: 
Es generierte eine Pydantic-Klasse mit Feldern für Ergebnis‑ID, Abstimmungs‑ID, einer Liste von Stimmen und einem automatisch gesetzten Zeitstempel. Zusätzlich schlug es einen Validator für das Feld einzelwerte vor, der sicherstellt, dass die Liste der Stimmen nicht leer ist, andernfalls wird ein Fehler geworfen.  
So ist fachlich garantiert, dass kein „leeres“ Abstimmungsergebnis entstehen kann:

<img width="622" height="138" alt="image" src="https://github.com/user-attachments/assets/d18449c0-ee03-4e42-ae18-62bc4b01d362" />

<img width="900" height="286" alt="image" src="https://github.com/user-attachments/assets/1c1945a7-d7e9-40fb-a3bf-f153f2f17175" />

In einem weiteren Beispiel fungierte das LLM als Pair‑Programming‑Partner und identifizierte im bestehenden Code des Authentifizierungsservices authentifizierungs_service.py eine eine Verbesserung; indem datetime.utcnow() durch datetime.now(timezone.utc) ersetzt werden sollte. Dadurch erzeugen wir jetzt „timezone‑aware“ UTC‑Zeitstempel für 
JWT‑Tokens und vermeiden zukünftige Probleme mit Zeitzonen und Deprecation‑Warnings (seit Python 3.12 als deprecated markiert): 

<img width="567" height="376" alt="image" src="https://github.com/user-attachments/assets/c018041d-41f3-4987-8e45-2a8bcce747db" />

## 4.3 Kritische Bewertung des LLM-Einsatzes 
Vorteile: Mithilfe des LLM konnte in kurzer Zeit viel Code erstellt werden.  
Dazu gehörten:  
1. Edge-Case-Identifikation (Tests) 
2. Code-Smell-Erkennung (Refactoring) 
3. Test-Generierung 
4. Best-Practice-Vorschläge 

Jedoch gibt es bei diesen vielen Vorteilen auch wesentliche Nachteile/Grenzen: 
1. LLM-Vorschläge sind nicht immer kontextgerecht und müssen kritisch geprüft werden 
2. Code muss vollständig verstanden werden - "Copy-Paste" ohne Verständnis führt zu Technical Debt 
3. Refactoring-Vorschläge können redundant oder unnötig komplex sein 

Best Practice für die Arbeit mit KI: <br>
Wir sollten LLMs als Werkzeug nutzen, aber jede Zeile Code selber verstehen und verantworten können. Wir als Entwickler dahinter müssen bestehen bleiben: generierter Code sollte kritisch hinterfragt und getestet werden. So sollten nur überprüfte und Tests-bestätigte Refactorings im Code unseres Softwareprojekts landen. 

# 5. CI/CD Pipeline (Übung 2) 
## 5.1 GitHub Actions Workflow 
Wir nutzen GitHub Actions für Continuous Integration (CI). Bei jedem Push oder Pull Request auf den Branch main wird automatisch unsere Pipeline gestartet: Das Projekt wird zunächst gebaut und alle Python-Abhängigkeiten werden installiert. Anschließend führt ruff ein Linting durch, um Code-Stil, Lesbarkeit und einfache Fehler (z. B. unbenutzte Importe, tote Pfade) automatisch zu prüfen. Danach werden mit pytest alle Unit- und Integrationstests ausgeführt. Parallel messen wir mit pytest-cov die Testabdeckung und erzeugen einen Coverage-Report. 
Im Anschluss werden die Ergebnisse an SonarCloud übergeben, wo Metriken wie Code Smells, Duplication, Complexity und Coverage ausgewertet werden. So sehen wir auf einen Blick, ob neue Commits die Codequalität verschlechtern oder Sicherheitswarnungen erzeugen. 
<br>
Durch diese automatisierte CI-Kette stellen wir sicher, dass nur Änderungen in den main-Branch gelangen, die baubar, getestet und qualitativ geprüft sind. Fehler werden früh im Entwicklungsprozess sichtbar, Reviewer bekommen eine bessere Grundlage für Code-Reviews und die Qualität des eVote-Systems bleibt langfristig stabil und 
nachvollziehbar. 

## 5.2 Herausforderungen und Lösungen 
Aufgetretene Probleme: 
1. YAML-Syntaxfehler:  Einrückungsfehler führten zu fehlerhaften Workflow-Ausführungen   
2. Fehlende requirements.txt: Pipeline konnte Abhängigkeiten nicht installieren   
3. Exit Code 5: Keine Tests gefunden, da Testdateien nicht korrekt benannt waren 

Lösungsansätze:  
1. test_sanity.py: Hinzufügen eines minimalen Sanity-Tests zur Validierung der Pipeline-Konfiguration  
2. Iterative Anpassung: Schrittweise Verbesserung der YAML-Konfiguration basierend auf CI-Logs 

# 6. SonarQube Cloud Analysis (Übung 5) 
## 6.1 Integration in GitHub und die CI/CD-Pipeline 

SonarQube Cloud wurde als zusätzlicher Schritt in die GitHub Actions Pipeline integriert: <br>
name:  SonarCloud Scan <br>
uses:  SonarSource/sonarcloud-github-action@master <br>
env: GITHUB_TOKEN:  ${{ secrets.GITHUB_TOKEN }} 
     SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }} 

**Coverage-Reports:** pytest generiert coverage.xml, die von SonarQube Cloud analysiert 
wird, um die Testabdeckung zu ermitteln. 

## 6.2 Analysierte Metriken 
SonarQube Cloud liefert umfassende Code-Qualitätsmetriken (Beispiele): 
1. Test Coverage: Prozentuale Abdeckung des Codes durch Tests    
2. Duplications: Identifikation von dupliziertem Code 
3. Security: Bewertung der identifizierten Sicherheitslücken und Schwachstellen 
4. Reliability: Messung von Problemen, die die Zuverlässigkeit beeinträchtigen können, z.B. Bugs 
5. Maintainability: Messung von Problemen, z.B. Code Smells, die die Wartbarkeit beeinflussen können 
6. Size: Kennzahlen zur Größe des Projekts 
7. Complexity: Bewertet die Komplexität des Codes anhand von Kennzahlen wie zyklomatischer Komplexität 

# 7. Bestandsaufnahme und Ausblick 
## 7.1 Bisheriger Projektfortschritt 
Im Projekt wurden ein konsistenter Git‑Workflow mit Branch‑Strategie und Pull‑Request‑Reviews etabliert, die Bounded Contexts nach DDD modelliert und eine event‑basierte Kommunikation zwischen den Kontexten definiert. Zudem wurden zentrale Fachbereiche wie Bürgerverwaltung, Abstimmung und Ergebnisberechnung testgetrieben entwickelt, eine CI/CD‑Pipeline mit automatisierten Tests und SonarCloud‑Analyse aufgebaut sowie eine durchgängige Validierung der Aggregate Roots mit Pydantic umgesetzt. 

## 7.2 Nächste Schritte 
Der nächste Schritt ist die Entwicklung einer benutzerfreundlichen Weboberfläche, die auf dem Python-basierten Framework FastAPI basiert. Im Fokus steht dabei die Anbindung der Domain-Logik über klar definierte API-Endpunkte, sodass die Eingaben aus dem Frontend entgegengenommen und mittels Pydantic zuverlässig validiert werden. Bei fehlerhaften Eingaben sorgt die API dafür, dass strukturierte Fehlermeldungen erzeugt und gezielt an den jeweiligen Feldern des Frontends angezeigt werden, um dem Nutzer eine präzise und verständliche Rückmeldung zu ermöglichen. 

## 7.4 Kritische Reflexion 
Das Projekt war für das Team zunächst herausfordernd, da die in diesem Projekt eingesetzten Methoden und Werkzeuge nur in Ansätzen bekannt waren und eine intensive Einarbeitung erforderten. Durch die parallele Einführung von Pydantic, Pytest und GitHub Actions mussten neue Technologien mit professionellen Entwicklungspraktiken kombiniert 
werden. 
<br>
Trotz der steilen Lernkurve entstand eine produktive Teamdynamik: Strukturierte Übungen, enge Zusammenarbeit, gegenseitige Code Reviews und der gezielte Einsatz von LLMs als Lernhilfe haben den Wissensaufbau deutlich beschleunigt. Regelmäßige Abstimmungen, Pair-Programming und gemeinsames Troubleshooting bei Pipeline-Problemen halfen dabei, individuelle Wissenslücken auszugleichen. Rückblickend hat sich die anfängliche Überforderung etwas gelegt, und es ist ein erstes Verständnis für das Zusammenspiel der Konzepte entstanden – auch wenn wir uns weiterhin aktiv bemühen, Schritt zu halten und die Themen in der Tiefe zu durchdringen.


