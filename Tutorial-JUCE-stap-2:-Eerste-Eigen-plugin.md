# Eerste plugin maken JUCE

Voor het maken van mijn eerste eigen plugin ben ik allemaal tutorials gaan opzoeken op youtube. 
JUCE is redelijk ingewikkeld dus er zijn een hoop te lastige tutorials om als beginner aan te beginnen. 
Er zijn ook een aantal tutorials die juist iets doen op een niet conventionele manier of een verouderde manier. 
Daan raadde mij aan vooral op de JUCE website te kijken en de documentatie te lezen. Door dat te doen lukte het me om een simpele volume slider te maken. 

Het doel van deze basic plugin te maken was om een beetje bekend te worden met de mogelijkheden zonder meteen het te ingewikkeld te maken. Ook om een template te maken voor de plugins die ik daarna wil maken. 

Ik ben zo meer te weten gekomen over de layout van de projecten. JUCE werkt met een Processor en Editor. In je processor zet je alles wat met audio bewerking te maken heeft. In je Editor zet je al de aansturing en alle grafische elementen. Verder kan je wel je eigen bestanden includen. 

Ik merkte dat de template die in de JUCE repository best al wat extra features heeft en veel mensen op de tutorials juist met Projucer werken. Dus wat ik had gedaan was een leeg Projucer project gebruikt en die vervolgens in m'n eigen map gezet. 

Dan is het wel handig om het een en ander aan te passen, want het includen van de submodules klopte nog niet helemaal, dus ik had ook het mapje JuceLibraryCode gekopieerd. Vervolgens paste ik de include aan naar "JuceLibraryCode/Juceheader.h" en dat werkte goed. 

Tips voor mensen die dus ook met JUCE willen werken:

1. Bekijk de documentatie en tutorials op de JUCE website zelf.
2. Check of de Tutorials die je vind op youtube up to date zijn (en van iemand die wat meer ervaren is) The Audio Programmer  
3. Werk met Projucer voor simpelheid als je dat prettig vind of maak zelf een template aan.
4. Maak de tutorials niet te ingewikkeld, dan kan je wel de code overnemen en werkend krijgen maar begrijp je er niks van.