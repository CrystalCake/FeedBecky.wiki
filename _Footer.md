## Evaluierung

### Design Prinzipien

Bei der Entwicklung von IoT Produkten gibt es verschiedene Entwurfsmuster, wie Invisibility, Manual Override und Feedback, welche berücksichtigt und umgesetzt werden sollten. Wie wir diese Entwurfsmuster bei Feedbecky umgesetzt haben, wollen wir im folgenden kurz beschreiben. Da Feedbecky aus zwei Komponenten, Professoren Komponenten und Studentenkomponente besteht, werden beide jeweils getrennt betrachtet.

**Invisibility**

Feedbecky setzt Invisibility auf Seiten des Professors insoweit um, dass die komplette Logik zum Start der Vorlesung und der Freischaltung des RFID Readers der Studentenkomponente nur durch einfaches Auflegen der Karte gestartet werden. Es muss keine GUI bedient werden und es werden zum starten des Systems keine weiteren Schritte notwendig. Auch das Beenden der Vorlesung, inklusive dem Sperren der Studentenkomponente und dem Auswerten der Bewertungen wird durch einfaches wieder auflegen der Karte umgesetzt und erfordert ebenfalls keine weitere Interaktion.

Auf der Seite der Studenten gilt es ebenfalls nur den richtigen RFID Chip aufzulegen um eine entsprechende Bewertung abzugeben. Nach dem Auflegen des Chips kümmert sich das System um den Rest und es ist keine weitere Interaktion des Studenten notwendig.

**Manual Override**