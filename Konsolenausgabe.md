Solange der EV3 mit dem Computer verbunden ist, lassen sich Konsolenausgaben machen. Dies ist sehr wichtig, da es ohne Zwischenausgaben sehr schwer ist zu erkennen, an welcher Stelle im Programm der EV3 gerade ist. Dies funktioniert über `print`.
````
# Gibt "hello world" in der Konsole aus. Die Anführungszeichen sind notwendig 
# um zu Kennzeichnen, dass es sich um einen String (Wort) handelt
print("hello world")

#Deklariere eine Variable mit dem Namen "alter" und setzte sie auf 21
alter = 21

#Gebe die Variable zusammen mit zwei anderen Strings aus. Die Variable ist ein Integer (Zahl), deswegen muss sie
# mit der str() Methode in ein String konvertiert werden. Dies wird "Ich bin 21 Jahre alt" ausgeben.
print("Ich bin "+str(alter)+" Jahre alt")