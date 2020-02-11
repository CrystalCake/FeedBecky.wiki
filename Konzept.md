# Konzept

## Minimal Valuable Product
Für das MVP wurden folgende Funktionen definiert:
  - Starten von Vorlesungen durch den Professor
  - Abgabe von Bewertungen
  - Verschiedene Bewertungsmöglichkeiten
  - Auswertung der Bewertungen 
  - UI für den Professor um die Usability zu verbessern

  
Diese Funktionen sind aus unsere Sicht essentiel für das MVP da die Grundlegenden Funktionen des Systems darstellen. Alle diese Funktionen werden benötigt um das Produkt vorzustellen / zu demonstrieren. 

Folgende Funktionen wurden hintenangestellt:
- Feedback ob die Bewertung eingegangen ist
 - Authentication der RFID-Karten
 - Bewertungen an anderen Computern einsehen
 - Abfrage von Vorlesungsnamen über einen Kalender
 - Unterscheidbarkeit der Bewertungen nach User

Diese Funktionen wurden hintenangestellt da sie für das MVP nicht benötigt werden. Diese Funktionen ermöglichen zwar die Funktionalitäten sowie die Usability von FeedBecky zu verbessern und zu erweitern sind jedoch nicht erfolderlich um das Produkt zu demonstrieren. Das User-Feedback haben wir letzentlich trotzdem implementiert da wir noch ein wenig Zeit hatten und es mit relativ wenig Aufwand umsetzbar war.

## Geschäftsmodell
### Value Proposition

![Value Proposition](https://github.com/CrystalCake/FeedBecky/blob/master/Images/Value%20Prop.png)

## Vorgehensweise

### Themenfindung
Wir hatten uns als Gruppe bereits vor der Themenvergabe zusammengefunden. Nach der Vorstellung der Hackaton Projekte diskutierten wir über mögliche Themen und deren Umsetzung. Da uns das Thema Feedback zu Vorlesungen am meisten Interessiert hat wählten wir das Embedded Feedback System. Wir diskutierten in der Gruppe über mögliche Umsetzungen des Themas und einigten uns auf die Bewertung durch RFID Chips. Daraufhin planten wir die weiteren notwendigen Komponenten.


### Kick-Off Termin
Nachdem die Grundidee für das Projekt in der Vorlesung entstanden war haben wir uns noch einmal an der Hochschule Reutlingen getroffen. Dabei haben wir den groben Aufbau des Projektes besprochen und uns dazu entschlossen mit einem Data Access Object zu arbeiten. Wir haben dann einmal sämtliche Datenbankzugriffe die für das Projekt benötigt werden und von welchem Pi aus diese getätigt werden festgehalten. 

![Vorbereitungstreffen](https://github.com/CrystalCake/FeedBecky/blob/master/Images/Vorbereitung_2.jpeg)

Anhand dieser Skizze haben wir das DAO implementiert. Hierzu haben wir das Projekt in verschiedene Teile aufgesplatet. Da Max schon erfahrung hatte im programmieren von UI in Python wurde ihm die UI Übertragen. Patrik, Thomas und Lukas haben das DAO und die dahinterliegende Logik dann unter sich aufgeteilt. Und haben dann das DAO getrennt voneinander implementiert und dann zusammengeführt. 

## Vorbereitung

![Konzept Entwurf](https://github.com/CrystalCake/IoTFeedbackSystem/blob/master/Images/Konzept.png)

Die Grundidee von FeedBecky ist es, dass der Professor eine Vorlesung durch auflegen seiner RFID-Karte (Studentenausweis) startet. Dies erstellt dann in einer Datenbank einen Eintrag für diese Vorlesung. Zu diesem Eintrag können die Studenten mit ihren RFID-Chips Bewertungen zu der Vorlesung abgeben. Der Professor bekommt zu dem noch die Vorlesungszeit auf seinem Bildschirm angezeit. 