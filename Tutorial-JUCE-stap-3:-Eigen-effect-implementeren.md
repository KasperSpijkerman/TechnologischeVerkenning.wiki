# Het gebruiken van eerder gemaakte code om een plugin mee te maken 

Voor dit CSD2c blok hebben we het gehad over effecten en die al zelf gemaakt. Dit is echter vanuit de command line zonder grafische interface. Dat is ook deels de reden dat ik dit uit wou zoeken met JUCE. Dus ik ging kijken of het mogelijk was een effect te gebruiken die ik al gemaakt had. 

Het kan! 

Je werkt nog steeds met de AudioProcessor en Audio Editor van JUCE. 
Ik kan het het best in een stappenplan omschrijven als je al je eigen effect hebt gemaakt. 

Eerst ter voorbereiding: 

1. JUCE werkt met processBlock. Hierin wordt audio naar de buffer geschreven.  
Zorg ervoor dat de layout van je eigen plugin zo is dat je een output functie hebt waar float of double waardes uit komen. Je kan dan een input meegeven aan je output functie en daar vind dan je processing plaats. Die functie komt in de processBlock. 
2. JUCE werkt ook met een prepareToPlay functie waar de sampleRate wordt meegegeven aan je effect. Zorg dat je die ook hebt. 


Nu dan het begin van je eigen effect toevoegen aan het JUCE project:
3. Maak 1 object _(of een array met 2 of meer als je stereo/multichannel compatibility wilt)_ van je effect in de AudioProcessor.h file. 
4. Maak ook een aantal variabelen die je wilt veranderen, zoals bijvoorbeeld dry wet, rate of depth etc.
5. Roep de PrepareToplay aan met je effect om de samplerate mee te geven. 
6. Maak een for loop in de processBlock functie die een buffer uitleest ongeveer zo:

for(int sample = 0; sample < buffer.getNumSamples(); ++sample)
        {
            channelData[sample] = flangers[channel].output(buffer.getSample(channel,sample),channel);
        }

7. Nu werkt in principe je effect al, als je niks vergeten bent te includen, maar de parameters kan je nog niet aanpassen. 
8. Maak een Audioprocessor Value TreeState aan, hiermee kan je parameters aan sliders en dials toewijzen en zo je audio in realtime aanpassen. (Dit is super uitgebreid dus hier 2 videos die precies uitleggen hoe je dat allemaal doet -> 
pt 1
https://www.youtube.com/watch?v=nkQPsYOdIrk

pt 2
https://www.youtube.com/watch?v=xgoSzXgUPpc
9. Zorg er nu voor dat de waardes die je ontvangt in de atomic float wordt opgevangen in je variabele en datatype dat je wilt. Dus stel drywet heb je als float ingesteld in je processor header dan doe je bijvoorbeeld drywet = dw->load(); En drywet is een float dus dan wordt het omgezet. 

10. Maak een coole GUI.

11. Check je Cmake bestand en build/run je plugin in je DAW of Standalone



