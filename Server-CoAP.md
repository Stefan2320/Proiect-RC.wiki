# CoAP
### Introducere
   CoAp este un protocol web de transfer specializat pe rețele restrânse folosind noduri limitate din punctul de vedere al resurselor.
Folosirea acestui protocol își are sensul atunci când nodurile sunt microcontrollere pe 8 biți care au o cantitate mică de ROM și RAM. Acest
protocol este proiectat pentru aplicații M2M(machine-to-machine) cum ar fi "smart energy" și IoT(Internet of Things).
CoAp este proiectat să interfereze ușor cu un protocol de tip HTTP pentru integrarea cu web-ul, dar în același timp
să și respecte cerințe ca "multicast" (transmiterea datelor printr-o rețea de calculatoare la mai mulți utilizatori) și simplicitate
pentru compatibilitate cu sistemele limitate. De asemenea pentru a fi compatibil cu HTTP-ul, CoAP are la baza modelul REST (Representational state transfer) prin care se și poate integra orice format de dată folosit de către utilizator. 

Protoculul CoAP are următoarele caracteristici:
* Îndeplinește cerințele pentru M2M foarte bine și pentru medii limitate.
* Folosește ca protocol de comunicare UDP; acesta trimite mesaje fără să aștepte confirmarea că acestea au fost receptate. Ca urmare transmiterea datelor este foarte eficientă,  chiar mai rapidă decât TCP-ul care este folosit ca protocol de comunicare la HTTP. UDP-ul suportă atât "unicast", cât și "multicast".
* Transmiterea mesajelor ascincrone.

### Structura protocolului
Interacțiunea modelului CoAP este similară cu cea a modelului client/server a protocolului HTTP(The Hypertext Transfer Protocol). O cerere CoAP este echivalentul unei cereri HTTP și este trimisă serverului de către client cu scopul accesării unei resurse(folosindu-se un "Method Code"). Ca urmare, serverul trimite un răspuns clientului prin intermediul unui "Response Code".

Protocolul CoAP definește patru tipuri de mesaje: Confirmable, Non-confirmable, Ackownledgement, Reset. Cererile pot fi transferate atât în mesaje Confirmable, cât și în mesaje Non-confirmable, iar răspunsurile pot fi transmise atât prin intermediul acestora, cât și prin intermediul mesajului de Acknowledgement. Trimiterea răspunsului prin intermediul mesajului de Ackownledgement(Ack) poartă denumirea de “Piggybacked response”.

### Modul de transmitere al mesajelor 

Modul de transmitere al mesajelor in protocolul CoAP se bazează pe schimbul de mesaje folosindu-se UDP intre endpoint-uri. CoAP folosește un header scurt, fix, binar, de 4 octeți. Acest format al mesajelor este comun atat cererilor, cat si raspunsurilor. Fiecare mesaj contine un Message ID folosit pentru a detecta duplicatele si pentru siguranta transmiterii corecte a mesajelor . Acest Message ID este format din 16 biti, fapt ce permite pana la 250 de mesaje pe secunda de la un endpoint la altul folosind parametrii standard ai protocolului). 

Siguranta transmiterii mesajului este asigurata prin marcarea mesajului Confirmable(CON). Un mesaj Confirmable este retransmis folosind un timp de timeout. Acesta se retransmite pana cand receptorul mesajului raspunde cu un mesaj de Ackowledgement(ACK) de la acelasi endpoint si cu acelasi Message ID ca si mesajul initial transmis. Cand receptorul nu este capabil sa proceseze mesajul Confirmable trimis(de exemplu nu poate raspunde cu un cod de eroare potrivit), se va trimite un mesaj de Reset(RST) in locul mesajului de Ackonwledgement. 

                        Client              Server
                           |                  |
                           |   CON [0x7d34]   |
                           +----------------->|
                           |                  |
                           |   ACK [0x7d34]   |
                           |<-----------------+
                           |                  |

 

Mesajele pentru care nu este necesara confirmarea primirii de catre receptor(de exemplu fiecare măsurare a unui stream de date de la un senzor) pot fi trimise ca mesaje Non-confirmable(NON). Pentru acestea nu se mai raspunde cu mesaj de Acknowledgement, insa campul Message ID inca exista pentru a se putea detecta mesajele duplicate. Cand receptorul nu este capabil sa proceseze mesajul Non-confirmable acesta va raspunde cu un mesaje de tip Reset(RST). 

                        Client              Server
                           |                  |
                           |   NON [0x01a0]   |
                           +----------------->|
                           |                  |

 

