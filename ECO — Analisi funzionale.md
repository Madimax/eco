# ECO — Documento di analisi funzionale

Versione 0.1 · 2 dicembre 2026 · Stato: bozza condivisa

---

## 1. Visione del prodotto

**ECO** è un gioco arcade per smartphone, in verticale, giocabile con un dito solo. Il giocatore deve portare un personaggio dal punto A al punto B in una planimetria completamente buia. L'unico modo per vedere è toccare lo schermo: ogni tocco genera un'onda sonar che illumina per pochi istanti pareti, superfici e mostri.

**Pilastri del design**

| Pilastro | Significato concreto |
|---|---|
| Semplice da capire | Un solo gesto principale (tocco), regole spiegabili in 3 livelli di tutorial |
| Profondo da padroneggiare | Il tocco è una decisione: dove vedere, dove andare, dove mandare i mostri |
| Partite brevi | 20–60 secondi per livello |
| Altamente competitivo | Un livello al giorno uguale per tutti, classifica mondiale sul primo tentativo |
| Equo, non frustrante | Comportamenti prevedibili, nessuna casualità durante la partita, ripartenza istantanea |
| Condivisibile | Risultato sintetico e replay facili da postare |

**Piattaforme target:** iOS e Android (smartphone, orientamento verticale).

---

## 2. Glossario

