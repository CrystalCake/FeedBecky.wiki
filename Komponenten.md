Feedbecky besteht bei dem PoC grundsätzlich aus zwei Komponenten, dem Kontrollsystem, das vom Professor bedient wird, sowie dem Bewertungssystem, das von den Studenten verwendet wird um die Vorlesung zu bewerten und einer Datenbank, die persistent die Erhaltenen Informationen verwaltet. 

## Kontrollsystem
![Bewertungsystem](https://raw.githubusercontent.com/CrystalCake/IoTFeedbackSystem/master/Images/Kontrollsystem.PNG)  
Das Kontrollsystem ist ein Rasperry Pi 4, der über einen RFID Scanner und einen Bildschirm verfügt. Er dient dem Professor, um Vorlesungen zu beginnen und sie zu beenden. Wenn eine Vorlesung beendet wird, so werden die erhaltenen Bewetungen für diese Vorlesung auf dem Bildschirm dargestellt.\

Auf der Seite des Professors ist das Python Skript sowohl für das Auslesen der RFID Chips, als auch für das Anzeigen der einzelnen Ansichten zuständig. Für das Auslesen der RFID Chips haben wir die Bibliothek "SimpleMRFFC522" verwendet, welche einfache Funktionen zum auslesen und beschreiben von RFID Chips mitbringt. Für die Ansichten des Professors wurde die Bibliothek "PyQt5" verwendet und zum Anzeigen der Bewertungen in einem Balkendiagramm die Erweiterung von PyQt5 "QtChart". Für die UI haben wir uns drei Ansichten überlegt, die durch Auflegen einer Professoren Karte durch wechseln. Zum Start des Programms zeigt der Bildschirm nur an, dass eine Karte aufgelegt werden soll. Nach dem Auflegen der Karte, werden die Informationen auf dieser ausgelesen und über das DAO mit der Datenbank abgeglichen. Das DAO liefert dann den Namen des Professors zurück und kümmert sich um die Logik zum Start der Vorlesung. Wurde ein Name erfolgreich zurückgeliefert, wechselt die Ansicht in den Vorlesungsbildschirm und zeigt den Namen des Professors, die Startzeit und aktuelle Dauer der Vorlesung an. Durch erneutes Auflegen der RFID Karte, wird dem DAO signalisiert, dass die Vorlesung beendet ist. Das DAO verarbeitet diese Information entsprechend und liefert die Bewertungen zurück. Mithilfe der QtChart Erweiterung werden diese Informationen als Balkendiagramm aufbereitet. Anschließend wechselt die Ansicht in den Bewertungsbildschirm und zeigt das Balkendiagramm an. Ein letztes Auflegen der Karte startet das Programm neu und zeigt wieder den Ursprungsbildschirm an.\

**Komponenten**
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

**Komponenten**
* Raspberry Pi Zero W
* RFID Leser

**Zustände**
Das Bewertungssystem verfügt über zwei Zustände die es einnimmt. 
* Keine Vorlesung
* Vorlesung
![Zustaende des Bewergungssystems](https://raw.githubusercontent.com/CrystalCake/IoTFeedbackSystem/master/Images/Bewertungssystem%20Zustaende.PNG)  


**Datenbank**\
Bei der Datenbank handelt es sich um eine relationale MySql Datenbank, die in dem PoC, wegen des Umfangs des Hackathons auf dem Kontrollsystem läuft. Sie verwaltet die Professoren, die Vorlesungen und die Bewertungen.
Struktur
