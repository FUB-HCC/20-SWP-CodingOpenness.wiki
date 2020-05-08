# Wie diese Seite zu lesen ist
In dieser Wiki-Page werden die drei Ansätze **PEPP-PT, DP3T und DCTS** anhand unterschiedlicher Kriterien miteinander verglichen. Dabei lassen sich die Kriterien zunächst in drei große Themenbereiche unterteilen:
* Architektur
* Kommunikationsablauf
* Privatsphäre und Transparenz

Die Kriterien eines Themenbereiches werden schließlich kurz beschrieben und anschließen in einer Tabelle gegenübergestellt. 

**Hinweis**: Alle Tabellen sind interaktiv, wobei sich die Detailbeschreibungen durch Klick auf das Dreieck &#9656; aus- bzw. &#9662; einklappen lassen.

## Architektur

### Zugrundeliegendes Prinzip
Das zugrundeliegende Prinzip beschreibt den technologischen Standard, nach welchem die Daten ausgetauscht und gespeichert werden. Das Prinzip ist sehr ausschlaggebend für für den Grad des Datenschutzes, weswegen man mittlerweile in zwei Hauptströme unterscheiden kann: dem **zentralem Prinzip** und dem **dezentralem Prinzip**.

Weiterführender Artikel: [netzpolitik.org](https://netzpolitik.org/2020/welche-technologie-bietet-den-besseren-datenschutz/)

### Ort der Speicherung der IDs
Der Ort der Speicherung der IDs gibt an, wo die Ephermal IDs (kurz: IDs), respektive die sich stetig erneurnden IDs, gespeichert werden. Je nach Prinzip werden die IDs entweder direkt auf dem Smartphone des App-Users oder auf einem zentralem Server gespeichert. Eine Ephermal ID wird aus dem privaten Seed Key eines Smartphones zu einem bestimmten Zeitpunkt **t** berechnet.

## Ort der Berechnung
Der ort der Berechnung gibt an, auf welcher Instanz die Infektionsrisikoberechnung erfolgt. Je nach Instanz wird die Privatssphäre der App-User mehr oder weniger eingeschränkt.

Ein Argument, welches von Befürwortern einer zentralisierten Tracing-App angebracht wird ist, dass die Forschung noch mehr Daten (Kontaktinformationen) brauche, um umfangreiche wissenschaftliche Analysen vonehmen zu können. Verfechter der dezentralisierten Tracing-Apps wiederum kritisieren das sammeln von zusätzlichen Daten und erstellen von Kontakt-Graphen über zentrale Recheneinheiten.

## Verfahren bei Aktualisierungen 
Das Verfahren bei Aktualisierungen gibt an, wie einfach bzw. problematisch bspw. ein Update der App gespielt werden kann. 

| Kriterium  | PEPP-PT      | DP3T         | DCTS          |
| -----------| -------------| -------------| -------------|
| <details><summary><b>Zugrundeliegendes Prinzip</b></summary>...beschreibt den tehnologischen Standard, nach welchem die Daten ausgetauscht und gespeichert werden.</details>  | <details><summary><b>Zentral</b></summary>Daten werden zentral auf einem Server oder ein Backend an Servern gespeichert.</details> | <details><summary><b>Dezentral</b></summary>Daten werden dezentral auf den Smartphones der App-User gespeichert.</details> | <details><summary><b>Dezentral</b></summary>Daten werden dezentral auf den Smartphones der App-User gespeichert.</details> |
| <details><summary><b>Ort der Speicherung der IDs</b></summary>...gibt an, wo die Ephermal IDs (kurz: IDs), respektive die sich stetig erneurnden IDs, gespeichert werden.</details>  | <details><summary><b>Server</b></summary>Daten werden zentral auf einem Server oder ein Backend an Servern gespeichert.</details> | <details><summary><b>Smartphone</b></summary>Daten werden dezentral auf einem Server oder ein Backend an Servern gespeichert.</details> | <details><summary><b>Smartphone</b></summary>Daten werden dezentral auf einem Server oder ein Backend an Servern gespeichert.</details> |
| <details><summary><b>Ort der Berechnung</b></summary>...gibt an, wie einfach bzw. problematisch bspw. ein Update der App gespielt werden kann.</details>  | <details><summary><b>Server</b></summary>Infektionsrisikoberechnung erfolgt auf einer zentralen Recheneinheit.</details> | <details><summary><b>Smartphone</b></summary>Infektionsrisikoberechnung erfolgt auf dem jeweiligen Smartphone des App-Nutzers.</details> | <details><summary><b>Smartphone</b></summary>Infektionsrisikoberechnung erfolgt auf dem jeweiligen Smartphone des App-Nutzers.</details> |
| <details><summary><b>Verfahren bei Aktualisierungen</b></summary>...gibt an, auf welcher Instanz die Infektionsrisikoberechnung erfolgt.</details>  | <details><summary><b>Broadcast an alle Geräte</b></summary>Zentrale Server entsendet das Update an alle Geräte.</details> | <details><summary><b>Pull je Gerät</b></summary>Die Nutzer\*innen der App müssen dem Update manuell zustimmen.</details> | <details><summary><b>Pull je Gerät</b></summary>Die Nutzer\*innen der App müssen dem Update manuell zustimmen.</details> |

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
* Wer entscheidet über Datenübertragung
* Kontakt-Graph-Generierung
* Wie lange werden die Dtaen gespeichert
* Was sieht der Server-Betreiber
* Was sieht die App
* Haltung gegenüber Open Source
* Kommerzialisierung
* Status Quo Apple / Google Schnittstellen

| Kriterium  | PEPP-PT      | DP3T         | DCTS          |
| -----------| -------------| -------------| -------------|
| <details><summary><b>Wer entscheidet über Datenübertragung</b></summary>...lorem ipsum.</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> |
| <details><summary><b>Kontakt-Graph-Generierung</b></summary>...lorem ipsum.</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> |
| <details><summary><b>Wie lange werden die Dtaen gespeichert</b></summary>...lorem ipsum.</details>  | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> | <details><summary><b>Lorem ipsum</b></summary>Lorem ipsum.</details> |



# Quellen


# PEPP-PT

# D3PT

# DCTS