| Termine | Definizione |
|---|---|
| Casella | Unità di misura della griglia di gioco. Tutti i valori di distanza sono in caselle |
| Tocco | Pressione breve sullo schermo: genera un'onda e sposta il personaggio |
| Sasso (esca) | Pressione lunga: genera un'onda ma il personaggio resta fermo |
| Onda | Effetto sonar circolare che parte dal punto toccato e illumina ciò che incontra |
| Zona illuminata | Insieme delle caselle attualmente visibili (onda attiva o luce residua) |
| Lampo iniziale | Breve illuminazione dell'intera mappa all'inizio del livello |
| Par | Numero di tocchi di riferimento per un livello |
| Evento sonoro | Qualunque suono che i mostri possono sentire (tocco, sasso, passo nell'acqua) |
| Primo tentativo | La prima partita giocata da un utente sulla sfida del giorno; l'unica valida per la classifica mondiale |
| Record personale | Il miglior risultato dell'utente sulla sfida del giorno, inclusi i tentativi successivi |

---

## 3. Struttura dell'app

### 3.1 Contenuti
1. **Tutorial**: 3 livelli fissi, obbligatori al primo avvio, sempre rigiocabili dal menu.
2. **Sfida del giorno**: un livello nuovo ogni giorno, identico per tutti i giocatori del mondo.

Non esistono altre modalità nella versione 1.0. Non esiste una modalità di allenamento libero.

### 3.2 Schermate
| Schermata | Contenuto |
|---|---|
| Splash / avvio | Logo, caricamento |
| Tutorial (primo avvio) | Livelli 1–3 in sequenza, con brevi testi guida |
| Home | Pulsante "Sfida del giorno", numero sfida (es. #142), countdown alla prossima, accesso a Tutorial, Classifica, Impostazioni |
| Gioco | Area di gioco a tutto schermo, HUD minimale (tocchi usati, par, tempo) |
| Fine partita | Esito, tocchi, tempo, stelle, posizione in classifica, pulsanti Condividi / Riprova / Home |
| Classifica | Classifica mondiale (primo tentativo), classifica amici, record personale |
| Impostazioni | Audio, vibrazione, lingua, account |

### 3.3 Flusso principale
1. Primo avvio → Tutorial 1 → Tutorial 2 → Tutorial 3 → Home.
2. Home → Sfida del giorno → Lampo iniziale → Partita → Fine partita.
3. Fine partita (primo tentativo) → risultato inviato alla classifica mondiale.
4. Fine partita → Riprova → nuova partita (vale solo per il record personale).

---

## 4. Area di gioco

### 4.1 Visuale
- Vista dall'alto, **fissa**: l'intero livello è contenuto in una schermata.
- Nessuno scorrimento della camera.
- Orientamento verticale obbligatorio.

### 4.2 Griglia
- Dimensione: **9 colonne × 16 righe**.
- La griglia si adatta alla larghezza dello schermo; eventuali margini verticali sono neri.
- Ogni casella contiene uno dei seguenti tipi: pavimento, pietra, metallo, muschio, vetro, acqua.

### 4.3 Elementi sempre visibili
- **Personaggio**: sempre visibile con un leggero alone.
- **Punto B (uscita)**: emette un bagliore leggero e pulsante, sempre visibile. Il giocatore sa dove andare, non come arrivarci.
- Tutto il resto è invisibile salvo quando illuminato.

---

## 5. Input

### 5.1 Gesti
| Gesto | Condizione | Effetto | Conta come tocco |
|---|---|---|---|
| Tocco | Pressione < 0,4 s | Onda dal punto toccato + il personaggio si muove verso quel punto | Sì (1) |
| Pressione lunga (sasso) | Pressione ≥ 0,4 s | Onda dal punto toccato, il personaggio resta fermo (o si ferma, se in movimento) | Sì (1) |
| Tocco durante il movimento | Qualsiasi momento | Il personaggio cambia subito destinazione verso il nuovo punto | Sì (1) |

### 5.2 Regole di input
- L'onda della pressione lunga parte al **rilascio** del dito.
- Durante la pressione lunga, superati 0,4 s, compare un indicatore visivo (anello che si chiude) per confermare che si tratta di un sasso.
- Un tocco su una casella di muro è valido: l'onda parte comunque da lì; la destinazione del personaggio diventa la casella di pavimento più vicina al punto toccato.
- Nessun limite al numero di tocchi, ma ogni tocco peggiora il punteggio.
- Durante il lampo iniziale gli input sono ignorati.

---

## 6. Il personaggio

### 6.1 Parametri
| Parametro | Valore iniziale |
|---|---|
| Velocità | 3 caselle/s |
| Velocità in acqua | 1,5 caselle/s (−50%) |
| Dimensione collisione | Cerchio di raggio 0,3 caselle |

### 6.2 Regola di movimento
Quando il giocatore tocca un punto, il sistema calcola il percorso:

1. **Percorso completamente illuminato**: se esiste un percorso dal personaggio alla destinazione che passa solo per caselle attualmente illuminate, il personaggio lo segue e aggira automaticamente i muri.
2. **Percorso che attraversa il buio**: il personaggio si muove in **linea retta** verso la destinazione e **si ferma** davanti al primo ostacolo.

Il controllo del punto 1 avviene al momento del tocco, usando le caselle illuminate in quell'istante, inclusa l'onda appena generata.

### 6.3 Contatto con i muri
- Toccare un muro **non** causa danni né sconfitta.
- In linea retta, al contatto il personaggio si ferma.
- La "penalità" è solo indiretta: il tocco è stato sprecato.

---

## 7. L'onda sonar

### 7.1 Parametri
| Parametro | Valore iniziale |
|---|---|
| Velocità di espansione | 6 caselle/s |
| Raggio massimo (tocco vicino, ≤ 3 caselle dal personaggio) | 3,8 caselle |
| Raggio massimo (tocco lontano, ≥ 8 caselle dal personaggio) | 1,5 caselle |
| Raggio tra 3 e 8 caselle di distanza | Interpolazione lineare tra 3,8 e 1,5 |
| Luce piena dopo il passaggio dell'onda | 1 s |
| Dissolvenza | 2 s |

### 7.2 Regole di illuminazione
- Una casella viene illuminata quando il fronte dell'onda la raggiunge **e** esiste linea di vista tra il punto d'origine e la casella.
- I muri bloccano la linea di vista ma vengono illuminati essi stessi (si vede la parete, non cosa c'è dietro).
- Il vetro non blocca la linea di vista.
- Il muschio blocca la linea di vista e resta quasi invisibile.

### 7.3 Costo del tocco lontano
Il raggio ridotto per i tocchi lontani è la meccanica che rende il tocco "studiato": vedere lontano costa visibilità.

---

## 8. Superfici

| Superficie | Calpestabile | Linea di vista | Risposta al sonar | Effetto di gioco |
|---|---|---|---|---|
| Pavimento | Sì | Libera | Si illumina debolmente | Spazio percorribile |
| Pietra | No | Bloccata | Standard: 1 s piena + 2 s dissolvenza | Muro base |
| Metallo | No | Bloccata | Resta visibile 5 s; **riflette** l'onda | Punto di riferimento; permette di vedere dietro gli angoli |
| Muschio | No | Bloccata | Assorbe: si vede solo per un istante (circa 0,3 s) e l'onda si ferma | Crea zone d'ombra |
| Vetro | No | Libera | Visibile al 40%; l'onda lo attraversa | Si vede oltre ma non si passa |
| Acqua | Sì | Libera | Riflessi leggeri | Rallenta del 50% e genera eventi sonori |

### 8.1 Riflessione sul metallo
Quando l'onda colpisce una superficie di metallo, genera un'**eco secondaria** di raggio 1,5 caselle a partire dal punto colpito, con le stesse regole di linea di vista. Ogni onda può generare al massimo una eco per superficie metallica contigua, per evitare reazioni a catena.

### 8.2 Passi nell'acqua
Mentre il personaggio cammina nell'acqua, genera un evento sonoro nella sua posizione ogni 0,5 s, con intensità ridotta: i mostri lo sentono solo entro **metà** del loro raggio d'udito.

---

## 9. I mostri

### 9.1 Regole comuni
- Sono **ciechi**: reagiscono solo agli eventi sonori.
- Sono **invisibili** finché un'onda non li raggiunge. Quando vengono illuminati, appare la loro sagoma **nella posizione in cui erano in quel momento**, e svanisce in 1,5 s. La sagoma non segue il mostro: il giocatore vede dove era, non dove è.
- Velocità: **3 caselle/s**, uguale al personaggio.
- Si muovono sulla griglia evitando i muri (conoscono la mappa).
- **Contatto con il personaggio = sconfitta immediata.**
- Comportamento **deterministico**: a parità di input, i mostri fanno sempre la stessa cosa.

### 9.2 Ciclo di reazione
1. **Riposo / pattuglia**: comportamento base del tipo.
2. **Allerta**: un evento sonoro avviene entro il raggio d'udito → il mostro va verso il punto d'origine del suono (non verso il personaggio).
3. **Ascolto**: arrivato sul punto, resta fermo 2 s.
4. **Ritorno**: torna alla posizione o al percorso di partenza a 1,5 caselle/s.
5. Un nuovo evento sonoro entro il raggio d'udito interrompe qualsiasi fase e riparte dal punto 2.
6. **Movimento massimo per suono**: a ogni evento sonoro (tocco, sasso, passo nell'acqua) il mostro può percorrere al massimo **3 caselle** verso il suono; poi si ferma e ascolta lì. Ogni nuovo suono azzera il conteggio. Il ritorno alla posizione di riposo non è limitato.

### 9.3 Tipi (prima versione)
| Tipo | Riposo | Raggio d'udito | Particolarità |
|---|---|---|---|
| Sentinella | Ferma in una casella | 3 caselle | Insegna a non toccare vicino a lei |
| Vagabondo | Va avanti e indietro su un percorso rettilineo (±3 caselle dal centro) | 2 caselle | Il percorso non è disegnato: al buio lascia solo "passi" (piccoli anelli rossi) ogni 0,6 s, e il giocatore ne deduce il percorso osservandoli |
| Cacciatore | Fermo | 3,5 caselle | Non torna indietro: resta nell'ultimo punto in cui ha sentito un suono, sempre entro il movimento massimo per suono. È l'esca per eccellenza |

### 9.4 Note di bilanciamento
- Con velocità uguali, un mostro non raggiunge mai il personaggio da dietro: il pericolo nasce dagli incroci di traiettoria.
- I mostri sono un'area di design aperta: tipi, velocità e raggi potranno cambiare dopo i test.

---

## 10. Lampo iniziale

- All'inizio di ogni livello l'intera mappa (muri, superfici, uscita) si illumina, poi si spegne in dissolvenza.
- I mostri **non** sono mostrati durante il lampo.
- Durata in base al giorno della settimana:

| Giorno | Durata |
|---|---|
| Lunedì | 1,5 s |
| Martedì | 1,3 s |
| Mercoledì | 1,2 s |
| Giovedì | 1,0 s |
| Venerdì | 0,9 s |
| Sabato | 0,7 s |
| Domenica | 0,5 s |
| Tutorial | 2,0 s |

- Il timer della partita parte alla fine del lampo.

---

## 11. Vittoria, sconfitta e limiti

| Evento | Condizione | Esito |
|---|---|---|
| Vittoria | Il personaggio raggiunge la casella B | Fine partita, livello completato |
| Sconfitta | Contatto con un mostro | Fine partita immediata |
| Tempo scaduto | 60 s senza arrivare a B | Fine partita, considerata sconfitta |

- La ripartenza dopo una sconfitta deve avvenire in **meno di 0,5 s**.
- Non esistono vite multiple.

---

## 12. Punteggio

### 12.1 Ordine di classifica
1. Livello completato prima di livello non completato.
2. Tra i completati: **meno tocchi** (tocchi, sassi e cambi di direzione valgono 1 ciascuno).
3. A parità di tocchi: **tempo minore** (centesimi di secondo).
4. Tra i non completati: **percentuale di percorso**, calcolata come
   `1 − (distanza minima da B al momento della sconfitta / distanza minima da A a B)`, misurata lungo il percorso più breve sulla griglia.

### 12.2 Par e stelle
- Il par di ogni livello è definito in fase di design (vedi sezione 16).
- Stelle: 1 = completato, 2 = completato a par, 3 = completato sotto par.

---

## 13. Sfida del giorno

### 13.1 Calendario
- Nuovo livello ogni giorno alle **00:00 UTC** (01:00 ora italiana, 02:00 con l'ora legale).
- Numerazione progressiva (ECO #1, #2, …).

### 13.2 Difficoltà settimanale
| Giorno | Difficoltà indicativa |
|---|---|
| Lunedì | Facile: pochi muri, al massimo 1 mostro, pochi materiali |
| Martedì–Giovedì | Media: materiali misti, 1–2 mostri |
| Venerdì–Sabato | Alta: mappe articolate, 2–3 mostri |
| Domenica | Molto alta: mappa complessa, più mostri, lampo di 0,5 s |

### 13.3 Primo tentativo e record personale
- Solo il **primo tentativo** di ogni utente entra nella **classifica mondiale**.
- Un tentativo è considerato iniziato al termine del lampo iniziale. Uscire dall'app o chiudere la partita dopo quel momento conta come tentativo concluso (con il risultato raggiunto fino a lì).
- Dopo il primo tentativo l'utente può rigiocare senza limiti. Il miglior risultato è salvato come **record personale**, visibile all'utente e agli amici, non nella classifica mondiale.

### 13.4 Protezione dalla sorpresa
- I replay degli altri giocatori sono visibili solo dopo aver completato il proprio primo tentativo.
- Il livello è identico e sincronizzato per tutto il mondo.

### 13.5 Anti-cheat (requisiti minimi)
- Il risultato è validato lato server con il replay degli input (posizioni e istanti dei tocchi), che viene ri-simulato in modo deterministico.
- Un account per dispositivo per la classifica mondiale.

---

## 14. Tutorial

| Livello | Obiettivo didattico | Contenuto |
|---|---|---|
| 1 — Il buio | Tocco, onda, movimento, muri | Mappa semplice in pietra. Mostra la differenza tra tocco vicino (raggio grande) e lontano (raggio piccolo), e la regola "dove vedi ti muovi bene" |
| 2 — Le superfici | Metallo, muschio, vetro, acqua | Una stanza per ciascuna superficie, nell'ordine indicato |
| 3 — I mostri | Sentinella, sasso, cambio di direzione | Una sentinella da evitare, poi una da distrarre con il sasso, infine un passaggio che richiede il cambio di direzione |

- Testi guida brevi (massimo una riga) mostrati al momento giusto.
- Nel tutorial non esiste classifica; si può ripetere ogni livello senza limiti.

---

## 15. Feedback al giocatore

| Feedback | Regola |
|---|---|
| Vibrazione leggera | Quando un'onda illumina un mostro entro 3 caselle dal personaggio |
| Audio stereo | I mostri entro 4 caselle emettono un respiro o un passo, posizionato a destra o a sinistra |
| Bordo di pericolo | Il bordo dello schermo pulsa di rosso quando un mostro è entro 2 caselle |
| Suono del tocco | Ogni onda ha un "ping" sonoro; il sasso ha un suono diverso |
| Vittoria | Animazione e suono dedicati, rivelazione completa della mappa |
| Sconfitta | Breve flash rosso, rivelazione della mappa e dei mostri |

Alla fine di ogni partita la mappa completa viene rivelata, insieme al percorso fatto e ai punti toccati: serve a capire l'errore e a voler riprovare.

---

## 16. Progettazione dei livelli (requisiti)

- Ogni livello è descritto da un file dati: griglia 9×16, posizioni A e B, mostri con tipo, posizione e percorso, par.
- Ogni livello deve essere **risolvibile**: va verificato con uno strumento interno (solver o test manuale) prima della pubblicazione.
- Il par è il numero di tocchi della miglior soluzione trovata dal team, eventualmente aumentato di 1–2 nei giorni facili.
- Pianificazione: almeno 30 livelli pronti prima del lancio.

---

## 17. Condivisione

- Testo standard: `ECO #142 · 7 tocchi (par 8) · 23,4s · Top 4%`.
- Per i non completati: `ECO #142 · 75% del percorso`.
- Opzione per esportare il replay come breve video verticale (versione successiva).
- Link diretto alla sfida del giorno.

---

## 18. Parametri configurabili (riepilogo)

Tutti i parametri devono essere configurabili lato server, per bilanciare senza aggiornare l'app.

| Parametro | Valore iniziale |
|---|---|
| Griglia | 9 × 16 |
| Velocità personaggio | 3 caselle/s |
| Moltiplicatore acqua | 0,5 |
| Soglia pressione lunga | 0,4 s |
| Espansione onda | 6 caselle/s |
| Raggio onda vicino / lontano | 3,8 / 1,5 caselle |
| Distanza "vicino" / "lontano" | 3 / 8 caselle |
| Luce piena / dissolvenza | 1 s / 2 s |
| Persistenza metallo | 5 s |
| Raggio eco metallo | 1,5 caselle |
| Velocità mostri | 3 caselle/s |
| Velocità ritorno mostri | 1,5 caselle/s |
| Ascolto mostri | 2 s |
| Udito sentinella / vagabondo / cacciatore | 3 / 2 / 3,5 caselle |
| Movimento max mostri per suono | 3 caselle |
| Visibilità muschio | 0,3 s in totale (0,075 s piena + 0,225 s dissolvenza) |
| Intervallo passi vagabondo | 0,6 s |
| Intervallo passi nell'acqua | 0,5 s |
| Durata sagoma mostro | 1,5 s |
| Tempo massimo livello | 60 s |
| Lampo iniziale | da 1,5 s a 0,5 s |

---

## 19. Requisiti non funzionali

- **Prestazioni**: 60 fps costanti su smartphone di fascia media.
- **Determinismo**: simulazione a passo fisso, identica su tutti i dispositivi (necessaria per replay e anti-cheat).
- **Latenza input**: onda visibile entro 50 ms dal tocco.
- **Offline**: il tutorial funziona offline; la sfida del giorno richiede la connessione per scaricare il livello e inviare il risultato.
- **Accessibilità**: opzione di contrasto elevato per le superfici; vibrazione disattivabile.
- **Localizzazione**: italiano e inglese al lancio.

---

## 20. Fuori ambito per la versione 1.0

- **Modalità Folla**: il giocatore vede le onde dei fantasmi di altri giocatori. La loro luce aiuta, il loro rumore attira i mostri.
- Modalità Abisso infinito a scorrimento.
- Nuovi tipi di mostro (per esempio Eco, che ripete l'ultimo tocco).
- Personalizzazioni estetiche e monetizzazione.

---

## 21. Questioni aperte

1. Comportamento definitivo dei mostri (tipi, velocità, raggi) dopo i test del prototipo.
2. Il suono deve essere bloccato dai muri o dal muschio, oppure si propaga liberamente come in questa versione?
3. Quando il personaggio va in linea retta nel buio e incontra un muro, deve fermarsi (versione attuale) o scivolare lungo la parete?
4. Calcolo esatto del par: solo manuale o assistito da un solver automatico?
5. Stile grafico e sonoro definitivo.
6. Modello di monetizzazione (pubblicità, abbonamento, estetica).
