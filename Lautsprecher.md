Der Lautsprecher kann genutzt werden um Töne zu spielen(`speaker.beep()`) oder um Sprachausgaben zu machen(`speaker.say()`). Für die Sprachausgabe sollte die Ausgabesprache mit `set_speech_options('de')` eingestellt werden. Die Lautstärke kann über `set_volume()` festgelegt werden. Außerdem können über `speaker.play_file()` andere Sound-Dateien abgespielt werden.
````
#Spiele einen Ton
ev3.speaker.beep()

# Die Sprachausgabe des EV3s auf Deutsch stellen. 
# Für Ausgaben in Englisch kann dieser Schritt weggelassen werden
ev3.speaker.set_speech_options('de')

# Der übergebene Text wird über die Lautsprecher mit text-to-speech ausgegeben
ev3.speaker.say("Das ist ein Test")

# Stelle die Lautstärke auf 20%
ev3.speaker.set_volume(20)

ev3.speaker.say("Jetzt spreche ich leiser")
````