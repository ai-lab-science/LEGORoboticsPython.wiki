Der Berührungssensor ist der einfachste Sensor. Er kann nur messen ob er gedrückt ist oder nicht.
````
#Touchsensor auf Port 4
touchSensor = TouchSensor(Port.S4)

#Zustand des Berührungssensor lesen
is_pressed = touchSensor.pressed()
````