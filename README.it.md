<img src="screenshots/icon.png" alt="BamPI icon" width="96">

# BamPI

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · **Italiano** · [Polski](README.pl.md) · [Русский](README.ru.md)

BamPI controlla più stampanti Bambu Lab da un unico posto, nella vostra rete. Un piccolo server funziona su un Raspberry Pi. Si usa da un computer Windows o da un telefono Android.

Le stampanti lavorano in modalità LAN Only con Developer Mode attivo. BamPI non usa il cloud di Bambu Lab.

BamPI è un programma indipendente. Non è creato, approvato o supportato da Bambu Lab.

**Scarica:** [Windows (BamPI-Setup.exe)](https://github.com/Goldm9/BamPI/releases/latest/download/BamPI-Setup.exe) · [Android (BamPI.apk)](https://github.com/Goldm9/BamPI/releases/latest/download/BamPI.apk)

![Printers page](screenshots/it/printers.png)

> Le immagini mostrano la demo integrata. Stampanti, file, unità e persone sono inventati, e la telecamera mostra un’immagine di prova.

## Indice

- [Che cosa serve](#che-cosa-serve)
- [Stampanti](#stampanti)
- [Telecamera](#telecamera)
- [File](#file)
- [Avviare una stampa](#avviare-una-stampa)
- [Coda](#coda)
- [Ordini e costi](#ordini-e-costi)
- [Statistiche](#statistiche)
- [Cronologia](#cronologia)
- [Energia](#energia)
- [Manutenzione](#manutenzione)
- [Archiviazione](#archiviazione)
- [Aggiungere una stampante](#aggiungere-una-stampante)
- [Impostazioni](#impostazioni)
- [App per Android](#app-per-android)
- [Installazione](#installazione)
- [Che cosa è stato provato](#che-cosa-è-stato-provato)
- [Responsabilità](#responsabilità)
- [Limiti](#limiti)
- [Privacy](#privacy)
- [Sostieni](#sostieni)
- [Licenza](#licenza)

## Che cosa serve

- Un Raspberry Pi 3, 4 o 5 e una scheda SD da 16 GB o più.
- Un computer con Windows a 64 bit, per preparare la scheda e usare il programma.
- Stampanti Bambu Lab nella stessa rete, con LAN Only e Developer Mode attivi.
- Per i file di stampa si consiglia un’unità USB nel Raspberry Pi. Senza, si usano 4 GB della scheda SD.
- File preparati in Bambu Studio ed esportati come `.gcode.3mf`.

BamPI conosce questi modelli: X1, X1 Carbon, X1E, P1P, P1S, P2S, A1, A1 mini, H2D, H2D Pro, H2S, H2C e X2D. Vedere [Che cosa è stato provato](#che-cosa-è-stato-provato).

## Stampanti

La prima pagina mostra una scheda per ogni stampante. Vi si vede:

- lo stato: in stampa, in pausa, libera o con un problema;
- l’avanzamento in percentuale, il tempo rimasto e lo strato attuale;
- il nome del file e chi ha avviato la stampa;
- le temperature di ugello, piatto e camera di stampa, se la stampante le comunica;
- il filamento in ogni slot AMS o sulla bobina esterna, con il colore;
- il consumo elettrico stimato;
- una foto dalla telecamera della stampante.

Dalla scheda si può mettere in pausa, riprendere e fermare una stampa. Quando è finita, togliete il pezzo e premete **Piatto liberato**. Fino ad allora la coda non invia nulla di nuovo a quella stampante.

I filtri sopra le schede mostrano solo le stampanti che stampano, sono libere, hanno un problema o un AMS non pieno. Ogni stampante ha anche un registro di ciò che ha fatto il server e di ciò che ha risposto la stampante.

<img src="screenshots/it/printer-card.png" alt="Printer card" width="360">

## Telecamera

La scheda mostra una foto del piatto, che si può aggiornare. Premete **Dal vivo** per vedere il video nello stesso punto.

Più telecamere possono essere dal vivo insieme: di norma 2 su un Raspberry Pi 3 e 4 sui modelli più recenti. Si può cambiare nelle impostazioni. Nelle serie X1, P2, H2 e X2, LAN liveview deve essere attivo sulla stampante.

<img src="screenshots/it/camera.png" alt="Live camera" width="360">

## File

I file di stampa sono conservati sul Raspberry Pi. Potete:

- trascinare file `.gcode.3mf` nella finestra o sceglierli;
- inviare file da Esplora file di Windows: clic destro, **Invia a**, **BamPI**;
- creare cartelle, rinominarle e spostare file tra di esse;
- vedere immagine, modello di stampante, ugello, filamento, durata e peso di ogni file.

![Files page](screenshots/it/files.png)

## Avviare una stampa

Per ogni file si sceglie:

- una stampante precisa o una qualsiasi stampante libera del modello giusto;
- il numero di copie;
- se usare l’AMS;
- un ordine, se i pezzi ne fanno parte;
- quando iniziare: in coda, ora oppure in una data e a un’ora precise.

BamPI controlla prima il file. Un file per un altro modello o un altro ugello non viene inviato alla stampante. Tipo e colore del filamento nel file vengono abbinati agli slot AMS.

![Setting a start time](screenshots/it/start-time.png)

## Coda

La coda assegna ogni lavoro alla prima stampante libera adatta: modello e ugello giusti, filamento caricato e piatto liberato. Si possono spostare i lavori su e giù, annullarli o cambiare l’ora di avvio. Se un lavoro aspetta, la coda dice perché.

Se una stampa è programmata per una certa ora e la stampante non è pronta, il server aspetta altri 10 minuti. Poi il lavoro viene segnato come «Non avviata», con il motivo.

Per escludere una stampante dalla coda, premete **Escludi dalla coda** sulla sua scheda. La coda non le invia più nulla di nuovo, ma una stampa in corso continua. I lavori per una qualsiasi stampante libera vanno alle altre, quelli destinati solo a questa aspettano. Si può ancora avviare una stampa a mano. **Rimetti in coda** la include di nuovo.

<img src="screenshots/it/out-of-queue.png" alt="Printer taken out of the queue" width="360">

![Queue page](screenshots/it/queue.png)

## Ordini e costi

Un ordine raggruppa stampe che vanno insieme, per esempio 60 supporti per telefono. BamPI conta pezzi finiti, tempo, filamento, elettricità e costo, per l’intero ordine e per pezzo. Anche le stampe non riuscite rientrano nel costo.

Si indicano la valuta, il prezzo dell’elettricità e il prezzo al chilogrammo di ogni tipo di filamento.

![Orders page](screenshots/it/orders.png)

## Statistiche

Stampe finite e interrotte, tempo, filamento, elettricità e costo, in totale e per ogni stampante. Si può scegliere 7 giorni, 30 giorni, un anno o tutto il periodo.

![Statistics page](screenshots/it/stats.png)

## Cronologia

Un elenco di tutte le stampe con file, stampante, inizio, fine, risultato, filamento, chi l’ha avviata, elettricità e costo. Si può cercare per nome del file e filtrare per stampante, utente e periodo.

Compaiono anche le stampe avviate da Bambu Studio, ma senza il peso del filamento.

![Print history page](screenshots/it/history.png)

## Energia

Questa pagina aiuta quando molte stampanti condividono una linea elettrica debole. Mostra potenza e corrente stimate in questo momento, il massimo possibile e il carico su ognuna delle tre fasi.

Si sceglie la fase di ogni stampante e una di due regole per ogni fase:

- **Auto**: indicate gli ampere dell’interruttore. La coda avvia la stampante successiva solo quando c’è posto per il suo riscaldamento. Il 20 % resta di riserva.
- **Manuale**: impostate una pausa in minuti tra gli avvii.

Le stampanti non comunicano i watt, quindi i numeri sono stime basate sullo stato della stampante e sulla tabella pubblicata da Bambu Lab. BamPI non vede altri apparecchi sulla linea e non sostituisce la protezione elettrica.

![Power page](screenshots/it/power.png)

## Manutenzione

BamPI conta le ore di stampa di ogni stampante e indica quando pulire, lubrificare o controllare qualcosa. Dopo il lavoro premete **Fatto** e il conteggio riparte. Un amministratore può cambiare gli intervalli e inserire le ore stampate prima di BamPI.

![Maintenance page](screenshots/it/maintenance.png)

<img src="screenshots/it/maintenance-intervals.png" alt="Maintenance intervals" width="420">

## Archiviazione

Qui si vedono le unità USB del Raspberry Pi e lo spazio libero. Si sceglie quale unità contiene i file di stampa e quale il database, e si può rimuovere un’unità in sicurezza.

Se si rimuove l’unità con il database, le stampanti si possono ancora controllare.

![Storage page](screenshots/it/storage.png)

## Aggiungere una stampante

BamPI cerca le stampanti nella rete ed elenca quelle trovate. Poi basta inserire l’Access Code. Si può anche inserire tutto a mano: nome, modello, indirizzo IP, numero di serie e Access Code. Questi dati sono sullo schermo della stampante.

Se una stampante riceve un nuovo indirizzo IP, il server la ritrova grazie al numero di serie.

![Add printer page](screenshots/it/add-printer.png)

## Impostazioni

- **Lingua**: inglese, ucraino, tedesco, francese, spagnolo, italiano, polacco e russo.
- **Utenti**: un amministratore può fare tutto. Un operatore lavora con file, coda, ordini e stampe, ma non modifica stampanti, utenti, prezzi o archiviazione.
- **Telecamere**: quante possono essere dal vivo insieme.
- **Copia di sicurezza**: salvare stampanti, utenti, coda, cronologia, ordini e impostazioni in un solo file e ripristinarli. I file di stampa non sono inclusi. La copia contiene gli Access Code delle stampanti, quindi conservatela con cura.
- **Rete**: vedere come è collegato il Raspberry Pi e aggiungere un’altra rete Wi-Fi. Un cavo di rete funziona senza impostazioni.
- **Accesso remoto**: collegarsi da fuori casa con Tailscale. Serve un proprio account Tailscale.
- **Aggiornamento del server**: il programma per Windows può aggiornare il server sul Raspberry Pi. Se la nuova versione non parte, il Pi torna alla precedente.

![Settings page](screenshots/it/settings.png)

![Backup, cameras and network](screenshots/it/settings-backup-network.png)

## App per Android

L’app ha le stesse pagine del programma per Windows, tranne l’aggiornamento del server. Si può anche condividere un file con BamPI da un’altra app. Quando il server ha una versione più recente, l’app propone di installarla.

![Android app](screenshots/it/android.png)

## Installazione

1. Scaricate `BamPI-Setup.exe` dalla pagina [Releases](../../releases) e apritelo. Il programma non è firmato, quindi Windows può mostrare un avviso. Scegliete **Ulteriori informazioni**, poi **Esegui comunque**.
2. Scegliete una lingua. Per dare prima un’occhiata, aprite la demo. Funziona senza Raspberry Pi e senza stampanti.
3. Preparate la scheda SD. Il programma di installazione scarica Raspberry Pi OS dal sito ufficiale e lo scrive sulla scheda con le vostre impostazioni. **Tutto il contenuto della scheda scelta viene cancellato.**
4. Inserite la scheda nel Raspberry Pi e accendetelo. Il primo avvio richiede Internet e dura diversi minuti.
5. Installate BamPI sul computer con lo stesso programma di installazione e accedete con il nome e la password scelti. Si può scegliere la cartella e se creare un collegamento sul desktop.
6. Aggiungete le stampanti.
7. Per Android, aprite l’indirizzo del Raspberry Pi nel browser del telefono e scaricate l’app, oppure prendete `BamPI.apk` dalla pagina Releases.

![Installer, first page](screenshots/it/installer.png)

![Installer, settings for the Raspberry Pi](screenshots/it/installer-settings.png)

![Installer, BamPI on the computer](screenshots/it/installer-app.png)

## Che cosa è stato provato

BamPI è un programma nuovo. Leggete queste righe prima di farvi affidamento.

- La stampa dal server, l’abbinamento dei colori del filamento e lo stato finale sono stati verificati su una vera X2D con un Raspberry Pi 3.
- Gli altri modelli sono supportati secondo il protocollo documentato e noto alla comunità, ma non sono stati verificati su stampanti reali.
- Raspberry Pi 4 e 5 non sono ancora stati verificati.

Se qualcosa non funziona con la vostra stampante, scrivete nella pagina [Issues](../../issues).

## Responsabilità

L’autore ha provato BamPI sulla propria stampante. Usate BamPI a vostro rischio: l’autore non è responsabile dei danni alle vostre stampanti.

## Limiti

- Sono accettati solo file `.gcode.3mf`. BamPI non fa lo slicing dei modelli.
- Le stampanti senza LAN Only e Developer Mode non si possono controllare.
- Un Raspberry Pi 3 Model B funziona solo con Wi-Fi a 2,4 GHz.
- Una rete Wi-Fi che consente solo WPA3 non è supportata. Usate WPA2 o WPA2/WPA3.
- La connessione tra il programma e il server non è cifrata. Non aprite il server a Internet. Per l’accesso dall’esterno usate Tailscale.

## Privacy

BamPI non ha pubblicità e non raccoglie statistiche su di voi. Dati delle stampanti, Access Code e cronologia restano sul vostro Raspberry Pi. Internet serve per scaricare il sistema e le sue parti durante l’installazione, per controllare l’ora e per Tailscale, se lo attivate.

## Sostieni

BamPI è gratuito. Se vi è utile, potete sostenere l’autore su [Ko-fi](https://ko-fi.com/bampi). La voce **Sostieni** del menu apre la stessa pagina. Nessuna funzione dipende da questo.

## Licenza

BamPI si può scaricare e usare gratuitamente. Il codice sorgente non è pubblicato. Non è consentito copiare, modificare o vendere BamPI senza il permesso dell’autore.

BamPI usa librerie di altri progetti, che mantengono le proprie licenze. Vedere [l’elenco e i testi delle licenze](licenses/third-party-licenses.txt).

Bambu Lab, Bambu Studio e i nomi delle stampanti sono marchi dei rispettivi proprietari. Qui servono solo a indicare con quali stampanti funziona BamPI.
