## Workshop 2020: Wochenplan
Zeiten | [Montag](#montag) | [Dienstag](#dienstag) | [Mittwoch](#mittwoch) | [Donnerstag](#donnerstag) | [Freitag](#freitag) 
--- | :----: | :----: | :----: | :----: | :----:
ca. 3 Std | Vorstellung & [Python-Einführung](https://docs.google.com/presentation/d/1aI6rTUCZh44TUXAJdzgp6wt7Sxh3pLjRxMZmbWnKNWI/edit?usp=sharing) | Vortrag (Mapping & Localization) | Vortrag ([Navigation & Pfadplanung](https://docs.google.com/presentation/d/15HOqA70Mrh6I3eP-UNab66Sg0sgeqOG2uSebm-xTIYQ/edit?usp=sharing)) | Vortrag ([ROS](https://docs.google.com/presentation/d/1mzba1aMzlgfBEHp9-xDc4uGmQFEtLgeebZmmHCTofZc/edit?usp=sharing))| Vortrag ([Robotisches Lernen](https://docs.google.com/presentation/d/1kzirkYxHd4R91Nvk_e-gbj4pw4vbls22fDNMHgNzaEQ/edit?usp=sharing))
ca. 5 Std |Hindernis-erkennung [![Hinderniserkennung](https://github.com/ai-lab-science/LEGORoboticsPython/blob/master/Anleitungen/assets/MontagVideo.png)](https://cps.unileoben.ac.at/wp/MontagWorkshop.mp4)|Zustandsautomat [![Zustandsautomat](https://github.com/ai-lab-science/LEGORoboticsPython/blob/master/Anleitungen/assets/DienstagVideo.png)](https://cps.unileoben.ac.at/wp/DienstagWorkshop1.mp4)| Regelung und Line Following [![Regelung und Line Following](https://github.com/ai-lab-science/LEGORoboticsPython/blob/master/Anleitungen/assets/MittwochVideo.png)](https://cps.unileoben.ac.at/wp/MittwochWorkshop1.mp4)| Objekte sortieren mit CV [![Objekte sortieren mit Computer Vision](https://github.com/ai-lab-science/LEGORoboticsPython/blob/master/Anleitungen/assets/DonnerstagVideo.png)](https://cps.unileoben.ac.at/wp/DonnerstagWorkshop1.mp4)| Rennen & Lieferung [![Rennen / Lieferung](https://github.com/ai-lab-science/LEGORoboticsPython/blob/master/Anleitungen/assets/FreitagVideo.png)](https://cps.unileoben.ac.at/wp/FreitagWorkshop.mp4) 

Die Übersicht der Challenges der gestamten Woche ist [hier](https://docs.google.com/presentation/d/1x_CWw5qoZ-930bBC9982dZ9q80K4iDS1Qqf9k31roZs/edit#slide=id.p)! 

## Montag
Am ersten Tag beginnt der Workshop mit einer Vorstellungsrunde. Anschließend erfolgt die Einführung in die Programmiersprache Python und in die Arbeit mit den EV3 Robotern.
Danach werden die Roboter-Fahrzeuge optisch nach der belieben zusammengebaut. Wichtig für die erste Aufgabe ist die Monatge eines Ultraschallsensors an der Vorderseite des Roboters. Hierbei haben alle Roboter einen Differentialantrieb mit zwei Motoren.

Nach der Einarbeitung mit dem Ultraschallsensor, soll die erste Challenge der Woche implementiert werden. Das Ziel besteht darin, so schnell wie möglich gerade an ein Hindernis (z.B. eine Wand) heran zu fahren und dabei mit dem kleinsten Abstand dazu stehen zu bleiben. [Template: Hinderniserkennung](https://github.com/ai-lab-science/LEGORoboticsPython/blob/master/Templates/python_intro.py)

Lernziel:
* Python API für EV3 erkunden und anwenden
* Ansteuerung von Motoren
* Verwendung von Ultraschallsensoren

## Dienstag
Am Dienstag startet der Tag mit einem Vortrag zum Thema Mapping & Localization. Darauf folgt eine Einführung zu der Arbeit mit den Farbsensoren. Anschließend werden die Roboter mit einem Farbsensor, der vorne angebracht und nach unten gerichtet ist, erweitert.

Die Tageschallenge ist dabei die Implementierung eines Zustandsautomaten. Die Roboter sollen ihren Arbeitsraum erkunden, Hindernissen ausweichen und beim Erreichen eines farblich markierten Zielorts stehen bleiben. [Template: Zustandsautomat](https://github.com/ai-lab-science/LEGORoboticsPython/blob/master/Templates/state_machine.py)

Lernziel:
* Aufbau und Funktion eines Zustandsautomaten
* Verwendung von Farbsensoren

## Mittwoch
Am Mittwoch erfolgt ein Vortrag zum Thema Navigation & Pfadplanung. Es geht danach mit einem kurzen Einblick in die Odometrie, Kinematik und Regelung weiter. Die Roboter sollen nun mit jeweils zwei Farbsensoren ausgestattet werden, welche vorne angebracht und nach unten ausgerichtet werden sollen. 

Nun sollen die Roboter in der Lage sein im Konvoi zu fahren. In dieser Challenge sollen die Roboter einer Linie folgen und zu dem voraus fahrenden Roboter einen konstanten Abstand behalten. [Template: Konvoi](https://github.com/ai-lab-science/LEGORoboticsPython/blob/master/Templates/konvoi.py)

Lernziel:
* Implementierung von Line-Following
* Geschwindigkeitsregelung

## Donnerstag
Am Donnerstag gibt es einen Vortrag zur Roboter-Kommunikation mit ROS, inder der Aufbau sowie Funktionsweis kurz vorgestellt wird. Als nächstes erfolgt eine Einführung in die Kamerasensoren. Anschließend muss der ROboter auch mit der Kamera erweitert werden.

Die Tagesaufgabe ist hierbei das Sortieren von Objekten in einem Arbeitsraum (markieret durch eine Linie auf dem Boden). Beispielsweise müssen Würfel einer bestimmten Farbe detektiert und außerhab des Arbeitsraumes platziert werden, während andere nicht angerührt werden sollen. [Template: Objektdetektion](https://github.com/ai-lab-science/LEGORoboticsPython/blob/master/Templates/camera_intro.py)

Lernziel:
* Verwendung eines Kamerasensors
* Manipulation von Gegenständen in der Umgebung

## Freitag
Am letzten Tag ist der Vortrag über Robotisches Lernen. Nach einer kurzen Anleitung, wie eine Präsentation aufgebaut ist, erfolgt die Erstellung einer kleinen Präsentation über die Workshop-Woche und den gemeisterten Challenges. 

Die letzte Challenge der Woche ist ein Rennen, um die schellste Lieferung eines Objekts auf einer festgelegten Strecke. Dabei sollen die Roboter einer Linie folgen, ein Objekt detektieren, es greifen oder schieben und dann zum Zielpunkt fahren. Hierbei sollen alle vorher gelernten Funktionalitäten implemtiert und auf die Anwendung optimiert werden. [Template: ](https://github.com/ai-lab-science/LEGORoboticsPython/blob/master/Templates/color_sensor_intro.py)

Lernziel:
* Optimierung des Roboters und er Implemtierung auf die spezifische Aufgabenstellung

## Materialien
* [Bauanleitung für den Robot Educator](https://education.lego.com/de-de/product-resources/mindstorms-ev3/downloads/bauanleitungen-programmbeschreibungen#bauanleitung-f%C3%BCr-den-robot-educator)
* [Lösungen für die Challenges](https://github.com/ai-lab-science/LEGORoboticsPython/tree/master/Templates/Solutions)

<!--

[Python-Intro-Template](https://github.com/rueckert/LEGORoboticsPython/blob/master/Templates/python_intro.py) | [Farbsensor-Template](https://github.com/rueckert/LEGORoboticsPython/blob/master/Templates/color_sensor_intro.py)<br>[Zustandsautomat-Template](https://github.com/rueckert/LEGORoboticsPython/blob/master/Templates/state_machine.py) | [Regelungs-Template](https://github.com/rueckert/LEGORoboticsPython/blob/master/Templates/konvoi.py)<br>[Leistungsmessung-Template](https://github.com/rueckert/LEGORoboticsPython/blob/master/Templates/Energy_Consumption_Template.py) | [Kamera-Template](https://github.com/rueckert/LEGORoboticsPython/blob/master/Templates/camera_intro.py)-->
