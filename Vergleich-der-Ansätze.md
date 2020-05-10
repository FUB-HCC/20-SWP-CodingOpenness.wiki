# Kriterien
Die Kriterien lassne sich zunächst in drei große Themenbereiche unterteilen:

## Architektur

### Zugrundeliegendes Prinzip
Das zugrundeliegende Prinzip beschreibt den tehnologischen Standard, nach welchem die Daten ausgetauscht und gespeichert werden. Das Prinzip ist sehr ausschlaggebend für für den Grad des Datenschutzes, weswegen man mittlerweile in zwei Hauptströme unterscheiden kann: dem **zentralem Prinzip** und dem **dezentralem Prinzip**.

### Ort der Speicherung der IDs
Der Ort der Speicherung der IDs gibt an, wo die Ephermal IDs (kurz: IDs), respektive die sich stetig erneurnden IDs, gespeichert werden. Je nach Prinzip werden die IDs entweder direkt auf dem Smartphone des App-Users oder auf einem zentralem Server gespeichert. 

* Ort des Vergleichs
* Ort der Rechenleistung (wo wird aus (SK,t) die EphID berechnet)
* Verfahren bei Aktualisierungen 

| Kriterium  | PEPP-PT      | DP3T         | DCTS          |
| -----------| -------------| -------------| -------------|
| <details><summary><b>Zugrundeliegendes Prinzip</b></summary>...beschreibt den tehnologischen Standard, nach welchem die Daten ausgetauscht und gespeichert werden.</details>  | <details><summary><b>Zentral</b></summary>Daten werden zentral auf einem Server oder ein Backend an Servern gespeichert.</details> | <details><summary><b>Dezentral</b></summary>Daten werden dezentral auf einem Server oder ein Backend an Servern gespeichert.</details> | <details><summary><b>Dezentral</b></summary>Daten werden dezentral auf einem Server oder ein Backend an Servern gespeichert.</details> |
| <details><summary><b>Ort der Speicherung der IDs</b></summary>...gibt an, wo die Ephermal IDs (kurz: IDs), respektive die sich stetig erneurnden IDs, gespeichert werden.</details>  | <details><summary><b>Server</b></summary>Daten werden zentral auf einem Server oder ein Backend an Servern gespeichert.</details> | <details><summary><b>Smartphone</b></summary>Daten werden dezentral auf einem Server oder ein Backend an Servern gespeichert.</details> | <details><summary><b>Smartphone</b></summary>Daten werden dezentral auf einem Server oder ein Backend an Servern gespeichert.</details> |
| <details><summary><b>Ort des Vergleichs</b></summary>...lorem ipsum.</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> |

## Kommunikationsablauf
* Verschlüsselung der Kommunikation 
* Art der Benachrichtigung (Push VS Poll)
* Identifizierung der App-User durch Server
* Übertragene Datenmenge (Bloom-Filter)
* Bestätigung der Infizierung (durch bspw. Arzt/KH/Labor)
* Interoperabilität mit anderen Apps / Ansätzen
* Austausche der IDs
* Benachrichtigung der User*innen
* GPS-Tracing
* BLE-Nutzung
* MAC-Adressen-Übertragung
* Zweitkontaktverfolgung


| Kriterium  | PEPP-PT      | DP3T         | DCTS          |
| -----------| -------------| -------------| -------------|
| <details><summary><b>Verschlüsselung der Kommunikation</b></summary>...lorem ipsum.</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> |
| <details><summary><b>Art der Benachrichtigung</b></summary>...lorem ipsum.</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> |
| <details><summary><b>Verschlüsselung der Kommunikation</b></summary>...lorem ipsum.</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> |
| <details><summary><b>Identifizierung der App-User durch Server</b></summary>...lorem ipsum.</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> |

----
## Privatsphäre und Transparenz
### Datenspeicherung - wo liegen welche Daten
* Was sieht der Server-Betreiber für Daten?
* Was sieht die App für Daten?
* Wie lange werden die Daten gespeichert (Client/Server)
* Wer entscheidet über Datenübertragung bei Infektion?
* Welche Daten gebe ich von mir preis (das ist im Prinzip das, was der Nutzer wissen will. Wie bekommen wir diese Frage formuliert/aufgeteilt, sodass der Nutzer eine klare Antwort darauf bekommt?)

### Nutzung der Daten
* Wie werden meine Daten verwendet?
* Kontakt-Graph-Generierung aus Daten, die auf dem Server gespeichert sind
* Missbrauchsmöglichkeiten

