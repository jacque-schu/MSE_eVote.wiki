# 1. Geeignete Stellen finden
Im Bounded Context „Bürgerverwaltung“ lassen sich eventuell diese vier Bereiche für funktionale Programmierung nutzen:
1. **validate_name** in Buerger (Domain Model: buerger.py): Mehrere Validierungsregeln in einer Methode.
<img width="895" height="301" alt="image" src="https://github.com/user-attachments/assets/9d13aa83-9199-417f-b319-072702db78fd" />
<br>

2. **lade_alle / speichere_alle** im BuergerRepository (Infrastruktur: buerger_repository.py): Mischung aus I/O und Daten-Transformation.
<img width="828" height="473" alt="image" src="https://github.com/user-attachments/assets/349d9076-2417-4e5b-b784-78806078fa4e" />

<img width="933" height="227" alt="image" src="https://github.com/user-attachments/assets/a946d45d-8543-427b-91b5-58b12b49b921" />
<br>

3. **fuege_hinzu** im BuergerRepository (Infrastruktur: buerger_repository.py): Liste laden, mutieren, speichern.
<img width="920" height="152" alt="image" src="https://github.com/user-attachments/assets/f3e6c658-edcb-4e68-8b5b-eb2bc15013ad" />
<br>

4. **Token-Handling (authorization / token)** im Endpoint (Application/API-Schicht: buerger_endpoints.py).
<img width="917" height="453" alt="image" src="https://github.com/user-attachments/assets/87f3b9d5-970e-429d-83a7-81ca91bdbfff" />
<br>

Typische Stellen mit:
- sequentieller Logik (mehrere Prüfungen / Umwandlungen hintereinander),
- veränderbaren Strukturen (Liste, Header-String),
- und gemischter Verantwortlichkeit (I/O + Logik), die durch funktionale Aufteilung klarer werden.

# 2. Funktionale Ideen
Funktionaler Ansatz für die jeweilige Stelle:
1. validate_name (Buerger): Aufsplitten in kleine pure Prüffunktionen und Funktionskomposition (Liste von Checks, die nacheinander ausgeführt werden).
2. lade_alle / speichere_alle: Reine Transformationsfunktionen (JSON → Python-Modelle und zurück) und klarer map‑Stil statt „versteckter“ Logik in I/O-Funktionen.
3. fuege_hinzu: Kein in-place Mutieren der Liste, sondern eine pure Funktion, die eine neue Liste zurückgibt.
4. Token-Handling im Endpoint: Reines String‑Parsing in eine eigene Funktion auslagern, sodass der Endpoint nur noch Funktionen orchestriert.

# 3. Ist / Soll / Verbesserungen
**Stelle A: validate_name in Buerger (Domain Model)**

1. Aktueller Code (Ist-Zustand)
In der Methode **validate_name** werden mehrere Regeln direkt nacheinander geprüft: Name darf nicht leer sein, muss ein bestimmtes Regex erfüllen, darf nicht mit - beginnen oder enden. Bei Verstößen wird jeweils eine ValueError geworfen.(in [buerger.py](http://buerger.py/)​)

2. Überarbeitung (Soll-Zustand)
Aufteilen der Logik in mehrere kleine pure Functions, z.B.:
- check_not_empty(name),
- check_valid_pattern(name),
- check_hyphen_position(name).

Eine zentrale Funktion oder ein kleiner „Validator“, der eine Liste dieser Funktionen nacheinander aufruft (z.B. for check in checks: check(name)).

**Verbesserung** <br>

<img width="867" height="441" alt="image" src="https://github.com/user-attachments/assets/21ac3ca0-6664-40d3-b91b-5595c038f029" />

<img width="843" height="302" alt="image" src="https://github.com/user-attachments/assets/4db0ce87-1467-41bb-80db-e22e7aca2900" />

**Dadurch:**
- Höhere Lesbarkeit, da jede Funktion genau eine Regel beschreibt.
- Bessere Testbarkeit, weil jede Regel isoliert getestet werden kann.
- Wiederverwendbarkeit der Prüf-Logik in anderen Kontexten (z.B. bei einer späteren Bürger-Editierfunktion).

**Stelle B: lade_alle / speichere_alle / fuege_hinzu im BuergerRepository**

1. Aktueller Code (Ist-Zustand)
- lade_alle öffnet die JSON-Datei, lädt die Daten, prüft, ob es eine Liste ist, baut daraus mit List-Comprehension Buerger-Objekte und behandelt Fehler mit try/except.(in buerger_repository.py​)
- speichere_alle nimmt eine Liste von Buerger, wandelt diese mit model_dump() in Dictionaries und serialisiert sie mit json.dump, inkl. eines eingebetteten date_serializer.(in buerger_repository.py​)
- fuege_hinzu lädt alle Bürger, hängt den neuen Bürger an die bestehende Liste und speichert dann die gesamte Liste wieder.(in buerger_repository.py​)

2. Überarbeitung (Soll-Zustand)
- Eine pure Funktion parse_buerger_liste(daten) -> list[Buerger], die nur die Python-Rohdaten in Buerger-Instanzen transformiert (z.B. via List-Comprehension).
- Eine pure Funktion serialize_buerger_liste(buerger_liste) -> list[dict], die nur Buerger-Modelle zu JSON-kompatiblen Dicts macht.
- Eine pure Funktion hinzufuegen(buerger_liste, neuer_buerger) -> list[Buerger], die eine neue Liste zurückgibt (z.B. return buerger_liste + [neuer_buerger]).
- lade_alle und speichere_alle beschränken sich auf Datei-I/O und rufen die reinen Transformationsfunktionen auf.

**Verbesserungen** <br>
<img width="912" height="487" alt="image" src="https://github.com/user-attachments/assets/314090c5-b4b6-4831-a480-1b52c698f329" />

<img width="910" height="638" alt="image" src="https://github.com/user-attachments/assets/b50def4c-2297-479e-83f2-327de57b215c" />

**Dadurch:**
- Trennung von I/O und Domänenlogik
- Transformationslogik (parse/serialize/hinzufügen) lässt sich unabhängig von Dateien testen
- Klarer, funktionaler Datenfluss (JSON → Python-Struktur → Domainmodell und zurück), weniger Seiteneffekte

**Stelle C: Token-Handling im Endpoint**

1. Aktueller Code (ist-Zustand, in Worten)
Der Endpoint registriere_buerger_api ruft init_buerger_db(), prüft, ob ein authorization-Header vorhanden ist, und versucht dann, mit authorization.split(" ") den Token zu extrahieren. Bei IndexError wird ein HTTP-Fehler geworfen.(in buerger_endpoints.py​)
Die Logik zum Parsing und Validieren des Headers ist direkt im Endpoint eingebettet.

2. Geplante Überarbeitung (funktionaler Ansatz)
- Einführung einer reinen Hilfsfunktion extrahiere_bearer_token(header: str) -> str, die: <br>
a. prüft, ob der Header im Format "Bearer <token>" vorliegt, <br>
b. andernfalls eine klar definierte Exception (z.B. ValueError) wirft. <br>
- Der Endpoint verwendet nur diese Funktion und wandelt eine eventuell geworfene Exception in eine HTTPException um.

3. Erwartete Verbesserungen
- Endpoint-Code wird schlanker und konzentriert sich auf HTTP-spezifische Aspekte.
- Token-Parsing ist als pure Function wiederverwendbar (z.B. für andere Endpoints / Tests).
- Fehlerpfade sind klarer und besser testbar.




