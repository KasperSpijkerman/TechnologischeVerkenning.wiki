# OSC receiver in JUCE en implementeren sliders met envelope 

We kwamen er achter dat als je de waardes snel aanpast in de JUCE plugin er veel gekraak in het geluid komt. In de meeste gevallen is dat niet wenselijk dus we zijn gaan kijken hoe dat konden verminderen. Zeker ook omdat we data doorsturen van de telefoon en dat schokkerig kan zijn. 

Dat kan met een ingebouwde class van JUCE namelijk deze: https://docs.juce.com/master/classSmoothedValue.html
Hier kan je lezen hoe je het het beste kan implementeren. 

Hoe wij het hebben gebruikt is:
Stap 1: De variabelen die we in de header aanmaken een smoothedvalue <float> te maken. Die noemen we de previousDrywet (als voorbeeld). 
Stap 2: In de prepare to play functie in de main roepen we de functie previousDrywet.reset aan, die geef je de samplerate mee en vervolgens in seconden de tijd van de envelope. Dit zorgt ervoor dat de waardes dus geleidelijk veranderen ipv meteen. Je kan zelf de snelheid bepalen die werkt bij jouw plugin. Wij kozen voor 0.005
Stap 3: Maak in je process een variabele aan die je de currentDrywet = *drywet -> dit zorgt ervoor dat je de waardes in real time daar op slaat. Vervolgens daaronder kan je typen previousDrywet.setTargetValue(currentDrywet) -> hiermee geef je aan dat je van de previous wilt klimmen naar de current. 
Stap 4: Om de juiste waarde mee te geven in je effect set functie gebruik je setDrywet(previousDrywet.getNextValue()) Hiermee geef je aan dat je de previousDrywet waarde update naar de nieuwe waarde en je die nieuwe waarde dus wilt gebruiken. 

Dat is het wat betreft the smoothening. 

Nu de OSC receiver. Hier kan je vinden hoe je een receiver en sender maakt: https://docs.juce.com/master/tutorial_osc_sender_receiver.html .
Voor ons project was alleen de receiver van belang omdat we sturen via Zig Sim op onze telefoon. 

Stap 1: Zorg dat je in je Cmake bestand aangeeft dat je de Juce osc libary wilt gebruiken bij modules.
Stap 2: Vervolgens in je audio editor.h geef je bij de class definitie aan dat hij moet erven van:
private juce::OSCReceiver, // [1]
private juce::OSCReceiver::ListenerWithOSCAddress<juce::OSCReceiver::MessageLoopCallback> // [2]

Stap 3: Dit zet je vervolgens in je Cpp editor file in je AudioEditor constructor: 

// specify here on which UDP port number to receive incoming OSC messages
        if (! connect (9001))                       // [3]
            showConnectionErrorMessage ("Error: could not connect to UDP port 9001.");
 
        // tell the component to listen for OSC messages matching this address:
        addListener (this, "/ZIGSIM/1234/compass");     // [4]

Je geeft de poort aan en daaronder welk addres. 
Nu luistert hij naar dit addres. 

Stap 4: Vervolgens maak je een functie in je header en cpp aan die gaat reageren op de messages genaamd OSCMessageReceived

void AudioProcessorEditor::oscMessageReceived (const juce::OSCMessage& message)
{
    if (message.size() == 1 && message[0].isFloat32())   {}
    OSCAddressPattern compassPattern("/ZIGSIM/1234/compass");

    OSCAddress messageAddress(message.getAddressPattern().toString());

if (compassPattern.matches(messageAddress))
{
Hier sla je dus de variabele op als er iets binnenkomt als een float met dit adres. Dit kan je bijvoorbeeld je slider laten aanpassen. 
variabele = message.[0].getFloat32();
variabele.setValue(juce::jlimit (min range in float, max range in float, variabele));
}

5: Dit werkt localhost dus vanaf je computer, als je het van buitenaf wilt doen is het handig om bijvoorbeeld max te gebruiken en dit door te sturen. (We willen nog uitzoeken hoe het direct kan) 
