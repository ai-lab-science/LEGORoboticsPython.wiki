Tools und Demos für die Python-Entwicklung mit dem Lego Mindstorm EV3 und EV3Dev

## [Getting Started](Getting-Started)
### Voraussetzung
* Visual Studio Code mit der Erweiterung [LEGO® MINDSTORMS® EV3 MicroPython](https://marketplace.visualstudio.com/items?itemName=lego-education.ev3-micropython)
* Einen EV3 mit einer microSD-Karte worauf das [Micropython Image](https://education.lego.com/en-us/support/mindstorms-ev3/python-for-ev3) installiert ist

<a name="workshop"></a>
### Hinweis zum Workshop 2020
**Visual Studio Code muss auf den Schulrechnern über die Verknüpfung auf dem Desktop gestartet werden. Ansonsten wird die notwendige Erweiterung nicht geladen.**


<a name="vscode"></a>
### Visual Studio Code Interface
<img src="https://raw.githubusercontent.com/rueckert/LEGORoboticsPython/master/Anleitungen/assets/Interface.png" width="300">

<a name="start"></a>

<a name="connection"></a>
#### Verbindung herstellen
Durch die EV3 MicroPython Erweiterung kann man mit dem EV3DEV Device Browser in Visual Studio Code eine Verbindung mit dem EV3 herstellen.

<img src="https://raw.githubusercontent.com/rueckert/LEGORoboticsPython/master/Anleitungen/assets/ConnectGuide1.png" width="300">

##### USB
Wenn der EV3 über USB verbunden ist, sollte er automatisch erkannt werden. Falls er nicht erkannt wird, kann man über `I don't see my device` die IP-Adresse angeben, die im EV3 in dem Tethering Menü angezeigt wird(Normalerweise 192.168.0.1). Wenn weiterhin Verbindungsprobleme auftreten, sollte in den Netzwerkeinstellungen des EV3s die Option `Tethering gadget`aktiviert werden.

<img src="https://raw.githubusercontent.com/rueckert/LEGORoboticsPython/master/Anleitungen/assets/ConnectGuide2.png" width="400">

##### WLAN
Um den EV3 über WLAN zu verbinden muss der PC und der EV3 im gleichen Netzwerk sein. Auf dem EV3 kann man sich einfach über das Interface verbinden:

<img src="https://raw.githubusercontent.com/rueckert/LEGORoboticsPython/master/Anleitungen/assets/WLANGuide1.png" width="150"><img src="https://raw.githubusercontent.com/rueckert/LEGORoboticsPython/master/Anleitungen/assets/WLANGuide2.png" width="150"><img src="https://raw.githubusercontent.com/rueckert/LEGORoboticsPython/master/Anleitungen/assets/WLANGuide3.png" width="150"><img src="https://raw.githubusercontent.com/rueckert/LEGORoboticsPython/master/Anleitungen/assets/WLANGuide4.png" width="150"><img src="https://raw.githubusercontent.com/rueckert/LEGORoboticsPython/master/Anleitungen/assets/WLANGuide7.png" width="150">

Falls der EV3 weiterhin nicht automatisch erkannt wird, gehe in Visual Studio Code auf `I don't see my device` und gebe anschließend einen Namen für die Verbindung und die IP-Adresse des EV3 an. 

<img src="https://raw.githubusercontent.com/rueckert/LEGORoboticsPython/master/Anleitungen/assets/WLANGuide6.png" width="400">

Die IP-Adresse wird in der oberen, linken Ecke des Menüs angezeigt.

<img src="https://raw.githubusercontent.com/rueckert/LEGORoboticsPython/master/Anleitungen/assets/WLANGuide8.png" width="150">

<a name="new_project"></a>
#### Neues Projekt erstellen
Ein neues Projekt kann man erstellen, indem man auf die EV3 Erweiterung klickt und `Create a new project` auswählt.

<img src="https://raw.githubusercontent.com/rueckert/LEGORoboticsPython/master/Anleitungen/assets/NewProject.png" width="200">
In dem neu erstellten Projekt wird automatisch eine main.py Datei angelegt die alle wichtigen Klassen importiert und einen Piepton spielt. Wenn man sich also später keine Gedanken darüber machen möchte welche Klassen man importiert, kann man in jeder Klasse einfach wie in der main.py alles Wichtige importieren:

```
from pybricks.hubs import EV3Brick
from pybricks.ev3devices import (Motor, TouchSensor, ColorSensor,
                                 InfraredSensor, UltrasonicSensor, GyroSensor)
from pybricks.parameters import Port, Stop, Direction, Button, Color
from pybricks.tools import wait, StopWatch, DataLog
from pybricks.robotics import DriveBase
from pybricks.media.ev3dev import SoundFile, ImageFile
```

In der ersten Zeile von jedem Python-Skript muss angegeben werden, welche Version von Python benutzt wird. In diesem Fall ist das also: 

```#!/usr/bin/env pybricks-micropython```

<a name="execute_program"></a>
#### Programm ausführen
Wenn der EV3 über USB oder WLAN verbunden ist, kann das Programm oben unter Debug -> Start Debugging ausgeführt werden (Alternativ F5).
Welche Datei ausgeführt wird, kann in /.vscode/launch.json festgelegt werden. Bei einem neuen Projekt wird dort standardmäßig main.py ausgeführt. 
````
{
	"version": "0.2.0",
	"configurations": [
		{
			"name": "Download and Run",
			"type": "ev3devBrowser",
			"request": "launch",
			"program": "/home/robot/${workspaceRootFolderName}/Name_der_auszufuehrenden_Datei.py"
		}
	]
}
````

 
 [Dokumentation](Dokumentation)


## Brick Funktionen 
* [Konsolenausgabe](Konsolenausgabe)
* [Display](Display)
* [Buttons](Buttons)
* [Lautsprecher](Lautsprecher)
  
## Motoren
* [Motoren](Motoren)

## Sensoren
*   [Berührungssensor](Berührungssensor)

*   [Ultraschallsensor](Ultraschallsensor)

*   [Gyrosensor](Gyrosensor)

*   [Farbsensor](Farbsensor)

*   [Inertial Measurement Unit](Inertial-Measurement-Unit)

*   [Time-of-Flight Sensor](Time-of-Flight-Sensor)
*   [Pixy 2 Kamera](Kamera)


## Workshop 2020

* [Wochenplan](Wochenplan)

* [Challenges](Challenges)

* [Bauanleitung](Bauanleitung)

 [Bekannte Probleme](Bekannte-Probleme)
