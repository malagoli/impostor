# Prompt: ricreare "L'Impostore" da zero, con partite su più telefoni

> Copia tutto quello che segue in una nuova conversazione con un assistente di programmazione.

---

Devi costruire **"L'Impostore"**: un gioco di parole e bluff in **italiano**, per 3-12 giocatori, giocabile dal browser del telefono. Il gioco ha **due modalità**:

1. **Un telefono**: un solo dispositivo passa di mano in mano (pass-and-play). Funziona offline, senza server.
2. **Più telefoni**: ogni giocatore usa il proprio telefono e la partita si sincronizza in tempo reale tramite una stanza con codice.

Le regole, le parole e il punteggio sono identici nelle due modalità. Cambia solo il modo in cui le informazioni arrivano ai giocatori. Tutti i testi dell'interfaccia sono in italiano.

## 1. Regole del gioco

### Ruoli
- Ogni round si sceglie una **parola segreta** da un mazzo (vedi §4).
- Tutti i giocatori sono **cittadini** e ricevono la parola, tranne gli **impostori**, che non la ricevono.
- Numero di impostori: **1** con 3-6 giocatori, **2** con 7 o più. Quando sono due, nessuno dei due sa chi è l'altro.
- Gli impostori non devono essere gli stessi del round precedente, quando è possibile.
- Ogni impostore riceve **2 suggerimenti** legati alla parola:
  - il **1° suggerimento** è sempre visibile;
  - il **2° suggerimento** è coperto: l'impostore può sbloccarlo con un pulsante "Sblocca · −1 punto". Il costo viene tolto dai punti che l'impostore fa in quel round, senza mai scendere sotto zero (vedi §3).

### Fasi di un round
1. **Distribuzione.** Ogni giocatore vede in privato la propria carta: la parola segreta, oppure "Sei l'impostore" / "Sei un impostore" con i suggerimenti.
2. **Discussione.** A turno ogni giocatore dice ad alta voce **una sola parola** collegata alla parola segreta. Al primo giro di discussione si fanno due giri. L'app sceglie a caso chi parla per primo, **mai un impostore**, e mostra l'ordine dei turni. Il timer è facoltativo: nessuno, 60, 90 o 120 secondi.
3. **Voto segreto.**
   - Ogni **cittadino** ancora in gioco sceglie di nascosto chi eliminare, tra gli altri giocatori in gioco (non sé stesso).
   - Ogni **impostore** **non vota**. Al suo posto scrive la parola segreta che pensa sia, oppure tocca "Non lo so, salta". Ha **un solo tentativo per round**. Nelle votazioni successive dello stesso round vede "Hai già scritto la tua parola" e va avanti senza scrivere niente.
   - Il voto deve sembrare uguale per tutti dall'esterno: nessuno deve poter capire chi è impostore da come si svolge il turno di voto.
4. **Risultato.**
   - Esce chi prende più voti. In caso di **pareggio**, o se nessuno ha votato, non esce nessuno.
   - Si rivela se l'eliminato era cittadino o impostore.
   - La tabella dei voti mostra **tutti** i giocatori in gioco con il numero di voti ricevuti. Non deve rivelare chi ha votato e chi no.
5. **Più votazioni (solo con 2 impostori).** Dopo ogni voto si fa un nuovo giro di parole (una parola a testa, solo chi è ancora in gioco) e un nuovo voto, fino a un massimo di **3 votazioni** per round. Con 1 impostore c'è **una sola votazione**.
   - Il round finisce quando: tutti gli impostori sono eliminati, **oppure** gli impostori rimasti sono almeno quanti i cittadini rimasti, **oppure** si è raggiunto il numero massimo di votazioni.
   - Gli eliminati non parlano e non votano più fino alla fine del round.
6. **Fine round.** Si mostrano la parola, la sua categoria, gli impostori, i loro suggerimenti, chi ha sbloccato il 2°, e la parola scritta da ogni impostore con l'esito "Giusta" / "Sbagliata".
   - La verifica della parola è automatica (vedi §3.2). Il gruppo può correggerla con un pulsante "Segna giusta" / "Segna sbagliata", per esempio per un sinonimo.
   - Poi "Calcola i punti": tabella con i punti del round, il **motivo di ogni punto** (per esempio "+4 voti sull'impostore (2)", "+5 non scoperto", "−1 secondo suggerimento") e il totale.
