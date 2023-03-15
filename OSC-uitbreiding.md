Nadat we de vorige keer samen (succesvol) hebben uitgevogeld hoe we überhaupt OSC ontvangen in C++, ben ik vandaag verder gegaan om meerdere parameters tegelijk te ontvangen. 

Het was lastig om te vinden waar ik dit kon toevoegen, ik heb geprobeerd om nieuwe classes te maken of om het "path" binnen in de class telkens te veranderen. Uiteindelijk bleek het een stuk makkelijker te zijn dan ik dacht; .set_callback() aanroepen in de main() met alle verschillende paths die je uit wil lezen. Vervolgens kan je in de localOSC class de onderverdeling maken in wat je wil uitlezen. 

Na deze ontdekking liep ik vast met het vinden van het adres van de Smile en Blink functie, dit heb ik uiteindelijk ergens in een youtube filmpje gevonden. Voorbeeld: faceeyeblinkleft. 

Nadat het testen met een heel aantal parameters lijken mij de onderstaande parameters het meest interessant om te gebruiken:
- acceleration (phone 1)
- smile (phone 2)
- blink (phone 2)
- compass (phone 1)

Vervolgens ben ik de bovenstaande parameters "smoother" gaan maken;
- acceleration: geeft niks door in rust positie, geeft + en - waardes, dit moet nog gescaled worden
- compass: gescaled van 0-360 naar 0-100
- blink: gaf eerst enorm veel waardes door tussen 0 en 1. nu alleen een 1 als je knippert en een 0 als je dat niet doet
- smile: gaf eerst enorm veel waardes door tussen 0 en 1. nu alleen een 1 als je lacht en een 0 als je dat niet doet

de volgende keer:
- welke muzikale parameters gaan we gebruiken
- acceleration naar 0-100 scalen



