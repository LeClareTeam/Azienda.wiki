# Descrizione
**High Level Design (HLD)** e’ un documento tecnico di progettazione che scompone il progetto da realizzare in blocchi definendone le funzioni e le interazioni per ognuno di essi.

Il primo documento tecnico che viene generato dal _Lead Developer_, nel nostro caso _Francesco Cilurzo_, e’ il HLD. La suddivisione a blocchi era gia’ stata fatta durante la pianificazione per la generazione della WBS, e per la previsione delle persone necessarie per la realizzazione e progettazione, necessarie per la stima dei costi; ma tale suddivisione era sommaria e comunque non formalizzata in un documento tecnico.

Con questo documento il Lead Developer definisce in modo formale la suddivisione del prodotto da realizzare in blocchi. Questa sudivisione e individuazione delle varie funzionalita' di ogni blocco, permette la scelta dei componenti del team di sviluppo, che naturalmente, dovranno avere le competenze necessarie per svolgere il compito assegnato.

Una volta definite le funzioni e le interazioni di ogni blocco, e completata l’assegnazione delle responsabilità’, ogni membro del gruppo dovrebbe poter iniziare il proprio lavoro con una certa autonomia.

All'interno di questo documento abbiamo deciso di suddividere in vari blocchi per esporre al meglio il progetto : 
* **Comunicazione**
* **Lato Client**
* **Lato Server**
* **Database**

## Comunicazione

Ci sarà un comunicazione tra **Clients **e **Server** tramite protocollo **TCP/IP**. Il client farà una richiesta al server, a suo volta il server accetterà la richiesta ed effettuare un'interrogazione al database in base al tipo di richiesta; il server risponderà al client restituendo l'esito dell'interrogazione. Se negativo ci sara un messaggio di errore.

![](https://github.com/LeClareTeam/Azienda/blob/master/Schema1.PNG)


* Utilizzo protocollo TCP/IP;
* Utilizzo di Socket TCP;
* Utilizzo di un database;
* Utilizzo di algoritmi di crittografia(RSA);


## Client
Il lato client verrà definito tramite i seguenti requisiti : 

* L'interfaccia deve è essere il più _user-friendly_ possibile;
* Gestione dell'interfaccia (gestione sfondo, logo ecc.);
* Dovrà supportare da OS datati;
* Visualizzazione dettagli del gioco selezionato;
* Visualizzazione area account;
* Visualizzazione area carrello;
* Dovrà essere testato;

La gestione del lato FRONT-END sarà assegnato a **Francesco Cilurzo** ed **Enrico Giorgi**.


## Server

* Utilizzo di Java come linguaggio di programmazione;
* Dovrà supportare da OS datati;
* Gestione aggiornata dell'OverLoad;
* Gestione ripristino dati;
* Sicurezza nella comunicazione;
* Dovrà essere testato;

La gestione del lato BACK-END sarà assegnato a **Sara D'apice** ed **Francesco Cilurzo**.


## Databases

* Gestione di tutto il database;
* Grafica user-friendly per una facile funzione;
* Gestione delle interrogazioni;
* Sicurezza dei dati;
* Gestione delle relazioni tra tabelle (vincoli d'integrità referenziale);

La gestione del database è stata affidata a **Giorgi Enrico**


# Funzioni e Interazioni

In questa parte abbiamo deciso di descrivere e presentare le diverse funzione che possono essere effettuate sul sito dividendo il tutto in diverse sezioni:

* **GUI**
* **Registrazione**
* **Login**
* **Metodo di Pagamento**

### GUI

* Sarà presente un'interfaccia per la ricerca dei video giochi;
* Sarà presente un'interfaccia per controllare il proprio account;
* L'utente potrà ricercare i videogiochi e comprarli;
* L'utente potrà moodificare il proprio account;
* Sarà presente un filtro per la ricerca dei videogiochi;


### Registrazione

Creazione del proprio account:

1. Nome 
2. Cognome
3. Data di nascita
4. Luogo di Nascita
5. Codice fiscale
6. indirizzo
7. CAP
8. Provincia
8. Inserimento E-mail
9. Inserimento password
10. Conferma password
11. Numero di cellulare

Dopo aver completato la registrazione l'utente potrà annullare o confermare l'operazione. Se avrà confermato il tutto gli verrà inviata un mail all'indirizzo di posta elettronica inserito precedentemente. Una volta confermato all'interno della mail l'account sarà pronto per l'utilizzo.


### Login

Una volta completata la registrazione accendendo al sito :

* Sarà presente una login dove inserire le proprie credenziali;
* In caso di errore, password/e-mail errati, ci sarà un alert che indicherà l'errore:
* Recupero password;
* Recupero E-Mail;


### Metodo di Pagamento

Per poter comprare un gioco l'utente potrà:

* Scegliere un metodo di pagamento;
* Inserire il tipo di carta che preferisce;
* Inserire tutti i codici della carta;
* Confermare o annullare l'ordine;
* Alert se l'acquisto non è andato a buon fine;
* Il tutto sarà il più sicuro possbile;