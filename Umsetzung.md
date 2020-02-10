## Implementierung des Prototypen

Zur Implementierung des Prototypen wurden mehrere Pyhton Skripte und eine Datenbank verwendet.

**Professoren Komponente & UI**

Auf der Seite des Professors ist das Python Skript sowohl für das Auslesen der RFID Chips, als auch für das Anzeigen der einzelnen Ansichten zuständig. Für das Auslesen der RFID Chips haben wir die Bibliothek "SimpleMRFFC522" verwendet, welche einfache Funktionen zum auslesen und beschreiben von RFID Chips mitbringt. Für die Ansichten des Professors wurde die Bibliothek "PyQt5" verwendet und zum Anzeigen der Bewertungen in einem Balkendiagramm die Erweiterung von PyQt5 "QtChart". Für die UI haben wir uns drei Ansichten überlegt, die durch Auflegen einer Professoren Karte durch wechseln. Zum Start des Programms zeigt der Bildschirm nur an, dass eine Karte aufgelegt werden soll. Nach dem Auflegen der Karte, werden die Informationen auf dieser ausgelesen und über das DAO mit der Datenbank abgeglichen. Das DAO liefert dann den Namen des Professors zurück und kümmert sich um die Logik zum Start der Vorlesung. Wurde ein Name erfolgreich zurückgeliefert, wechselt die Ansicht in den Vorlesungsbildschirm und zeigt den Namen des Professors, die Startzeit und aktuelle Dauer der Vorlesung an. 
Durch erneutes Auflegen der RFID Karte, wird dem DAO signalisiert, dass die Vorlesung beendet ist. Das DAO verarbeitet diese Information entsprechend und liefert die Bewertungen zurück. Mithilfe der QtChart Erweiterung werden diese Informationen als Balkendiagramm aufbereitet. Anschließend wechselt die Ansicht in den Bewertungsbildschirm und zeigt das Balkendiagramm an. Ein letztes Auflegen der Karte startet das Programm neu und zeigt wieder den Ursprungsbildschirm an.

## Evaluierung

### Design Prinzipien

Bei der Entwicklung von IoT Produkten gibt es verschiedene Entwurfsmuster, wie Invisibility, Manual Override und Feedback, welche berücksichtigt und umgesetzt werden sollten. Wie wir diese Entwurfsmuster bei Feedbecky umgesetzt haben, wollen wir im folgenden kurz beschreiben. Da Feedbecky aus zwei Komponenten, Professoren- und Studentenkomponente, besteht werden beide jeweils getrennt betrachtet.

**Invisibility**

Feedbecky setzt Invisibility auf Seiten des Professors insoweit um, dass die komplette Logik zum Start der Vorlesung und der Freischaltung des RFID Readers der Studentenkomponente nur durch einfaches Auflegen der Karte gestartet werden. Es muss keine GUI bedient werden und es werden zum starten des Systems keine weiteren Schritte notwendig. Auch das Beenden der Vorlesung, inklusive dem Sperren der Studentenkomponente und dem Auswerten der Bewertungen wird durch einfaches wieder auflegen der Karte umgesetzt und erfordert ebenfalls keine weitere Interaktion.

Auf der Seite der Studenten gilt es ebenfalls nur den richtigen RFID Chip aufzulegen um eine entsprechende Bewertung abzugeben. Nach dem Auflegen des Chips kümmert sich das System um den Rest und es ist keine weitere Interaktion des Studenten notwendig.

**Manual Override**

Ein manuelles Überschreiben des Systems wird auf Seiten des Professors dann notwendig, wenn eine Vorlesung aus versehen gestartet oder beendet wird. In beiden Fällen, kann das System einfach überschrieben werden. Im Fall einer aus versehen gestarteten Vorlesung, kann der Professor die Karte erneut auflegen um die Vorlesung zu beenden, da in diesem Fall keine Bewertungen eingehen berücksichtigt Feedbecky Vorlesungen ohne Bewertungen nicht in den Gesamtbewertungen. Die falsch gestartete Vorlesung hätte in diesem Fall also keine Auswirkungen. Das gleiche gilt für Vorzeitig beendete Vorlesungen, da auch in diesem Fall noch keine Bewertungen eingegangen sind.

Bei Studenten wird ein manuelles Überschreiben notwendig, wenn eine falsche Bewertung abgegeben wurde. Für diesen Fall, machen wir uns die Eigenschaft einer UUID von RFID Chips zunutze. Wird der gleiche Chip in einer Vorlesung ein zweites mal aufgelegt, wird die abgegebene Bewertung rückgängig gemacht. Das verhindert auf der einen Seite das ein Student mehrere Bewertungen abgeben kann und bietet eine Möglichkeit das System manuell zu Überschreiben, obwohl es nur eine einzige Interaktionsmöglichkeit (über Auflegen der RFID Chips) mit dem System gibt. 

**Feedback**

