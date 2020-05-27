# Relazione tecnica progetto

1. Introduzione <br>
1.1 Propositi <br>
1.2 Obiettivi <br>
1.3 Riferimenti <br>
1.4 Panoramica <br>
1. Descrizione generale <br>
2.1 Funzionalità del prodotto <br>
2.2 Caratteristiche utente <br>
2.3 Vincoli generali <br>
2.4 Assunzioni e dipendenze <br>
1. Requisiti specifici <br>
3.1 Requisiti di interfaccia esterna <br> 
&nbsp;&nbsp;&nbsp;&nbsp;  3.1.1 Interfaccia utente <br> 
&nbsp;&nbsp;&nbsp;&nbsp; 3.1.2 Interfaccia hardware <br> 
&nbsp;&nbsp;&nbsp;&nbsp;  3.1.3 Interfaccia software <br> 
3.2 Requisiti funzionali <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;3.2.1 Effettuare il login<br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.1 Introduzione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.2 Input <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.3 Elaborazione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.4 Output <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;3.2.2 Selezionare un risorante <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.1 Introduzione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.2 Input <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.3 Elaborazione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.4 Output <br>
   &nbsp;&nbsp;&nbsp;&nbsp;3.2.2 Selezionare quantità del menù <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.1 Introduzione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.2 Input <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.3 Elaborazione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.4 Output <br>  
3.3 Requisiti di prestazione <br> 
3.4 Vincoli di progetto

***
## 1. Introduzione
#### 1.1 Propositi
Il proposito di questo documento è quello di specificare i requisiti della nostra applicazione "Take-away" per facilitarne la comprensione. Questo documento è redatto seguendo le indicazioni contenute nel documento “IEEE Recommended Practice for Software Requirements Specifications” avente riferimento IEEE Std 830-1993 (Revision of IEEE Std 830-1984).

#### 1.2 Obiettivi
Si desidera fornire un servizio che permetta di ordinare dei menù di vari ristoranti selezionati dall'utente.

#### 1.3 Riferimenti 
Nessuno.

#### 1.4 Panoramica 
Il servizio che forniamo deve permettere all'utente di visualizzare differenti ristoranti ed i relativi menu, poter prenotare e visualizzare lo storico delle prenotazioni.


## 2. Descrizione generale
#### 2.1 Funzionalià del prodotto
 L'applicazione "Take-away" deve :
 -  consentire all'utente di registrarsi
 - consentire all'utente di effettuare il login
 - consentire all'utente di visualizzare i ristoranti disponibili
 - consentire all'utente di prenotare uno o più menu selezionando le quantità
 - consentire all'utente di visualizzare lo storico delle prenotazioni
 
####  2.2 Caratteristiche utente
L'utente dell'applicazione non deve avere particolari abilità in campo informatico, deve sapersi muovere all interno di una pagina web.

#### 2.3 Vincoli generali
Nessuno.

#### 2.4 Assunzioni e dipendenze
L'applicazione “Take-away dovrà essere utilizzata su dispostivi mobile installando l'applicazione.


## 3. Requisiti specifici
#### 3.1 Requisiti di interfaccia esterna
##### 3.1.1 Interfaccia utente
L'applicazione "Take-away" è dotata di una friendly user interface, costituita da più screen una per il login, una per la registrazione, una per la visualizzazione dei ristoranti, una per aggiungere una prenotazione ed un'altra per consultare lo storico delle prenotazioni.
##### 3.1.2 Interfaccia hardware
L'applicazione "Take-away”non deve interfacciarsi con nessun sistema hardware.
#####  3.1.3 Interfaccia software
L'applicazione "Take-away" deve interfacciarsi con tre sistemi software che si occupano della parte di backend, uno che gestisce l'autenticazione degli utenti, il secondo gestisce le prenotazioni ed il terzo relativo alla gestione dei ristoranti e dati relativi ad essi.

### 3.2 Requisti funzionali
#### 3.2.1 Effettuare il login
##### 3.2.1.1 Introduzione
Consenti al'utente di effetuare il login tramite username e password.
##### 3.2.1.2 Input
Inserire grazie al form l'username e password.
##### 3.2.1.3 Elaborazione
Dopo aver premuto il pulsante "Login" verrà contattato il sofware che si occupa della autenticazione, che effettua diversi controlli, come per esempio se l'utente esiste o se ha inserito correttamente i dati.
##### 3.2.1.4 Output
Se la riposta dal server di autenticazione è positiva verrà mostrato una pagina per aggiungere un messaggio, altrimenti verrà mostrato un messaggio di errore.

#### 3.2.2 Selezionare un ristorante
##### 3.2.2.1 Introduzione
Consente all'utente di selezionare un ristorante dopo essersi autenticato.
##### 3.2.2.2 Input
Sarà presente un bottone per selezionare il ristorante.
##### 3.2.2.3 Elaborazione
Dopo aver premuto il pulsante verrà contattato il server che si occupa di gestire i ristoranti, il quale effettua diversi controlli, come se l'utente è fornito di un token di autorizzazione.
##### 3.2.2.4 Output
Come output verrà mostrato una schermata con il menù e le quantità da selezionare.

#### 3.2.3 Selezionare le quantità del menù che si desidera
##### 3.2.3.1 Introduzione
Consente all'utente di selezionare le quantità del menù che si desidera.
##### 3.2.3.2 Input
Saranno presenti due bottoni (+ -) per aggiungere o togliere una determinata quantità dal menù che si vuole prenotare e un bottone ordina che prende tutti gli oggetti selezionati.
##### 3.2.3.3 Elaborazione
Dopo aver premuto il pulsante verrà contattato il server che si occupa di gestire i menù, il quale effettua diversi controlli, come se l'utente è fornito di un token di autorizzazione.
##### 3.2.3.4 Output
Come output viene incrementato il numero della quantità selezionata dall'utente.


### Requisiti di prestazione
Sono richiesti tempi di risposta ragionevolmente contenuti per la visualizzazione della mappa con i relativi messaggi.

### Vincolo di progetto
Nessuno.
