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



## Privatsphäre und Transparenz
###Datenspeicherung - wo liegen welche Daten
* Was sieht der Server-Betreiber für Daten?
* Was sieht die App für Daten?
* Wie lange werden die Daten gespeichert (Client/Server)
* Wer entscheidet über Datenübertragung bei Infektion?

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
| <details><summary><b>Wer entscheidet über Datenübertragung</b></summary>...lorem ipsum.</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> |
| <details><summary><b>Kontakt-Graph-Generierung</b></summary>...lorem ipsum.</details>  | <details><summary><b>ja</b></summary>Lorem ipsum.</details> | <details><summary><b>nein</b></summary>Lorem ipsum.</details> | <details><summary><b>optional</b></summary>Falls Kontaktpersonen eigenen Status hochladen für die Zweikontaktverfolgung</details> |
| <details><summary><b>Wie lange werden die Daten gespeichert</b></summary>...lorem ipsum.</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> |
| <details><summary><b>Was sieht der Server-Betreiber</b></summary>...lorem ipsum.</details>  | <details><summary><b>Infizierte Nutzer (falls hochgeladen) + deren Kontakte</b></summary>Lorem ipsum.</details> | <details><summary><b>Infizierte Nutzer (falls hochgeladen)</b></summary>Lorem ipsum.</details> | <details><summary><b>Infizierte Nutzer (falls hochgeladen) + Zweitkontakte (falls hochgeladen)</b></summary>Lorem ipsum.</details> |
| <details><summary><b>Was sieht die App</b></summary>...lorem ipsum.</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> |
| <details><summary><b>Haltung gegenüber Open Source</b></summary>...lorem ipsum.</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> |
| <details><summary><b>Kommerzialisierung</b></summary>...lorem ipsum.</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> |
| <details><summary><b>Status Quo Apple / Google Schnittstellen</b></summary>...lorem ipsum.</details>  | <details><summary><b>nein?</b></summary>Lorem ipsum.</details> | <details><summary><b>ja?</b></summary>Lorem ipsum.</details> | <details><summary><b>ja?</b></summary>Lorem ipsum.</details> |



# Quellen


## PEPP-PT

## D3PT

## DCTS