Feedback über den aktuellen Zustand des Systems erhält der Professor über den eingebauten Bildschirm. Wird eine Vorlesung durch Auflegen der Karte gestartet, ändert sich die Ansicht auf dem Bildschirm und zeigt den Namen des Professors, die Startzeit und die aktuelle Dauer der Vorlesung an. Bei jedem Auflegen der Karte ändert sich die Ansicht des Bildschirms und gibt dem Professor damit Feedback.

Für den Student ist als Feedback nur wichtig, ob der aufgelegte Chip erkannt wurde und die Bewertung damit korrekt eingegangen ist. Da der RFID Reader in unserem Fall kein eigenes Feedback gegeben hat, haben wir eine zusätzliche LED mit dem Raspberry Pi der Studenten verkabelt. Diese leuchtet jedes mal wenn ein Chip korrekt gelesen wurde für eine Sekunde auf. Der Student kann also am Aufleuchten der LED erkennen ob die Bewertung korrekt verbucht wurde oder nicht.

### Wertschöpfungsstufen nach Fleisch et al (2014)

Basierend auf den Wertschöpfungsstufen nach Fleisch et al (2014) haben wir uns damit auseinander gesetzt, welche Komponenten je Schicht für das MVP relevant sind. Das Modell stellt die Lösung als Kombination von Funktionen der physischen und der digitalen Wert dar. Der Kundennutzen wird zwar primär durch den Digitalen Service auf oberster Ebene adressiert. Dieser kann jedoch nur durch die effektive Kombination der beiden Welten realisiert werden.

![](https://github.com/CrystalCake/IoTFeedbackSystem/blob/master/Fleischformel.png?raw=true)

### Smart Object Computer / Einbettung

Bei Feebecky stellt für beide Komponenten ein Raspberry Pi einen Smart Object Computer dar. Durch ihn werden die RFID Karten & Chips (Professor & Student) und auf der Professor Seite auch der Bildschirm als "Thing" mit dem Internet und einer dort liegenden Datenbank vernetzt. Die Kommunikation mit den RFID Readern wird über die GPIO Header des Raspberry Pi realisiert. Auf der Seite des Professors, wird zusätzlich eine Verbindung zum Bildschirm über HDMI umgesetzt. Da RFID Chips auch beschreibbar sind, wird für jeden Chip und jede Karte ein entsprechender Wert hinterlegt der mithilfe eines Python Skripts auf den Raspberry Pis in der Datenbank hinterlegt und ausgelesen werden kann. Die Python Skripte sorgen dafür, dass die komplette Kommunikation mit dem System nur über die RFID Chips erfolgen kann und jedes Auflegen der Chips richtig interpretiert und verarbeitet wird.

### Beseitigung von Medienbrüchen

Traditionelle Feedback Systeme haben meistens eines von zwei Problemen. Entweder sie sind einfache Knöpfe am Ausgang eines Raumes und zählen wie häufig ein Knopf gedrückt wurde. Sie können zum Schluss nur angeben wie häufig ein Knopf im Raum gedrückt wurde. Wenn man dieses System in Vorlesungen anwenden möchte, muss der Professor nach jeder Vorlesung aktiv das System auslesen und dann selbst einer entsprechenden Vorlesung zuordnen. Außerdem muss er das System zurücksetzen, dass der nächste Professor nicht noch alte Bewertungen mitzählt. Oder sie sind Komplexe Systeme, bei denen der Professor sich erst aktiv einloggen muss, dann eine Vorlesung aus einem Verzeichnis heraussuchen und diese dann manuell starten muss. Der Student hat dann meistens eine Auswahl von Knöpfen beim Ausgang, die jedoch keinen Missbrauch durch mehrfaches Drücken der Knöpfe verhindern können. Beides stellt keine optimale Lösung dar, da der entstehende Overhead viele vor der Durchführung eines so erhobenen Feedbacks abschrecken würde.

Medienbrüche, wie sie bei herkömmlichen Feedback Systemen auftreten, sollen durch Feebecky minimiert werden. Auf Seiten des Professors wird sowohl das manuelle Auswählen des Nutzers oder die Eingabe von Login Credentials, als auch die Auswahl der aktuell aktiven Vorlesung und den Start dieser durch einfaches Auflegen seiner Karte ersetzt. Durch das Auflegen der Karte des Professors wird auch der RFID Reader der Studenten aktiv, was dafür sorgt, dass die Bewertungen der Studenten auch direkt der aktiven Vorlesung zugeordnet werden können. Auf Seiten der Studenten muss beim verlassen des Raumes nur noch der entsprechende Chip über den RFID Reader gezogen werden und eine entsprechende Bewertung ist abgegeben. Durch die UUID der RFID Chips wird hier zudem Missbrauch durch mehrfaches auflegen unterbunden.
Als Resultat steht ein einfach zu bedienendes System mit kaum notwendigen Interaktionen, welches aber trotzdem aussagekräftiges Feedback liefert.