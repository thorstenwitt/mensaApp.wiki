## **Protokoll 						3. Meeting 09.11.16**
___Teilnehmer:___ Robert, Thorsten, Sascha, Christopher

**_Festlegungen:_**
* Die Mensen in Greifswald und Neubrandenburg werden zusätzlich in der App berücksichtigt (möglich durch neu offerierte Schnittstelle)
* Mensa Vital wird (unter [technischem] Vorbehalt) gesondert beworben
* App soll möglichst schnell im AppStore für eine geschlossene Gruppe von Testern zugänglich gemacht werden, um aktuellste APK schnell verteilen zu können und so zusätzlichen Input zu bekommen
* Zusatzstoffe werden in App ausgewiesen sowie ein Disclaimer erfasst

**_Agenda (Milestone I):_**

Einarbeitung Datenschnittstelle:
* XML ist invalide da z.B. „&“ untergebracht
* Workaround mit DOM-Parser fkt. soweit
* --- Erstmal Workaround nutzen
* --- Parallel diesbezügliche Anfrage an Studentenwerk

Datensynchronisierungsmodul:
* Siehe Iss#20 Code-Redundanzen: im Falle des Data-Sync-Modules im Moment keinen Handlungsbedarf
_Technischer Durchstich:_
* Erfolgreich

Refactoring:
* Passt bis auf ein paar kleine Änderungen die unmittelbar einfließen 

**_Ausblick:_**
* Wie soll die Aktualisierung der Daten gehandhabt werden?* Robert: DevVM + Softwarearchitektur (Epic/Issue 20)
* Implementierung der Datenschnittstelle in die App
* Implementierung des Datensynchronisierungsmoduls in die App
* Notwendige Vorbereitungen um App im PlayStore zu hosten (Checklisten,Richtlinien ect.)
* Fehlersuche (Datumsformat wenn OS Sprache EN und damit verbundene Probleme, Addition der Preise bei Preiskategorie != Student, Fehler beim laden der Mensadaten bei der Appwiederherstellung )
* Kontakt Studentenwerk bezüglich MensaVital und XML


******Kommender Termin ist der 16.11.2016 um 15:15 Uhr******
