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
* **Gestione Account**

### GUI