### Modelul cerere/raspuns 

Mesajele transmise prin protocolul CoAP contin fie un Method Code, daca este vorba de o cerere, fie un Response Code, dacă este vorba de un răspuns. Informatiile optionale se pot gasi in campul options. Un token este folosit pentru a identifica raspunsul cu cererea sa independent de mesaj. 

 

Daca tipul cererii este Confirmable, iar procesarea este instantă, raspunsul poate fi transmis prin intermediul mesajului de Acknowledgement, acest procedeu numindu-se “piggybacked response”. 

Daca tipul cererii este Confirmable, insa procesarea nu se poate face instant, atunci se va raspunde cu un mesaj de Acknowledgement gol astfel incat clientul sa nu mai retrimita cererea, iar ulterior, cand procesarea este gata, serverul va trimite raspunsul catre client sub forma unui mesaj Confirmable, pentru care serverul va astepta inapoi un mesaj de Acknowledgement. Acest procedeu se numeste raspuns separat. 

                        Client              Server
                           |                  |
                           |   CON [0x7a10]   |
                           | GET /temperature |
                           |   (Token 0x73)   |
                           +----------------->|
                           |                  |
                           |   ACK [0x7a10]   |
                           |<-----------------+
                           |                  |
                           ... Time Passes  ...
                           |                  |
                           |   CON [0x23bb]   |
                           |   2.05 Content   |
                           |   (Token 0x73)   |
                           |     "22.5 C"     |
                           |<-----------------+
                           |                  |
                           |   ACK [0x23bb]   |
                           +----------------->|
                           |                  |

Daca tipul cererii este Non-confirmable, atunci serverul raspunde printr-un nou mesaj Non-confirmable in mod uzual, insa poate raspunde si cu un mesaj Confirmable. 
 
Protocolul CoAP foloseste metodele GET, PUT, POST si DELETE intr-o maniera similara ca si protocolul HTTP. Anumite cereri pot astepta raspunsuri multiple. 

### Structura mesajelor

Mesajele CoAP sunt codificate într-un format binar simplu. Mesajul începe cu un header fix de
4 bytes, iar apoi continuă cu o lungime variabilă a unui "Token" între 0 și 8 bytes, urmând
apoi partea de opțiuni și "payload".

Header-ul conține:

    0                   1                   2                   3
    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |Ver| T |  TKL  |      Code     |          Message ID           |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |   Token (if any, TKL bytes) ...
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |   Options (if any) ...
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |1 1 1 1 1 1 1 1|    Payload (if any) ...
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

*       Version: Un întreg fără semn pe 2 biți care indică versiunea protocolului CoAP.
*       Type: Un întreg fără semn pe 2 biți care descrie tipul mesajului, Confirmabile (0), Non-confirmable (1), Acknowledgement (2) sau Reset (3).
*       Token Length: Un întreg fără semn pe 4 biți, care indică lungimea câmpului Token.
                              
*       Code: Un întreg fără semn pe 8 biți, unde primii 3 biți sunt cei mai semnificativi (clasa ), iar ceilalți 5 sunt cei
             mai nesemnificativi. În acest câmp se determină tipul mesajului, de exemplu 0.00 indică un mesaj gol.
             Clase:
             0 -> Method
             2 -> Succes
             4 -> Client Error
             5 -> Server Error    
             Fiecare clasa are niște "metode", descrise prin cei 5 biți, de exemplu pentru clasa METHOD avem subclasele:
             0-EMPTY,1-GET,2-POST.Pentru clasa SUCCES avem:1-CREATED,2-DELETED etc.      
*       Message ID: Un întreg fără semn pe 16 biți care identifică dacă mesajele au fost duplicate și care face identifică răspunsurile cu cererile corespondente.
In rest:                   
*       Options: E un câmp pentru opțiuni.
*       Payload: Parametru opțional cu o lungime nenula.

### Sistemul de fisiere
Prin acest proiect ne propunem sa comunicăm cu un client de tip CoAP, server-ul primind comenzi Linux din partea clientului, urmând ca apoi să execute acele comenzi în sistemul nostru de fisiere(browser File System).

