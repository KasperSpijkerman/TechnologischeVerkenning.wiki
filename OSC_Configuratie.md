**OSC Configuratie**

In de eerste sessie dat we aan OSC gingen werken zijn we begonnen bij het opzetten van het ontvangen van de Zig Sim app. 
We zijn tijdens dit experiment tegen een aantal dingen aangelopen:

* Het was lastig om het juiste OSC_adres te vinden
* Het was ook een uitdaging het juiste soort data type te ontvangen. (Bij C++ moet je daar specifiek in zijn)
* Als je van meerdere kanalen tegelijk wilt ontvangen terwijl er 1 binnenkomt werkt het niet

We zijn achter het adres achter gekomen door MAX te gebruiken, omdat bij MAX het mogelijk is alleen de poort in te stellen.
Zo konden we het adres ontcijferen, dit staat op de site van Zig Sim verkeerd aangegeven. 

We ontvingen eerst alleen een 0 omdat de ontvanger op integer stond terwijl er float werd doorgestuurd. 
Dit is ook handig om goed op te letten. 

Het is ook van belang om aan te geven van hoeveel verschillende kanalen je wilt ontvangen, stel het specifiek in.

-> Dus conclusie: Eerst in MAX checken wat er überhaupt over de poort wordt verstuurd en dan daarna in C++ alles specifiek instellen.
