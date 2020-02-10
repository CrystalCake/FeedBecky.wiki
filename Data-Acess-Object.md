Die Feedbecky Komponenten befinden sich im selben Netzwerk und kommunizieren lediglich mit der Datenbank, die in dem PoC sich ebenfalls auf dem Kontrollsystem befindet. Dafür wurde ein Data Acces Object erstellt, dass alle Funktionalitäten für die Komponenten beherbergt. Folgend werden die Zugriffe aufgezeigt.



## Kontrollsystem Funktionen
Das sind die Funktionen die das Kontrollsystem verwendet um Vorlesungen zu erstellen, zu beenden und Informationen über diese zu erhalten.

**Hole Namen vom Professor**
```   
    def get_prof_name(prof_ID):
        cursor.execute("SELECT * FROM user where id=%s", prof_ID)
        records = cursor.fetchall()
        for row in records:
            return row[1]
        return 0;
```
Durch diese Funktion erhält das Kontrollsystem den zu der Karten-ID passenden Namen vom Professor, der gerade eine Vorlesung gestartet hat.

**Erstelle Vorlesung**
```
    def create_vorlesung(prof_id, lec_name):
        cursor.execute("INSERT INTO Vorlesung (name, profID, raum) VALUES (%s, %s, %s)", [lec_name, prof_id, raum])\
        cursor.execute("SELECT id FROM Vorlesung "\
        "WHERE name = %s "\
        "AND profID = %s "\
        "AND raum = %s"\
        "AND startDatum = endDatum", [lec_name, prof_id, raum])\
        return cursor.fetchall()[0][0]
```
Diese Funktion wird von dem Kontrollsystem aufgerufen, wenn der Profesor seine Karte auf das RFID panel setzt um eine Vorlesung zu starten. Beim erstellen einer Vorlesung wird das Startdatum und das Enddatum auf den gleichen Zeitpunkt des Beginns gesetzt. Diese übereinstimmung wird folgend als zeichen einer laufenden Vorlesung genommen. Nachdem die Vorlesung eröffnet wurde, wird ihre ID in der Datenbank gesucht und zurückgegeben.

**Beende Vorlesung**
```
    def update_vorlesung(vorlesungs_ID):
        cursor.execute("UPDATE Vorlesung SET endDatum = current_timestamp() WHERE id=%s", [vorlesungs_ID])
        return 0;
```
Mit der aus der Erstellung erhaltenen Vorlesungs-ID, wird bei einem erneuten auflegen der Karte diese Vorlesung geschlossen, indem das Enddatum auf den Momemntanen Zeitpunkt aktualisiert wird. 

**Get Bewertungen**
```
    def get_bewertungen(vorlesungs_ID):
        cursor.execute("SELECT COUNT(*) FROM Bewertung WHERE vorlesungsID=%s AND wert=1", [vorlesungs_ID])
        records = cursor.fetchall()
        for row in records:
            wert_1 = row[0]
        
        cursor.execute("SELECT COUNT(*) FROM Bewertung WHERE vorlesungsID=%s AND wert=2", [vorlesungs_ID])
        records = cursor.fetchall()
        for row in records:
            wert_2 = row[0]
    
        cursor.execute("SELECT COUNT(*) FROM Bewertung WHERE vorlesungsID=%s AND wert=3", [vorlesungs_ID])
        records = cursor.fetchall()
        for row in records:
            wert_3 = row[0]
    
        cursor.execute("SELECT COUNT(*) FROM Bewertung WHERE vorlesungsID=%s AND wert=4", [vorlesungs_ID])
        records = cursor.fetchall()
        for row in records:
            wert_4 = row[0]
    
        cursor.execute("SELECT COUNT(*) FROM Bewertung WHERE vorlesungsID=%s AND wert=5", [vorlesungs_ID])
        records = cursor.fetchall()
        for row in records:
            wert_5 = row[0]
        return (wert_1, wert_2, wert_3, wert_4, wert_5)
```
Nach dem Beenden einer aktiven Vorlesung, werden die für diese sepzielle Vorlesungs-ID abgegeben Berwertungen aus der Datenbank geholt und zusammen zurückgegeben. 

## Bewertungssystem Funktionen
Hierbei handelt es sich um die Funktionen, die das Bewertungssystem verwendet, um den Studenten die Möglichkeit zu geben Vorlesungen zu bewerten.
 

**Hole ID von laufender Vorlesung**
```
    def get_open_vorlesungs_id(raum):
        cursor.execute("SELECT id FROM Vorlesung WHERE startDatum = endDatum AND raum=%s",[str(raum)])
        records = cursor.fetchall()
        if records.__len__() > 0:
            return records[0][0]
        else:
            return 0
```
Durch diese Funktion, erfährt das Bewertungssystem ob eine Vorlesung in ihrem gesetzten Raum aktiv ist. Wenn dies der Fall ist, erhäklt es die entsprechende Vorlesungs-ID sonst den Wert 0.

**Gebe Bewertung ab**
```
    def post_bewertung(wert, vorlesungs_ID):
        cursor.execute("INSERT INTO Bewertung (wert, vorlesungsID) VALUES (%s, %s)", [wert, vorlesungs_ID])
        return 0;
```
Hier wird zu der Vorlesungs-ID eine Bewertung abgegeben.


## Mögliche Funktionen

**Hole alle Vorlesungen vom Professor**
```
    def get_vorlesungen(prof_ID):
        cursor.execute("SELECT * FROM Vorlesung WHERE id=%s", [prof_ID])
        return cursor.fetchall()
```
