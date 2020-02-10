Feedbecky besteht bei dem PoC grundsätzlich aus zwei Komponenten, dem Kontrollsystem, das vom Professor bedient wird, sowie dem Bewertungssystem, das von den Studenten verwendet wird um die Vorlesung zu bewerten und einer Datenbank, die persistent die Erhaltenen Informationen verwaltet. 

## Kontrollsystem
Das Kontrollsystem ist ein Rasperry Pi 4, der über einen RFID Scanner und einen Bildschirm verfügt. Er dient dem Professor, um Vorlesungen zu beginnen und sie zu beenden. Wenn eine Vorlesung beendet wird, so werden die erhaltenen Bewetungen für diese Vorlesung auf dem Bildschirm dargestellt.
Komponenten
* Raspberry Pi 4
* RFID Leser
* Bildschirm

Zustände
* Bereit
* Vorlesung
* Auswertung
![Zustaende des Bewergungssystems](img/path.png)

## Bewertungssystem
Bei dem Bewertungssystem handelt es sich um einen Raspberry Pi Zero W der mit einem RFID Scanner versehen wurde und einer LED um erfolgreiche Bewertungsabgaben zu kommunizieren.

Komponenten
* Raspberry Pi Zero W
* RFID Leser

Zustände\
Das Bewertungssystem verfügt über zwei Zustände die es einnimmt. 
* Keine Vorlesung
* Vorlesung
![Zustaende des Bewergungssystems](img/path.png)


Datenbank
Bei der Datenbank handelt es sich um eine relationale MySql Datenbank, die in dem PoC, wegen des Umfangs des Hackathons auf dem Kontrollsystem läuft. Sie verwaltet die Professoren, die Vorlesungen und die Bewertungen.
Struktur