7. **Fine partita.** Dopo il numero di round scelto (3, 5, 7 o 10) si mostrano la classifica finale con podio (gestire i pari merito), la tabella completa e lo storico round per round (parola, impostori, esito). Pulsanti: "Rivincita con gli stessi giocatori" e "Cambia giocatori o impostazioni".

## 2. Livelli di difficoltà

| Livello | Parole | Suggerimenti |
|---|---|---|
| Facile | comuni e concrete | molto vicini alla parola (Pizza → Forno, Napoli) |
| Medio | meno ovvie | per associazione (Faro → Luce, Costa) |
| Difficile | rare o astratte | vaghi e laterali (Nostalgia → Passato, Fotografia) |

## 3. Punteggio

### 3.1 Tabella (punti per round)

| Situazione | Facile | Medio | Difficile |
|---|---|---|---|
| Cittadino: per ogni votazione in cui vota un impostore | +2 | +2 | +2 |
| Cittadini: bonus a testa per ogni impostore eliminato che **non** ha scritto la parola giusta | +1 | +1 | +2 |
| Impostore non eliminato a fine round | +4 | +5 | +6 |
| Impostore: per ogni voto di un cittadino finito su un innocente | +1 (max 3) | +1 (max 3) | +1 (max 3) |
| Impostore che scrive la parola giusta al voto (vale anche se poi viene eliminato) | +2 | +3 | +4 |
| Impostore che ha sbloccato il 2° suggerimento | −1 | −1 | −1 |

Dettagli di calcolo:
- Il bonus squadra va a **tutti** i cittadini, anche a quelli eliminati per errore.
- Il bonus "inganno" va a ogni impostore che era ancora in gioco in quella votazione. Si sommano tutte le votazioni del round, con un massimo di +3 per impostore per round.
- Il costo del 2° suggerimento si applica per ultimo: `punti_round = max(0, punti_round − 1)`. Se l'impostore ha 0 punti nel round, nella spiegazione scrivi "secondo suggerimento (niente da scalare)".
- Un innocente eliminato non perde punti.
- Più alto è il livello, più vaghi sono i suggerimenti: per questo l'impostore guadagna di più se la scampa.
- Tieni tutti i valori in un'unica tabella di configurazione (`SCORING`), così è facile ritoccarli.

### 3.2 Verifica della parola scritta
Normalizza entrambe le parole:
1. minuscolo e spazi tolti ai bordi;
2. via un articolo iniziale (`il, lo, la, i, gli, le, un, uno, una`, e `l'`, `un'`, `dell'`, `nell'`);
3. via gli accenti (NFD, poi rimozione dei segni diacritici);
4. via tutto ciò che non è lettera o cifra.

La parola è giusta se le due forme normalizzate sono uguali, **oppure** se la parola segreta ha almeno 5 lettere e la distanza di Levenshtein è ≤ 1 (un errore di battitura). Esempi che devono passare: "il castello", "castelo" → Castello; "l'eco" → Eco; "tiramisu" → Tiramisù. Esempi che non devono passare: "ego" → Eco; "limone" → Castello.

## 4. Parole e categorie
- 9 categorie: **Cibo, Luoghi, Animali, Persone e mestieri, Oggetti e mezzi, Feste e tempo libero, Natura, Italia, Concetti**. I Concetti esistono solo a Medio e Difficile.
- Nella preparazione le categorie sono chip selezionabili, ognuna con il numero di parole disponibili al livello scelto, più un pulsante "Tutte / Nessuna". Mostra il totale delle parole disponibili. Servono almeno 5 parole per iniziare.
- Ogni voce ha: parola, categoria, livello, suggerimento 1, suggerimento 2.
- Nessuna parola deve ripetersi finché il mazzo filtrato non è esaurito. Quando si esaurisce, si rimescola.
- Usa **esattamente** l'elenco dell'Appendice A (330 parole: 100 Facile, 116 Medio, 114 Difficile). Ci sono test che verificano i conteggi e l'assenza di duplicati.

