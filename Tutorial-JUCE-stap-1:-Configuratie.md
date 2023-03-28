# JUCE Configuratie

Voor dit project was het ook het doel om te leren werken met JUCE. Om zo te kijken of het mogelijk is onze eigen gebouwde DSP code om te zetten in een plugin. Verder was de uitdaging ook om te kijken of OSC te ontvangen is binnen je DAW. 

JUCE werkt met je een eigen applicatie genaamd "Projucer" voor Mac moet je dan Xcode gebruiken om de VST's en Apps te bouwen en voor Windows Visual Studio. Ik vond dat zelf niet zo prettig ook om dat Xcode best wel groot is en ik de Projucer app niet zo fijn vond. 

Dus ik heb contact opgenomen met Daan Schrier. 3e jaars student die veel ervaring heeft met JUCE. Hij raadde me aan om CLion te gebruiken met Cmake. De integratie van die 2 programma's werkt efficient. Verder was het nog nodig om dan de JUCE repository als module toe te voegen. 

Het was even uitproberen met Cmake, je moet namelijk best wel veel instellen voordat je het werkend krijgt. 

1. Maak een map aan waaraan je de JUCE repo toevoegt met deze command : git submodule add "Juce repo link"
2. Maak zelf een map aan naast de JUCE map waar je je projecten in bewaard. 
3. Stel Cmake in. Dit doe je door een CMakeLists.txt aan te maken met daarbij de volgende instellingen:

Je specificeert de minimale versie, de map waar je projecten instaan, je voegt de JUCE module toe en eventueel je eigen Libraries:

cmake_minimum_required(VERSION 3.15)
project(Projects LANGUAGES CXX)
add_subdirectory(JUCE)
add_subdirectory(Projects)
add_subdirectory(Libraries)

4. Maak een project aan, dit kan je handig doen door een JUCE CMake example te pakken en daar in verder te werken. Zo heb je al het Cmake bestand dat nodig is voor het builden van de plugin. 

Een alternatieve methode is om een project aan te maken via de Projucer en dan nog wel het CMake bestand van het voorbeeld te kopiëren. Ik heb dit 2e uiteindelijk gedaan, omdat ik merkte dat ik fijner kon werken met een iets leger project. Zorg dan wel dat je de map "JuceLibrarycode" ook mee kopieërt en de Juceheader.h include. 

5. Voeg een CMakeLists.txt aan je Projects folder met add_subdirectory(Naam_Project) Dit moet je doen voor elk project zodat CMake bewust is van al je mappen. 

6. Rechtermuisklik Load CMake. Vanaf je bestand dat helemaal in je eerste folder staat. Zo gaat hij alles met elkaar combineren. 

7. Vul het Cmake bestand in bij je project map van je plugin (het bestand gekopieerd vanuit de JUCE example). Je kan de naam aangeven, versie, of het een effect is of midi instrument etc. 
Zorg ervoor dat je specifiek bent en goed leest wat er nodig is. Als dingen niet kloppen kan het niet werken in je DAW. Hier zet je ook in welke bestanden onderdeel zijn van je project. Je hoeft alleen de CPP bestanden neer te zetten. Reload Cmake vanaf de bovenste map. 

Verder om nu plugins te maken en te exporteren zijn er een aantal stappen die handig zijn (Daan Schrier): 

stap 1:
Ga naar je Top level mapje van je project (waar je top level CMakeLists.txt zit)
doe: cmake -S . -B build
Hier mee maak je een build mapje. 
-S is waar je source zich bevindt, we gebruiken . om aan te geven dat het in 't huidige mapje zit. 
-B is waar je je build mapje gaat zetten. ik maak er build van omdat het makkelijk te onthouden is.

Als het geluk is zegt je terminal:
Build files have been written to: </Je/Build/Mapje>


stap 2:
Ga in je build map naar je plugin
ziet er wss zo uit, 
cd build/plugins/deNaamVanJePlugin
en daar mag je 
make typen - protip gebruik -j8 of hoeveel cores je hebt. Als je het niet doet kan je sneller cancellen en opnieuw typen dan wachten tot ie klaar is

stap 3:
Om je plugin in je DAW te zetten moet je of een installer maken, of je .component (AU) of je .vst3 naar je eigen plugins mapje slepen
kan je vinden in je artefacts mapje 


Als het goed is zou alles nu ongeveer moeten werken en is het mogelijk om je plugin te testen als Standalone of VST of AU. 