### Sicherheit der Daten
* Wie werden meine Daten gesichert?
* Welche Angriffe sind möglich, welcher Schaden wird angerichtet?
* Kann jeder meine Daten als infiziert hochladen?
* Was passiert, wenn der Server gehackt wird?
* Was passiert, wenn meine App gehackt wird?

### Nicht-technische Vergleichskriterien (Arbeitstitel)
* Haltung gegenüber Open Source
* Kommerzialisierung
* Status Quo Apple / Google Schnittstellen


| Kriterium  | PEPP-PT      | DP3T         | DCTS          |
| -----------| -------------| -------------| -------------|
| <details><summary><b>Welche Daten sieht der Server-Betreiber</b></summary>Welche Daten in welcher Form liegen auf dem Server?</details>  | <details><summary><b>IDs infizierter Nutzer, alle den Infizierten begegneten IDs, Permanente UserID, Push-Notification ID</b></summary>Der Infizierte selbst läd diese IDs nach Bestätigung durch den Arzt hoch.</details> | <details><summary><b>IDs infizierter Nutzer</b></summary>Nach Bestätigung durch den Arzt läd der Infizierte seine IDs hoch.</details> | <details><summary><b>IDs infizierte Nutzer + Zweitkontakte</b></summary>Nach Bestätigung durch Arzt kann der Infizierte seine ID hochladen. Wenn ein Kontakt mit einem Infizierten bestand, kann der Nutzer entscheiden auch seine IDs als "potentiell infiziert" hochzuladen.</details> |
| <details><summary><b>Welche Daten sieht die App</b></summary>Welche personenbezogenen Daten liegen auf dem Gerät des Nutzers?</details>  | <details><summary><b>Permanente UserID, PushNotification ID, IDs aller Begegnungen</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>li</details> | <details><summary><b>Temporärer Seed, Temporäre IDs, IDs der Begegnungen</b></summary>Der Temporäre Seed wird täglich gewechselt, daraus werden die temporären IDs erstellt, die ausgetauscht werden.</details> |
| <details><summary><b>Wie lange werden die Daten gespeichert</b></summary>lorem iupsum</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>2-3 Wochen</b></summary>Ausgehend von der möglichen Inkubationszeit. Kann angepasst werden.</details> |
| <details><summary><b>Wer entscheidet über Datenübertragung bei Infektion?</b></summary>Infizierter nach Authorisierung</details>  | <details><summary><b>Infizierter nach Authorisierung</b></summary>Infizierter nach Authorisierung</details> | <details><summary><b>Infizierter nach Authorisierung</b></summary>Lorem ipsum.</details> | <details><summary><b>Infizierter nach Authorisierung</b></summary>Lorem ipsum.</details> |
||
| <details><summary><b>Kontakt-Graph-Generierung</b></summary>...lorem ipsum.</details>  | <details><summary><b>ja</b></summary>Durch die permanente UserID kann ein Graph aller Begegnungen mit IDs erstellt werden, die wiederum auf eine permanente UserID zurückgeführt werden können. </details> | <details><summary><b>Nein</b></summary>Warum nicht?</details> | <details><summary><b>Nein</b></summary>Die Hochgeladenen IDs und Seeds lassen keine Rückschlüsse auf den Nutzer zu, da diese zufällig generiert werden. Bei Überprüfen auf Kontakt mit Infizierten wird lediglich festgestellt, dass es Kontakt gab, aber nicht mit wem (mit welcher ID). Das Hochladen für Zweitkontaktverfolgung ist ebenfalls nicht an rückverfolgbare IDs geknüpft. </details> |
||
| <details><summary><b>Haltung gegenüber Open Source</b></summary>...lorem ipsum.</details>  | <details><summary><b>Wird vorgeworfen, nicht nach Transparenz zu streben.</b></summary>Lorem ipsum.</details> | <details><summary><b>Abspaltung von PEPP-PT</b></summary>Lorem ipsum.</details> | <details><summary><b>Unterstützt komplett Open-Source</b></summary>Lorem ipsum.</details> |
| <details><summary><b>Kommerzialisierung</b></summary>Was ist damit konkret gemeint?</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> |
| <details><summary><b>Status Quo Apple / Google Schnittstellen</b></summary>...lorem ipsum.</details>  | <details><summary><b>nein?</b></summary>Wird von Gogole/Apple nicht unterstützt</details> | <details><summary><b>ja?</b></summary>Lorem ipsum.</details> | <details><summary><b>ja</b></summary>lorem</details> |



# Quellen


## PEPP-PT

## D3PT

## DCTS