## 5. Modalità "Un telefono" (pass-and-play)
- **Preparazione:** nomi dei giocatori con aggiungi/rimuovi (3-12 giocatori, nomi diversi e non vuoti; esempi già inseriti: Giulia, Marco, Sara, Luca, Chiara). Sotto i nomi una riga dice quanti impostori ci saranno ("Con 7 giocatori: 2 impostori, fino a 3 votazioni per round"). Poi difficoltà, categorie, numero di round, timer e il pulsante "Inizia la partita".
- **Distribuzione:** schermata "Passa il telefono a Giulia" con un indicatore di avanzamento. Il pulsante **"Ho visto, copri e passa"** sta **sopra** la carta. La carta è coperta; un tocco la gira con un'animazione 3D. Dopo "Ho visto" la carta si richiude e solo allora (circa 450 ms) compare il nome del giocatore successivo. Durante quell'attesa i tocchi sulla carta vanno ignorati, altrimenti il giocatore successivo si troverebbe la carta già scoperta.
- **Voto segreto:** schermata "Passa il telefono a X" → pulsante "Sono X, voglio votare" → griglia di nomi → "Conferma: elimina Y". Per gli impostori, al posto della griglia: campo di testo (Invio conferma), "Conferma la parola" e "Non lo so, salta".
- **Salvataggio:** salva lo stato in `localStorage` (proteggi ogni lettura e scrittura con try/catch).
  - Se la pagina si ricarica a metà partita, il gioco riprende **da solo** dal punto esatto, con la stessa parola. È fondamentale: senza questo, una ricarica a metà distribuzione fa ripartire il round con un'altra parola e i giocatori ricevono parole diverse.
  - Con "Esci" (che chiede un secondo tocco per conferma) si torna alla schermata iniziale. La partita resta salvata e marcata come "uscita": niente ripresa automatica, ma un banner "Partita in corso: round 2 di 5 · **Riprendi**" che la riapre esattamente dove era.
  - La schermata iniziale **non deve cancellare** la partita salvata. Una nuova partita la sostituisce; la fine partita la cancella.
- Ricorda in `localStorage` anche le ultime impostazioni (nomi, livello, categorie, round, timer).

## 6. Modalità "Più telefoni" (la novità)

