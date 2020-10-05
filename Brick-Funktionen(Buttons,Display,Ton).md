Der EV3 verfügt über ein Display und einen Lautsprecher. Das ist ebenfalls sehr nützlich um auszugeben an welcher Stelle im Programm er sich gerade befindet. Am einfachsten lässt sich das Display über `screen.print()` und der Lautsprecher über `speaker.beep()` ansprechen. Die Tasten des EV3 sind sehr nützlich um beispielsweise das Programm zu beenden oder Parameter des Programms während der Laufzeit zu verändern. Die aktivierten Tasten kann man durch `buttons.pressed()` bekommen. Mögliche Buttons sind: `DOWN, LEFT, CENTER, RIGHT, UP`. Bilder können über die `Image`-Klasse geladen werden und über `screen.load_image` gezeichnet werden. Das Laden der Bilder von der SD-Karte kann etwas dauern, also sollte es möglichst nicht in einer Schleife ausgeführt werden.

````
#!/usr/bin/env pybricks-micropython
from pybricks.hubs import EV3Brick
from pybricks.parameters import Button, Color
from pybricks.tools import (wait, print)
from pybricks.media.ev3dev import Image, ImageFile


#Erstelle ein EV3-Objekt
ev3 =EV3Brick()

#Püfe ob der untere Button gedrückt wurde
down_pressed = Button.DOWN in ev3.buttons.pressed()

#Spiele einen Ton
ev3.speaker.beep()

#Zeige den Text "Hallo" auf dem Display
ev3.screen.print("Hallo")

#Lade eines der von Lego bereitgestellten Bilder. 
image1 = Image(ImageFile.WINKING)

# Alternativ kann auch ein png geladen werden
image2 = Image("DemoPic.png")

# Zwischen Laden des Bildes und dem Zeichnen 
# sollte am Besten etwas Zeit liegen(wenige Milisekunden reichen)
wait(3000)

# Zeichne das erste Bild
ev3.screen.load_image(image1)

wait(2000)

#Lösche alles was vorher auf dem Display angezeigt wurde
ev3.screen.clear()

# Zeichne das zweite Bild
ev3.screen.load_image(image2)

# Stelle das Statuslicht auf Rot
ev3.light.on(Color.RED)
````