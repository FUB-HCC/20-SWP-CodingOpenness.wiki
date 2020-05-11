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
* Wer entscheidet über Datenübertragung bei Kontakt mit Infiziertem?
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



### TODO

allgemeine Begriffe verwenden: ID ist nicht klar! temporäre Bluetooth ID vs semintemporär (1Tag SecretKey) vs permanente User ID
KOntaktgraph: auch wenn die IDs nicht zuordnenbar sind, wenn man sie hochlädt muss man sich dafür authorisieren, genauso wenn man zweitkontakt hochlädt, muss man beweisen dass man mit der Person kontakt hatte
=> eine Art Kontaktgraph wäre hier auch möglich
`Antwort`:
Im Paper werden zwei Möglichkeiten des 2nd Order tracing beschrieben, um die Problematik zu umgehen:
* Bei Zweitkontakt authorisierung durch offzielle stellen
* Zero-Knowledge proof mit dem Server, dass man Kontakt mit einem Infizierten hatte, ohne diesen zu verraten

Bernd:
Wenn wir nichts aufklappen - Aufklappmechanismus entfernen?


| Kriterium  | PEPP-PT      | DP3T         | DCTS          |
| -----------| -------------| -------------| -------------|
| <details><summary><b>Welche Daten sieht der Server-Betreiber</b></summary>Welche Daten in welcher Form liegen auf dem Server?</details>  | <details><summary><b>permanente User-IDs und Push-Notification-ID aller Nutzer sowie Info ob Infiziert/Kontakt falls hochgeladen</b></summary>Der Infizierte selbst läd diese IDs nach Bestätigung durch den Arzt hoch.</details> | <details><summary><b>Alle temporären IDs infizierter Nutzer</b></summary>Nach Bestätigung durch den Arzt läd der Infizierte seine IDs hoch.</details> | <details><summary><b>Alle temporären IDs infizierter Nutzer + Zweitkontakte</b></summary>Nach Bestätigung durch Arzt kann der Infizierte seine ID hochladen. Wenn ein Kontakt mit einem Infizierten bestand, kann der Nutzer entscheiden auch seine IDs als "potentiell infiziert" hochzuladen.</details> |
| <details><summary><b>Welche Daten sieht die App</b></summary>Welche personenbezogenen Daten liegen auf dem Gerät des Nutzers?</details>  | <details><summary><b>PushNotification ID, Temporäre IDs, IDs der Begegnungen</b></summary></details> | <details><summary><b>Temporärer Seed, Temporäre IDs, temp. IDs der Begegnungen</b></summary>Aus dem Seed, der jeden Tag gewechselt wird, können temporäre IDs erzeugt werden.</details> | <details><summary><b>Temporärer Seed, Temporäre IDs, IDs der Begegnungen</b></summary>Der Temporäre Seed wird täglich gewechselt, daraus werden die temporären IDs erstellt, die ausgetauscht werden.</details> |
| <details><summary><b>Wie lange werden die Daten gespeichert</b></summary>lorem iupsum</details>  | <details><summary><b>keine Angabe</b></summary>Lorem ipsum.</details> | <details><summary><b>keine Angabe</b></summary>Lorem ipsum.</details> | <details><summary><b>2-3 Wochen</b></summary>Ausgehend von der möglichen Inkubationszeit. Kann angepasst werden.</details> |
| <details><summary><b>Wer entscheidet über Datenübertragung bei Infektion?</b></summary>Infizierter nach Authorisierung</details>  | <details><summary><b>Infizierter nach Authorisierung</b></summary>Infizierter nach Authorisierung</details> | <details><summary><b>Infizierter nach Authorisierung</b></summary>Lorem ipsum.</details> | <details><summary><b>Infizierter nach Authorisierung</b></summary>Authorisierung erfolgt durch Token der Gesundheitsbehörde (Arzt). Alternative auch Hochladen durch authorisierte Person des Gesundheitswesen möglich.</details> |
| <details><summary><b>Wer entscheidet über Datenübertragung bei Kontakt mit Infiziertem?</b></summary>Aka Zweitkontaktverfolgung</details>  | <details><summary><b>Infizierter nach Authorisierung</b></summary></details> | <details><summary><b>Daten werden nicht erhoben</b></summary>Lorem ipsum.</details> | <details><summary><b>Kontaktperson entscheidet selber</b></summary>Wenn man kontakt mit einer infizierten Person hatte, so wird man darüber informiert und hat die Option seine eigenen IDs hochzuladen (siehe Zweitkontaktverfolgung)</details> |
| <details><summary><b>Wer kann aus der temporären ID eine permanente ID zurückrechnen</b></summary></details>  | <details><summary><b>Server</b></summary></details> | <details><summary><b>nur User selber</b></summary> bzw. jeder kann semipermanent finden, falls infiziert + hochgeladen</details> | <details><summary><b>Es gibt keine permanente ID</b></summary>Alle Seed-Keys (innerhalb der Inkubationszeit) werden bei Infektion zur Verifikation hochgeladen. AB dann werden andere Seeds generiert. Linus: bzw. jeder kann semipermanent finden, falls infiziert + hochgeladen</details> |
||
| <details><summary><b>Kontakt-Graph-Generierung möglich</b></summary></details>  | <details><summary><b>ja</b></summary>Alle Nutzer haben permanente IDs, bei hochladen der Infizerung kennt der Server die permanten IDs der Infizierten + aller seiner Kontakte</details> | <details><summary><b>Nein</b></summary>Warum nicht?</details> | <details><summary><b>Nein</b></summary>Die Hochgeladenen IDs und Seeds lassen keine Rückschlüsse auf den Nutzer zu, da diese zufällig generiert werden. Bei Überprüfen auf Kontakt mit Infizierten wird lediglich festgestellt, dass es Kontakt gab, aber nicht mit wem (mit welcher ID). Das Hochladen für Zweitkontaktverfolgung ist ebenfalls nicht an rückverfolgbare IDs geknüpft (gilt nur bei Anwendung des Zero-Knowledge Proofs). </details> |
||
| <details><summary><b>Haltung gegenüber Open Source</b></summary>...lorem ipsum.</details>  | <details><summary><b>Wird vorgeworfen, nicht nach Transparenz zu streben.</b></summary>Lorem ipsum.</details> | <details><summary><b>Abspaltung von PEPP-PT</b></summary>Lorem ipsum.</details> | <details><summary><b>Unterstützt komplett Open-Source</b></summary>Lorem ipsum.</details> |
| <details><summary><b>Haben bei der Erstellung Firmen mitgearbeitet, die ein kommerzielles Interesse haben können?</b></summary>z.B. Firmen die bereits Erfahrung mit Überwachungssoftware haben,...</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Sieht nicht so aus.</b></summary>Beteiligte Firmen: ito, TU München, TCN Coalition.</details> |
| <details><summary><b>Kompatibilität mit Apple / Google Schnittstellen</b></summary> Key werden beim ansatz von Google/Apple lokal erzeugt, siehe auch [hier](https://techcrunch.com/2020/04/24/apple-and-google-update-joint-coronavirus-tracing-tech-to-improve-user-privacy-and-developer-flexibility/)</details>  | <details><summary><b>nein</b></summary>Die zentrale erstellung der Bluetooth-IDs ist mit der Schnittstelle nicht möglich, dadurch muss die App permanent geöffnet sein.</details> | <details><summary><b>ja</b></summary></details> | <details><summary><b>ja</b></summary>Die Schnittstelle wurde stark von DP-3T inspiriert/ist daran angelehnt</details> |



# Quellen


## PEPP-PT

## D3PT

## DCTS