### 6.1 Flusso
1. **Crea stanza.** Chi ospita (l'host) inserisce il proprio nome e crea una stanza. Riceve un **codice di 4 lettere** (senza lettere ambigue come O/0 e I/1), un link di invito e un **QR code** da mostrare agli altri.
2. **Entra.** Gli altri aprono il link o inseriscono il codice, poi scrivono il proprio nome. Il nome dev'essere unico nella stanza; se è già preso, l'app lo dice chiaramente.
3. **Sala d'attesa.** Tutti vedono la lista dei giocatori, con un pallino verde per chi è connesso. L'host sceglie difficoltà, categorie, round e timer, e tutti vedono le impostazioni in tempo reale. L'host può rimuovere un giocatore e avvia la partita quando ci sono almeno 3 persone. Chi arriva a partita iniziata entra come spettatore e gioca dal round successivo.
4. **Distribuzione.** Ognuno vede **solo la propria carta**, sul proprio telefono, con la stessa animazione. L'impostore può sbloccare il 2° suggerimento dal proprio telefono. Quando un giocatore tocca "Ho visto", gli altri vedono il suo nome segnato come pronto ("5 di 7 pronti"). La discussione parte quando tutti sono pronti, oppure quando l'host la forza.
5. **Discussione.** Tutti i telefoni mostrano l'ordine dei turni ed evidenziano chi parla. L'host (o chi sta parlando) tocca "Fatto" per passare la parola. Il timer è **sincronizzato**: il server salva l'istante di fine e ogni telefono calcola il tempo rimasto. L'host avvia, mette in pausa e passa al voto.
6. **Voto.** Ognuno vota sul proprio telefono: i cittadini scelgono un nome, gli impostori scrivono la parola. Gli altri vedono solo "4 di 6 hanno votato". Non si vede chi ha votato, perché gli impostori non votano e sarebbero riconoscibili. Quando tutti hanno votato, il risultato appare insieme su tutti i telefoni. Se un giocatore è disconnesso, l'host può "saltare" il suo voto.
7. **Risultato, fine round e punti:** come nella modalità a un telefono, mostrati a tutti contemporaneamente. Solo l'host può correggere "Segna giusta / sbagliata" e passare al round successivo.
8. **Fine partita:** classifica, podio e storico su tutti i telefoni; l'host può lanciare la rivincita.

### 6.2 Architettura
- **Il server decide tutto.** Lo stato completo della partita vive solo sul server. Ogni client riceve una **vista personale** già filtrata:
  - un cittadino riceve la parola, mai i suggerimenti né chi sono gli impostori;
  - un impostore riceve i suggerimenti (il 2° solo dopo lo sblocco), mai la parola;
  - durante il voto nessuno riceve i voti degli altri né le parole scritte dagli impostori;
  - tutto viene rivelato solo a fine votazione o a fine round.
  - Così nessuno può barare guardando gli strumenti per sviluppatori del browser.
- Il server sceglie parola e impostori, calcola eliminazioni e punteggi, verifica la parola scritta e controlla che ogni azione sia valida per chi la manda e per la fase in corso. Esempi: un impostore non può votare; un eliminato non può votare; solo l'host cambia le impostazioni.
- **Stack consigliato:** Cloudflare Workers con un **Durable Object per stanza** e **WebSocket**, e il frontend statico servito dallo stesso Worker. In alternativa va bene un piccolo server Node con WebSocket, oppure Supabase o Firebase, purché i dati segreti restino filtrati lato server (con regole o funzioni server) e non arrivino al client.
- **Logica condivisa:** la logica di gioco (estrazione, voti, fine round, punteggio, verifica della parola) sta in **un unico modulo puro**, senza accesso al DOM né alla rete. La usano sia la modalità a un telefono (nel browser) sia il server, così le regole non divergono.
- **Protocollo:** messaggi JSON con un campo `type`.
  - Dal client: `join`, `setSettings`, `start`, `ready`, `unlockHint`, `nextSpeaker`, `timer`, `toVote`, `vote`, `guess`, `skipGuess`, `skipVoter`, `fixGuess`, `nextRound`, `rematch`, `kick`.
  - Dal server: `state`, con la vista personale completa a ogni cambiamento (più semplice e robusto che inviare differenze), ed `error` con un messaggio in italiano.
- **Riconnessione:**
  - Ogni giocatore riceve un `playerId` segreto, salvato in `localStorage` per stanza. Se il telefono si blocca o la pagina si ricarica, rientra nello stesso posto con lo stesso ruolo, senza perdere la carta.
  - Mostra un banner "Riconnessione…" e riprova con attesa crescente.
  - Se l'host si disconnette per più di 30 secondi, il ruolo di host passa al giocatore connesso da più tempo.
- **Pulizia:** le stanze inattive da più di 6 ore vengono cancellate. Massimo 12 giocatori più gli spettatori.
- **Niente account:** nessun login, si entra solo con nome e codice della stanza.

## 7. Interfaccia e grafica
- Una sola colonna, larga al massimo circa 560 px, pensata per il telefono (deve funzionare da 360 px in su, senza scorrimento orizzontale).
- Tema "tavolo da gioco":
  - sfondo panno verde scuro (`#133f35` → `#0c2c25`);
  - carte color avorio (`#f6f1e4`) con inchiostro scuro;
  - accento giallo senape (`#f0b43c`), rosso per l'impostore (`#e5553f`), verde chiaro per i successi (`#7fd49b`).
- Il dorso della carta è rosso a righe diagonali con un grande "?" su un cerchio avorio. La carta dell'impostore è scura, con la scritta rossa e i suggerimenti in riquadri tratteggiati gialli.
- Caratteri (Google Fonts):
  - **Bricolage Grotesque** per titoli e parole sulle carte;
  - **Figtree** per il testo;
  - **JetBrains Mono** per etichette, punteggi e timer, con cifre tabellari.
- Pulsanti grandi a pillola. Focus da tastiera visibile. Rispetta `prefers-reduced-motion`.
- Barra in alto durante la partita: "Round 2/5 · Medio · 2 imp." e un pulsante "Esci" con doppio tocco di conferma.
- La sezione **"Come si gioca"** si apre e chiude in fondo alla schermata iniziale. Contiene le regole in passi numerati, un esempio (Pizza → Forno, Napoli; l'impostore dice "Margherita") e la tabella dei punti per i tre livelli, generata dalla configurazione `SCORING`.
- Schermata iniziale: titolo "L'Impostore", poi due grandi scelte: **"Un telefono"** e **"Più telefoni"** (con "Crea stanza" / "Entra con un codice").

## 8. Test richiesti
Scrivi test automatici per il modulo di logica e almeno uno end-to-end (per esempio Playwright, con 4-8 browser simulati nella stessa stanza). Devono verificare che:
1. Tutti i cittadini dello stesso round ricevano **la stessa parola**, in entrambe le modalità, anche dopo una ricarica di pagina a metà distribuzione.
2. Con 3-6 giocatori ci sia 1 impostore, con 7-12 ce ne siano 2, e nessuno inizi la discussione da impostore.
3. Gli impostori non possano votare e possano scrivere la parola una sola volta per round.
4. Pareggi e voti assenti non eliminino nessuno.
5. Le condizioni di fine round con 2 impostori funzionino tutte e tre.
6. Il punteggio dia questi risultati per questi casi:
   - 5 giocatori, livello Medio, tutti i cittadini votano l'impostore, che scrive una parola sbagliata: ogni cittadino +3, impostore 0;
   - stesso caso, ma l'impostore ha sbloccato il 2° suggerimento: impostore sempre 0, con la spiegazione "niente da scalare";
   - 8 giocatori, 2 impostori, 3 votazioni tutte su innocenti: ogni impostore +5 non scoperto, +3 inganno (massimo raggiunto), −1 se ha sbloccato il 2° suggerimento;
   - impostore eliminato che aveva scritto la parola giusta: +3 a Medio, e nessun bonus squadra per lui ai cittadini.
7. La verifica della parola dia gli esiti di §3.2.
8. Nella modalità a più telefoni, il messaggio `state` di un impostore non contenga mai la parola, quello di un cittadino non contenga mai i suggerimenti, e nessuno riceva i voti altrui prima della rivelazione.
9. "Riprendi" riapra la partita esatta dopo "Esci" e una ricarica.
10. Il mazzo contenga 100/116/114 parole senza duplicati.

## 9. Consegna
- Codice organizzato in: modulo di logica condivisa, frontend, server, test.
- Un README in italiano che spiega come avviarlo in locale e come pubblicarlo (per esempio `wrangler deploy` se usi Cloudflare).
- Prima di dire che hai finito, esegui i test e una partita completa a più telefoni con almeno 7 giocatori simulati.

---

## Appendice A: elenco completo delle parole

Formato: **Parola (suggerimento 1, suggerimento 2)**.

### Facile
- **Cibo** — Pizza (Forno, Napoli); Gelato (Cono, Freddo); Caffè (Tazzina, Moka); Pasta (Pentola, Sugo); Banana (Gialla, Buccia); Pane (Forno, Briciole); Fragola (Rossa, Panna); Uovo (Gallina, Guscio); Cioccolato (Cacao, Dolce); Mela (Albero, Torsolo); Formaggio (Latte, Grattugia); Patatine (Fritte, Sale); Latte (Mucca, Bianco)
- **Luoghi** — Spiaggia (Sabbia, Ombrellone); Scuola (Zaino, Lavagna); Ospedale (Medico, Barella); Cinema (Popcorn, Biglietto); Montagna (Vetta, Sentiero); Supermercato (Carrello, Cassa); Piscina (Nuoto, Cloro); Zoo (Animali, Gabbie); Aeroporto (Aerei, Valigia); Parco (Panchina, Alberi); Ristorante (Cameriere, Menù); Chiesa (Campane, Messa)
- **Animali** — Gatto (Fusa, Baffi); Cane (Guinzaglio, Abbaiare); Leone (Criniera, Ruggito); Elefante (Proboscide, Grande); Pesce (Acqua, Pinne); Cavallo (Zoccoli, Galoppo); Ape (Miele, Pungiglione); Mucca (Latte, Muggire); Coniglio (Carote, Orecchie); Serpente (Veleno, Strisciare); Gallina (Uova, Pollaio); Farfalla (Ali, Bruco)
- **Persone e mestieri** — Pompiere (Incendio, Sirena); Dentista (Denti, Trapano); Poliziotto (Divisa, Manette); Cuoco (Cucina, Cappello); Maestra (Scuola, Bambini); Medico (Camice, Visita); Postino (Lettere, Buste); Pilota (Aereo, Cabina); Contadino (Campi, Trattore); Calciatore (Pallone, Gol); Nonna (Biscotti, Nipoti); Pittore (Pennello, Quadro)
- **Oggetti e mezzi** — Telefono (Chiamata, Schermo); Ombrello (Pioggia, Aprire); Orologio (Lancette, Ore); Letto (Cuscino, Dormire); Frigorifero (Freddo, Cucina); Libro (Pagine, Lettura); Chitarra (Corde, Accordi); Bicicletta (Pedali, Catena); Automobile (Volante, Benzina); Occhiali (Lenti, Vista); Forbici (Tagliare, Lame); Televisione (Telecomando, Canali); Treno (Binario, Stazione)
- **Feste e tempo libero** — Natale (Regali, Dicembre); Compleanno (Torta, Candeline); Matrimonio (Sposi, Anelli); Carnevale (Maschere, Coriandoli); Tennis (Racchetta, Rete); Vacanze (Valigia, Estate); Pasqua (Uova, Colomba); Concerto (Palco, Cantante); Picnic (Coperta, Prato); Halloween (Zucca, Dolcetto); Capodanno (Brindisi, Mezzanotte); Gita (Pullman, Panini); Videogioco (Joystick, Livelli)
- **Natura** — Neve (Inverno, Pupazzo); Pioggia (Nuvole, Gocce); Sole (Caldo, Estate); Mare (Onde, Sale); Fiore (Petali, Profumo); Albero (Foglie, Tronco); Luna (Notte, Stelle); Fuoco (Fiamme, Caldo); Vento (Soffiare, Aquilone); Fiume (Acqua, Ponte); Bosco (Alberi, Funghi); Temporale (Tuoni, Fulmini)
- **Italia** — Colosseo (Roma, Gladiatori); Venezia (Gondole, Canali); Torre di Pisa (Pendente, Toscana); Mozzarella (Bufala, Bianca); Ferrari (Rossa, Formula 1); Lasagna (Strati, Forno); Vespa (Scooter, Anni '60); Sanremo (Festival, Canzoni); Panettone (Natale, Milano); Vesuvio (Napoli, Vulcano); Cannolo (Sicilia, Ricotta); Carbonara (Uova, Guanciale); Tricolore (Bandiera, Verde)

### Medio
- **Cibo** — Tiramisù (Strati, Cacao); Sushi (Riso, Bacchette); Oliva (Ramo, Olio); Popcorn (Mais, Scoppiare); Limone (Aspro, Sorrento); Peperoncino (Calabria, Bruciare); Cipolla (Lacrime, Soffritto); Hamburger (Panino, America); Zucchero (Bustina, Caffè); Brodo (Malato, Caldo); Melanzana (Viola, Parmigiana); Croissant (Colazione, Francia); Noce (Guscio, Schiaccianoci)
- **Luoghi** — Biblioteca (Silenzio, Prestito); Faro (Luce, Costa); Museo (Quadri, Guida); Castello (Torre, Fossato); Mercato (Bancarelle, Contrattare); Palestra (Sudore, Pesi); Farmacia (Ricetta, Croce); Discoteca (Musica, Notte); Ponte (Fiume, Arco); Cimitero (Lumini, Fiori); Prigione (Sbarre, Fuga); Banca (Soldi, Sportello); Hotel (Reception, Chiavi)
- **Animali** — Pinguino (Ghiaccio, Smoking); Formica (Fila, Briciola); Pipistrello (Grotta, Notte); Giraffa (Collo, Macchie); Gufo (Notte, Saggio); Polpo (Tentacoli, Inchiostro); Delfino (Intelligente, Salti); Tartaruga (Lenta, Guscio); Pavone (Coda, Vanitoso); Scoiattolo (Ghiande, Coda); Lumaca (Bava, Lenta); Zanzara (Estate, Prurito); Volpe (Furba, Rossa)
- **Persone e mestieri** — Astronauta (Casco, Gravità); Barbiere (Forbici, Barba); Pirata (Tesoro, Benda); Notaio (Firma, Atto); Vampiro (Notte, Aglio); Mago (Cilindro, Trucco); Giudice (Tribunale, Martelletto); Bagnino (Spiaggia, Fischietto); Detective (Indizi, Lente); Sarto (Ago, Misure); Clown (Naso, Risate); Idraulico (Tubi, Perdita); Hostess (Volo, Sorriso)
- **Oggetti e mezzi** — Ascensore (Bottoni, Piano); Matita (Gomma, Punta); Specchio (Riflesso, Vanità); Semaforo (Incrocio, Attesa); Sottomarino (Profondità, Periscopio); Cassaforte (Combinazione, Valore); Fisarmonica (Mantice, Balera); Mongolfiera (Cesto, Cielo); Lavatrice (Centrifuga, Calzini); Valigia (Viaggio, Rotelle); Candela (Cera, Stoppino); Bussola (Nord, Ago); Aspirapolvere (Polvere, Rumore)
- **Feste e tempo libero** — Circo (Tendone, Acrobata); Campeggio (Tenda, Falò); Pesca (Amo, Pazienza); Lotteria (Biglietto, Fortuna); Trasloco (Scatoloni, Fatica); Tatuaggio (Pelle, Inchiostro); Laurea (Alloro, Tesi); Settimana bianca (Neve, Skipass); Maratona (Corsa, Traguardo); Esame (Ansia, Voto); Colloquio (Lavoro, Cravatta); Tombola (Numeri, Cartelle); Luna di miele (Viaggio, Sposi)
- **Natura** — Vulcano (Fumo, Isola); Arcobaleno (Colori, Pioggia); Deserto (Cammello, Sete); Grotta (Buio, Stalattiti); Cascata (Acqua, Rumore); Ghiacciaio (Freddo, Montagna); Nebbia (Grigio, Pianura); Terremoto (Scosse, Paura); Tramonto (Arancione, Sera); Oasi (Palme, Deserto); Isola (Mare, Naufrago); Alba (Mattina, Gallo); Quercia (Ghiande, Forte)
- **Italia** — Gondola (Remo, Canale); Ferragosto (Caldo, Gita); Sagra (Paese, Stand); Palio (Siena, Cavalli); Befana (Calza, Scopa); Pinocchio (Naso, Bugie); Trullo (Puglia, Cono); Grappa (Digestivo, Uva); Dolomiti (Montagne, Rosa); Presepe (Natale, Statuine); Fontana di Trevi (Monetina, Roma); Bocce (Pallino, Anziani); Vendemmia (Settembre, Grappoli)
- **Concetti** — Oroscopo (Stelle, Segno); Fortuna (Quadrifoglio, Caso); Amicizia (Fiducia, Insieme); Gelosia (Verde, Coppia); Paura (Buio, Brividi); Noia (Sbadiglio, Domenica); Sorpresa (Regalo, Festa); Segreto (Sussurro, Nessuno); Bugia (Naso, Verità); Fretta (Ritardo, Correre); Vittoria (Coppa, Podio); Coraggio (Leone, Paura)

### Difficile
- **Cibo** — Tartufo (Fiuto, Alba); Caviale (Uova, Lusso); Lievito (Crescere, Attesa); Zafferano (Risotto, Fili); Ostrica (Perla, Limone); Kebab (Spiedo, Notte); Liquirizia (Nera, Radice); Bottarga (Sardegna, Grattugiare); Prezzemolo (Ovunque, Verde); Rosmarino (Arrosto, Aghi); Fonduta (Filare, Montagna); Marmellata (Nonna, Barattolo)
- **Luoghi** — Labirinto (Muri, Uscita); Osservatorio (Cupola, Notte); Catacombe (Sotterraneo, Ossa); Dogana (Confine, Valigia); Archivio (Polvere, Scaffali); Serra (Vetro, Caldo); Monastero (Silenzio, Preghiera); Autogrill (Viaggio, Panino); Anfiteatro (Pietra, Spettacolo); Porto (Navi, Gru); Bunker (Guerra, Cemento); Cantina (Buio, Botti)
- **Animali** — Camaleonte (Colore, Lingua); Ornitorinco (Becco, Strano); Medusa (Trasparente, Bruciore); Bradipo (Lentezza, Ramo); Cicala (Estate, Canto); Lucciola (Luce, Prato); Struzzo (Testa, Sabbia); Riccio (Spine, Palla); Ragno (Tela, Paura); Fenicottero (Rosa, Zampa); Talpa (Buio, Terra); Cuculo (Orologio, Nido); Avvoltoio (Attesa, Cielo)
- **Persone e mestieri** — Ventriloquo (Pupazzo, Voce); Sonnambulo (Notte, Braccia); Equilibrista (Filo, Paura); Archeologo (Pennello, Scavo); Sommelier (Bicchiere, Naso); Spia (Segreto, Occhiali); Eremita (Solitudine, Barba); Mimo (Silenzio, Gesti); Cartomante (Futuro, Carte); Influencer (Telefono, Follower); Speleologo (Corda, Buio); Burattinaio (Fili, Teatro); Gemelli (Uguali, Due)
- **Oggetti e mezzi** — Clessidra (Sabbia, Fine); Metronomo (Ritmo, Oscillare); Telescopio (Lontano, Lente); Magnete (Attrazione, Polo); Origami (Carta, Piega); Ghigliottina (Rivoluzione, Lama); Mosaico (Tessere, Ravenna); Caleidoscopio (Colori, Girare); Boomerang (Ritorno, Australia); Ventaglio (Aria, Mano); Matrioska (Dentro, Legno); Lucchetto (Ponte, Chiave)
- **Feste e tempo libero** — Karaoke (Microfono, Stonato); Scacchi (Re, Strategia); Sciopero (Treni, Protesta); Autostop (Pollice, Strada); Asta (Martelletto, Offerta); Caccia al tesoro (Mappa, Indizi); Trasferta (Tifosi, Pullman); Rimpatriata (Vecchi amici, Cena); Gemellaggio (Città, Scambio); Inaugurazione (Nastro, Forbici); Processo (Giuria, Prove); Cruciverba (Caselle, Definizioni); Escape room (Chiusi, Enigmi)
- **Natura** — Eclissi (Ombra, Allineamento); Eco (Montagna, Ripetere); Miraggio (Deserto, Illusione); Cometa (Coda, Passaggio); Gravità (Mela, Cadere); Marea (Luna, Spiaggia); Aurora boreale (Nord, Verde); Fossile (Pietra, Antico); Valanga (Neve, Silenzio); Muschio (Nord, Presepe); Bonsai (Pazienza, Piccolo); Geyser (Getto, Islanda); Siccità (Crepe, Pioggia)
- **Italia** — Burocrazia (Moduli, Coda); Galateo (Forchetta, Educazione); Superstizione (Gatto, Diciassette); Arlecchino (Colori, Servo); Risorgimento (Garibaldi, Unità); Rinascimento (Firenze, Arte); Pennichella (Divano, Pomeriggio); Bidet (Bagno, Stranieri); Mammone (Casa, Trent'anni); Condono (Casa, Perdono); Raccomandazione (Lavoro, Amico); Calcetto (Amici, Giovedì); Campanilismo (Paese, Rivalità)
- **Concetti** — Nostalgia (Passato, Fotografia); Ipnosi (Pendolo, Sonno); Vertigine (Altezza, Girare); Amnesia (Vuoto, Ricordi); Anagramma (Lettere, Ordine); Fuso orario (Viaggio, Ore); Pettegolezzo (Orecchio, Vicini); Procrastinare (Domani, Scadenza); Sarcasmo (Tono, Contrario); Inflazione (Prezzi, Carrello); Utopia (Perfetto, Isola); Coincidenza (Caso, Stesso); Karma (Ritorno, Azioni)
