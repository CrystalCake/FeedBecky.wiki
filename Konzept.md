# Konzept

## Minimal Valuable Product

## Geschäftsmodell

## Vorgehensweise
Nachdem die Grundidee für das Projekt in der Vorlesung entstanden war haben wir uns noch einmal an der Hochschule Reutlingen getroffen. Dabei haben wir den groben Aufbau des Projektes besprochen und uns dazu entschlossen mit einem Data Access Object zu arbeiten. Wir haben dann einmal sämtliche Datenbankzugriffe die für das Projekt benötigt werden und von welchem Pi aus diese getätigt werden festgehalten. 

![Vorbereitungstreffen](https://github.com/CrystalCake/FeedBecky/blob/master/Images/Vorbereitung_2.jpeg)

Anhand dieser Skizze haben wir das DAO implementiert. Hierzu haben wir das Projekt in verschiedene Teile aufgesplatet. Da Max schon erfahrung hatte im programmieren von UI in Python wurde ihm die UI Übertragen. Patrik, Thomas und Lukas haben das DAO und die dahinterliegende Logik dann unter sich aufgeteilt. Und haben dann das DAO getrennt voneinander implementiert und dann zusammengeführt. 

## Vorbereitung

![Konzept Entwurf](https://github.com/CrystalCake/IoTFeedbackSystem/blob/master/Images/Konzept.png)

Die Grundidee von FeedBecky ist es, dass der Professor eine Vorlesung durch auflegen seiner RFID-Karte (Studentenausweis) startet. Dies erstellt dann in einer Datenbank einen Eintrag für diese Vorlesung. Zu diesem Eintrag können die Studenten mit ihren RFID-Chips Bewertungen zu der Vorlesung abgeben. Der Professor bekommt zu dem noch die Vorlesungszeit auf seinem Bildschirm angezeit. 