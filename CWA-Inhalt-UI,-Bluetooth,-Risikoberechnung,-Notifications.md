**Alle genannten Packages beziehen sich auf packages innerhalb von de.rki.coronawarnapp**
## UI
- für die UI ist das gesamte package ui zuständig, allerdings sind die Hauptteile davon die packages main, onboarding, riskdetails, und information; Die zugehörigen xml-Layout Dateien liegen in der Projektstruktur deutlich weiter oben, außerhalb von de.rki.coronawarnapp in Corona-Warn-App -> res -> layout
- im package main, insbesondere der MainActivity wird die gesamte UI gestartet
- im package onboarding geschieht alles für die erstmalige registrierung des users, Zustimmen zu Notifications, Privacyinformationen, etc.
- im package riskdetails liegt das Fragment, welches das Risikolevel anzeigen soll
- im package information liegen die Fragmente für sämtliche zustzäliche Informationen, wie über das Team, Kontakt, Legales, Privacy, Technisches und die Terms&Conditions
## Bluetooth
- Registrierung des Bluetoothlisteners erfolgt in ui->main->MainActivity
- am Meisten wird bluetooth durch die Klassen ConnectivityHelper (util) und FormatterSettingsHelper (util->formatter) benutzt
## Risikoberechnung
- Die Risikoberechnung findet im TracingViewModel (ui->viewmodel) und RiskLevelRepository (storage) statt
## Notifications
- für Notifications sind die zwei Klassen NotificationConstants und NotificationHelper im package notification zuständig