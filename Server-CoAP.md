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
### Structura mesajelor

Mesajele CoAP sunt codificate într-un format binar simplu.Mesajul începe cu un header fix de
4 bytes iar apoi continuă cu o lungime variabilă a unui "Token" între 0 și 8 bytes, urmând
apoi partea de opțiuni și "payload".

În partea de header avem:
*       Version: Un întreg fără semn pe 2 biți care indică versiunea protocolului CoAP.
*       Type: Un întreg fără semn pe 2 biți care descrie tipul mesajului, Confirmabile (0), Non-confirmable (1),
              Acknowledgement (2) sau Reset (3).
*       Token Length: Un întreg fără semn pe 4 biți, care indică lungimea câmpului Token.
*       Code: Un întreg fără semn pe 8 biți, unde primii 3 biți sunt cei mai semnificativi ( clasa ) iar ceilalți 5 sunt cei
             mai nesemnificativi.În acest câmp se determina tipul mesajului, de exemplu 0.00 indică un mesaj gol.
             Clase:
             0 -> Method
             2 -> Succes
             4 -> Client Error
             5 -> Server Error    
             7 -> Signaling Code
             Fiecare clasa are niște "metode", descrise prin cei 5 biți, de exemplu pentru clasa METHOD avem subclasele:
             0-EMPTY,1-GET,2-POST.Pentru clasa SUCCES avem:1-CREATED,2-DELETED etc.        
*       Message ID: Un întreg fără semn pe 16 biți care identifica dacă mesajele au fost duplicate și care faace legătură între
               mesaje de tip Acknowledgement/Reset la mesaje de tip Confirmable/Non-Confirmable.
In rest:                   
*       Options: E un câmp pentru opțiuni.
*       Payload: Parametru opțional cu o lungime nenula.

### Sistemul de fisiere
Noi in acest proiect la RC ne propunem sa comunicam cu un client de tip CoAP, ideea de baza ar fi ca noi sa primim niste comenzi de Linux din partea clientului iar noi sa executam acele comenzi in sistemul nostru de fisiere(browser File System).
Propunem ca partea de fisiere a serverului sa fie ca cel de pe Windows, un exemplu ar fi:

[![Browser-FS.png](https://i.postimg.cc/2j1PbW3b/Browser-FS.png)](https://postimg.cc/4nT8jm6s)

Aplicatia in mare ar trebui sa arate in felul urmator:

[![254302996-633370941169627-454498036553564388-n.png](https://i.postimg.cc/vTnqPW60/254302996-633370941169627-454498036553564388-n.png)](https://postimg.cc/JH150HxX)

Interfata aplicatiei va avea optiunea de a alege tipul de comunicare(Confirmable sau Non-Confirmable), clientul va trimite cererile in format JSON catre server unde acestea vor fi preluate si prelucrate, in acest sens serverul va suporta comenzile urmatoare de Linux:
* `cd` 		-> Schimbarea directorului 
* `newFile 	`-> Crează un fișier gol
* `newDir	`->  Crează un director gol
* `ls		`-> Listează fișierele din directorul curent
* `rm		`-> Șterge un fișier sau director
* `readText 	`-> Citireste continutul unui fisier text
* `run		`-> Rulareaza un  fisier executabil ( ./ )

Astfel vom implementa si codurile relevante ale codului cum ar fi:
* 0.00 	-> EMPTY 
* 0.01	-> GET ( aici intra comanda ls)
* 0.02	-> POST (aici intra comenzile newDir, newFile etc.)
* 0.04	-> DELETE ( aici intra comanda rm)
* 2.01	-> CREATED
* 2.02	-> DELETED
* 2.05	-> CONTENT
* 4.00	-> BAD REQUEST
* 5.01	-> NOT IMPLEMENTED
* 0.21	-> EXECUTED(metoda speciala -> rularea unui fisier executabil, comanda run)
* 2.21  -> CONFIRMEXEC(confirmare ca metoda speciala a fost executata)