Arhitectura aplicației este următoarea:

![](https://github.com/Stefan2320/Proiect-RC/blob/main/Arhitectura.PNG)

Comenzile propriu-zise pe care ne-am propus sa le implementam sunt:
cd 	-> schimbarea directorului curent
ls	-> listarea fisierelor din directorul current
pwd	-> afisarea caii curente (de la Root pana la folderul current)
msg	-> transmiterea unui mesaj text serverului
readText -> citirea continutului unui fisier
run	-> rularea unui fisier executabil   (metoda speciala)
newFile -> crearea unui nou fisier
newDir	-> crearea unui nou director
rm	-> sterge un fisier sau un director
copy	-> copierea unui fisier
paste	-> lipirea fisierului salvat de comanda copy la calea actuala
write	-> rescrierea unui fisier text
append 	-> scrierea in continuarea unui fisier text

Ne propunem, de asemenea, sa utilizam urmatoarele coduri (specifice CoAP):
0.00 	-> EMPTY (mesaj fara continut)
0.01	-> GET
0.02	-> POST
0.04	-> DELETE
0.21	-> RUN (metoda speciala -> rularea unui fisier executabil)
0.22    -> REGISTER
0.23 	-> MESSAGE
2.01	-> Created
2.02	-> Deleted
2.05	-> Content
2.21	-> ConfirmExec
4.00	-> Bad Request
5.01	-> Not implemented

Comandă specială "run" va rula un script cu extensia ".bat". Dacă scriptul a fost rulat cu succes, atunci răspunsul va conține codul 2.21 (CONFIRMEXEC).

Proiectul va fi dezvoltat folosind limbajul Python3 care ne va pune la dispozitie modulele “sockets”, pentru transmiterea pachetelor UDP si “os”.
De asemenea, se va folosi PyQt5 pentru crearea interfetei grafice, care va oferi multiple optiuni clientului in ceea ce priveste tipul requestului, selectarea mecanismului de comunicatie cu/fara confirmare, alegerea continutului mesajului si vizualizarea raspunsurilor primite din partea serverului.

### Detalii de implementare
Programul adauga o metoda speciala numita REGISTER careia ii va fi asociata method code-ul 0.22. In momentul in care serverul primeste un pachet cu acest cod de raspuns, el va sti ca primeste o cerere de inregistrare a unui nou user. Serverul retine conturile intr-un fisier text cu formatul “username=parola”. Daca contul este deja inregistrat in fisier, serverul va trimite un raspuns corespunzator clientului. Altfel, contul va fi introdus pe o linie noua daca respecta cerintele impuse de server. In momentul in care un utilizator trimite un mesaj de request, serverul verifica in baza lor de date daca user-ul respectiv exista sau nu.

Mesajele vor fi trimise cu ajutorul modului socket, ce detine functia sendto() catre celalalt capat al liniei. Formatul ales este “latin-1”, pentru ca acesta este interpretat corect de catre wireshark (spre deosebire de “UTF-8” si alte formate similare). Mesajul este impartit pe octeti, iar la primire, functia .receive() retine intr-un string de octeti toata informatia.  Informatia astfel obtinuta trebuie prelucrata pe bucati: header-ul, respective payload-ul.

Payload-ul a fost ales de comun acord de catre server si client:

JSON-ul trimis de catre client are o structura formata din 5 campuri, de tipul:
{ 
	“username” : “Tudisie” ,
	“password” : “matiz4life” ,
	“command” : “ls” , 
	“parameters” : “-l” ,
	“timestamp” : “05/12/2021 – 13:11”
} 

JSON-ul trimis de catre  server are o structura formata din 3 campuri:

{ 
	“content” : “fisier.txt folder …” ,
	“error : “Eroare: Cerere refuzata ,
	“command” : “ls”
} 


### Bibliografie:
* https://datatracker.ietf.org/doc/html/rfc7252?fbclid=IwAR1gL4EMf7E_dmlpV5m3JQnZeo3NX2hmaN28N4H-0xnU56TqV5ictNP1I0k#page-10
* https://en.wikipedia.org/wiki/Constrained_Application_Protocol
* https://www.iotforall.com/coap-a-smart-solution-enabling-m2m-applications
* https://radiocrafts.com/technologies/coap-constrained-application-protocol/