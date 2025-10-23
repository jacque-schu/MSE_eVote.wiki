## 1. Vorbereitung & Teilnehmer
* Wand/Whiteboard und farbige Haftnotizen (z. B. orange für Events, blau für Befehle/Commands, gelb für Entitäten/Aggregate, rosa für Policies/Validierungen).​

* Stakeholder einladen bzw. identifizieren: z.B. Nutzer (Bürger), Administratoren der Plattform, Entwicklerteam, Sicherheitsexperten, Prüfer oder selbst die späteren Anwender des Abstimmungsergebnisses (z. B. Stadtverwaltung)

## 2. Einführung & Zielklärung
Ziel der Session: Ein gemeinsames Verständnis der Kernabläufe zur Nutzerregistrierung und Authentifizierung(1), Abstimmungsübersicht(2), und Abstimmungsmechanismus(3) schaffen.​

## 3. Events identifizieren
Beginne mit der Frage: Welche Ereignisse sind fachlich relevant? Diese werden in Vergangenheitsform aufgeschrieben.

### Beispiele für Events zur Problemstellung:

* "Nutzer registriert"
* "E-Mail zur Bestätigung versendet"
* "Authentifizierung erfolgreich"
* "Abstimmungen angezeigt"
* "Stimme abgegeben"
* "Stimmabgabe validiert"
* "Abstimmungsfrist erreicht"

Diese werden chronologisch an der Wand angebracht – so wächst der "Geschäftsprozess" sichtbar.

## 4. Kommandos & Regeln ergänzen
Zu jedem Event notieren die Teilnehmer, welche Aktionen (Befehle/Commands, typischerweise auf blauen Notizen) das jeweilige Event auslösen, z. B. "Registrierung abschicken", "Login durchführen", "Stimme abgeben".​

### Typische Kommandos:

* "Registrierung absenden"
* "Authentifizierung durchführen"
* "Abstimmungsübersicht anfordern"
* "Stimmabgabe absenden"

## 5. Policies/Validierungen anzeigen (rosa/andersfarbig)
Platzieren von Geschäftsregeln oder Prüfungen zwischen Kommando und Event:

* "Mailadresse muss gültig sein"
* "2FA-Code muss korrekt sein"
* "Frist darf nicht abgelaufen sein"

## 6. Ursächliche Entitäten/Aggregate (gelb)
Notiere, wofür die Events gelten oder wo sich der Zustand ändert:

* "Nutzerkonto"
* "Abstimmung"
* "Stimmzettel"

## 7. Zusammenarbeit & Iteration
Gemeinsam Diskussion um Lücken oder Unklarheiten zu analysieren, z. B. "Was passiert, wenn Registrierung fehlschlägt?" oder "Wer darf abstimmen?".​

## 8. Visualisierung der Abläufe
Die Wand zeigt nun:

* Die typische User Story Schritt für Schritt.
* Wo Validierung und Security greifen.
* Wann Fristen oder externe Einschränkungen relevant sind.