Feedbecky besteht bei dem PoC grundsätzlich aus zwei Komponenten, dem Kontrollsystem, das vom Professor bedient wird, sowie dem Bewertungssystem, das von den Studenten verwendet wird um die Vorlesung zu bewerten und einer Datenbank, die persistent die Erhaltenen Informationen verwaltet. 

## Kontrollsystem
![Bewertungsystem](https://raw.githubusercontent.com/CrystalCake/IoTFeedbackSystem/master/Images/Kontrollsystem.PNG)  
Das Kontrollsystem ist ein Rasperry Pi 4, der über einen RFID Scanner und einen Bildschirm verfügt. Er dient dem Professor, um Vorlesungen zu beginnen und sie zu beenden. Wenn eine Vorlesung beendet wird, so werden die erhaltenen Bewetungen für diese Vorlesung auf dem Bildschirm dargestellt.
Komponenten
* Raspberry Pi 4
* RFID Leser
* Bildschirm

**Zustände**
* Bereit
* Vorlesung
* Auswertung
![Zustaende des Bewergungssystems](https://raw.githubusercontent.com/CrystalCake/IoTFeedbackSystem/master/Images/Kontrollsystem%20Zustaende.PNG)  

## Bewertungssystem
![Bewertungsystem](https://raw.githubusercontent.com/CrystalCake/IoTFeedbackSystem/master/Images/Bewertungssystem.PNG)  
Bei dem Bewertungssystem handelt es sich um einen Raspberry Pi Zero W, der mit einem RFID Scanner versehen wurde. Eine LED  wurde zusätzlich angebracht um erfolgreiche Bewertungsabgaben zu kommunizieren.\

Sobald es gestartet wurde, wartet das Bewertungssytem auf eine Vorlesung aktive in dem zugewiesenem Raum. Eine aktive Vorlesung zeichnet sich dadurch aus, dass das Startdatum und Uhrzeit identisch ist mit dem Enddatum. Wenn es keine aktive Vorlesung gibt, prüft das System alle paar Sekunden ob es inzwischen eine aktive Vorlesung gibt.\
Sobald eine aktive Vorlesung erkannt wurde, wird die ID der Vorlesung erfasst der RFID Leser abgefragt um Bewertungen zu erhalten. Jede Bewertung wird mit der dazugehörigen VorlesungsID in die Datenbank übertragen. Nach erfolgreicher Bewertung wird wieder geprüft ob die vorlesung aktiv ist und wenn dies der Fall ist, wird wieder die ID erhalten und auf eine RFID eingabe gewartet. Falls die Vorlesung jedoch schon beendet sein sollte, wird auf eine neue Vorlesung gewartet.

Komponenten
* Raspberry Pi Zero W
* RFID Leser

**Zustände**\
Das Bewertungssystem verfügt über zwei Zustände die es einnimmt. 
* Keine Vorlesung
* Vorlesung
![Zustaende des Bewergungssystems](https://raw.githubusercontent.com/CrystalCake/IoTFeedbackSystem/master/Images/Bewertungssystem%20Zustaende.PNG)  


**Datenbank**\
Bei der Datenbank handelt es sich um eine relationale MySql Datenbank, die in dem PoC, wegen des Umfangs des Hackathons auf dem Kontrollsystem läuft. Sie verwaltet die Professoren, die Vorlesungen und die Bewertungen.
Struktur
