Die Kamera kann für Object und Line-Tracking benutzt werden. Für das Object-Tracking sollte erst über die Software PixyMon v2 ein Objekt eingespeichert werden. Es können bis zu 7 verschiedene Signaturen(Objekte) eingespeichert werden. Über `camera.getObjectData(signature,draw)` können die Daten von einem eingespeicherten Objekt abgerufen werden. Dabei ist `signature` die Nummer der Signatur und draw ist vom Typ Boolean und  Sowohl für das Line-Tracking als auch für das Object-Tracking sind gute und gleichbleibende Lichtverhältnisse sehr wichtig. Deswegen hilft es oft, die Lampen and der Kamera über `lam_on()` anzustellen.
````
from pixy_camera import *
#Port des Sensors festlegen
camera = Camera(Port.S1)

camera.lamp_on()

x,y,w,h = camera.getObjectData(1,True)

````