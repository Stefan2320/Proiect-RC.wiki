# CoAP
### Introducere
   CoAp este un protocol web de transfer specializat pe rețele restrânse folosind noduri restrânse.
Nodurile în general sunt microcontrollere pe 8 biți care au o cantitate mică de ROM și RAM.Acest
protocol este proiectat pentru aplicații M2M(machine-tomachine) cum ar fi "smart energy" și IoT(Internet of Things).
CoAp este proiectat să interfereze ușor cu un protocol de tip HTTP pentru integrarea cu web-ul dar în același timp
să și respecte cerințe ca "multicast" ( transmiterea datelor printr-o rețea de calculatoare la mai mulți utilizatori) și simplicitate
pentru compatibilitate cu sistemele limitate. De asemenea pentru a fi compatibil cu HTTP-ul, CoAp are la baza modelul REST (Representational state transfer) prin care se si poate integra orice format de dată folosit de către utilizator. 

Protoculul CoAp are următoarele caracteristici:
* Îndeplinește cerințele pentru M2M foarte bine și pentru medii limitate.
* Folosește că protocol de comunicare UDP care pe scurt trimite mesaje fără să aștepte confirmarea că acestea au fost receptate.Ca urmare transimterea datelor este foarte eficientă,  chiar mai rapidă decât TCP-ul care este folosit ca protocol de comunicare la HTTP. UDP-ul suportă și "unicast" și "multicast".
* Transmiterea mesajelor ascincrone.

### Structura protocolului
Interacțiunea modelului CoAP este similară cu modelul client/server a protocolului HTTP(The Hypertext Transfer Protocol). O cerere CoAP este echivalentul unei cereri HTTP și este trimisă serverului de către client cu scopul accesării unei resurse(folosindu-se un "Method Code"). Că urmare, serverul trimite un răspuns clientului prin intermediul unui "Response Code".`

Protocolul CoAP` definește patru tipuri de mesaje: Confirmable, Non-confirmable, Ackownledgement, Reset. La un nivel simplificat cererile pot fi transferate atât în mesaje Confirmable cât și în mesaje non-confirmable, iar răspunsurile pot fi transmise atât prin intermediul acestora, cât și prin intermediul mesajului de Ackownledgement. Trimiterea răspunsului prin intermediul mesajului de Ackownledgement(Ack) poartă denumirea de “Piggybacked response”.
### Transmiterea mesajelor
