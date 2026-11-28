# Modulo analisi per fattori — la modalità caso

Versione 1.1 del 12 novembre 2026 (sostituisce la 1.0). Fa parte della skill `ricerca-giurisprudenziale-ht` dell'Avv. Giuseppe Girlando (Catania) e si legge solo quando la modalità caso è stata confermata in Fase 0.

**Origine.** Per questo modulo è stata utilizzata, e revisionata, la skill `panucci-ricerca-sentenze` dell'Avv. Giovanna Panucci (novembre 2026, licenza MIT). Ne sono ripresi il metodo dei fattori, il peso a quattro gradi, la seconda lettura, la verifica meccanica dei passaggi, la prova di resistenza e le regole di scrittura. Sono stati cambiati: le fonti (BuddaLaw e Simpliciter con le altre fonti della skill, al posto di Garante, EDPB e scaricamento diretto dai siti), l'acquisizione dei testi, il controllo di attualità dei precedenti, il controllo delle norme, i fattori decisivi, il campione della seconda lettura, il salvataggio dei file e il report. Lo script `scripts/sentenze.py` deriva da quello della skill originale: la nota di licenza è in `scripts/LICENSE-panucci.txt` e va conservata.

**Novità della 1.1.** Prova d'ambiente all'avvio; fattori provvisori e arresto prima dell'acquisizione dei testi; PDF ufficiale per la Cassazione al posto della trascrizione, quando la cartella dei download è raggiungibile; avviso di testo senza dispositivo; seconda lettura ridotta in chat; matrice che distingue peso pieno, obiter e pronunce superate; caporali riservate ai passaggi delle pronunce; `memo` che non si blocca su marcature, norme e dottrina e avvisa sulle attribuzioni; posizione dei paragrafi corretta.

## 1. A che cosa serve e quando si propone

La modalità caso risponde a una domanda diversa da quella ordinaria della skill. Non chiede «come decide la giurisprudenza su X», ma «quali circostanze di fatto hanno deciso l'esito nei precedenti, e dove si colloca il caso del cliente». Per questo le pronunce si schedano su fattori di fatto fissati prima della lettura e si confrontano in una matrice.

**Si propone** in Fase 0 quando ricorrono entrambe le condizioni:
1. ci sono fatti concreti di una causa (nel messaggio, nei documenti caricati o in `input/` del fascicolo): parti, condotte, circostanze, non solo una questione astratta;
2. l'obiettivo è sostenere o valutare una tesi su quei fatti: fattispecie analoghe, distinguere precedenti, prevedere l'esito.

**Non si propone** per una questione di diritto pura (rito, termini, rapporto tra norme, interpretazione di una disposizione), dove le pronunce si dividono per interpretazione e non per circostanze, né per un primo inquadramento. Nel dubbio si propone: l'utente risponde sì o no nella stessa domanda di Fase 0, senza un giro di domande in più.

## 2. Ambiente

**Modalità completa — Cowork con cartella su disco.** Da 8 a 12 pronunce lette integralmente, schede prodotte da subagenti in parallelo, file che restano tra una sessione e l'altra.

**Modalità ridotta — chat.** Al massimo 6 pronunce, schede fatte in sequenza nella conversazione principale, seconda lettura ridotta (§8), cartella di lavoro in `/home/claude/ricerca/`, file intermedi persi a fine conversazione (si conservano solo il report e, se l'utente lo chiede, la matrice, copiati in `/mnt/user-data/outputs/`). Va detto all'utente all'avvio.

**Prova d'ambiente (Cowork, una volta per ricerca, prima dell'acquisizione).** Non dare per scontato ciò che l'ambiente consente: provalo e scrivi l'esito in `caso.md`, alla voce «strumenti».
1. *Cartella dei PDF della Cassazione.* Dopo il primo `cassazione_scarica_pdf` (§6) controlla dalla shell se il file è in `~/Documents/SentenzeCassazione`. Se c'è, vale la via del PDF per tutte le pronunce di Cassazione; se non c'è o la cartella non è raggiungibile, vale la trascrizione per tutte, senza riprovare.
2. *Subagenti e connettori.* Lancia un solo subagente con il compito di dire se vede lo strumento `get_judgement` di BuddaLaw e, se sì, di recuperare una pronuncia dell'elenco. Se lo vede, l'acquisizione da connettore si affida ai subagenti; se no, la fa l'orchestratore.
3. Se lo strumento Agent manca, si lavora come in chat, con i limiti di numero della modalità ridotta, e lo si dichiara nel report.

Lo script si esegue, non si legge: `python3 "<cartella della skill>/scripts/sentenze.py" <comando> "<cartella della ricerca>"`. Richiede Python 3; per i PDF usa `pdftotext` se presente (su Mac, in mancanza, PDFKit); per le scansioni, se installati, `tesseract` e `pdftoppm`.

## 3. La cartella della ricerca

In un fascicolo: `ricerca/[tema]_AAAA-MM-GG/`. Senza fascicolo: chiedi dove, oppure usa la cartella della modalità ridotta. Se la cartella esiste già, si aggiunge `_v2`, `_v3`: mai lavorare sopra una ricerca precedente. Dentro la cartella i file intermedi si possono riscrivere.

```
caso.md            fatti anonimi, tesi, periodo, fonti, strumenti, registro delle interrogazioni
fattori.json       tesi, fattori con i valori ammessi, valori del caso
candidati.csv      pronunce trovate, con fonte e scelta (leggi / riserva / scarta)
acquisiti/         testi salvati dai connettori, prima dell'importazione
fonti/<id>.txt|pdf|html   documenti importati
testi/<id>.txt     testo integrale ricavato dallo script
registro.json      fonte, metodo, impronta sha256, pagine, stato di ogni testo
analisi/<id>.json  scheda di ogni pronuncia
scarti/<id>.txt    motivo per cui una pronuncia aperta non è pertinente
seconda_lettura.txt / seconda_lettura.md
verifiche.txt / verifiche.json
matrice.md
prova_di_resistenza.md
```

Il report non sta in questa cartella: è `ricerca-[tema]_AAAA-MM-GG.md` in `ricerca/`, come nella modalità ordinaria.

## 4. Fase 0 — caso e fattori

**`caso.md`**, in poche righe:
- **fatti** del cliente, anonimi: niente nomi né dati identificativi;
- **tesi**, cioè che cosa si vuole sostenere o valutare, in una frase;
- **periodo** della ricerca;
- **fonti** previste e **strumenti** trovati nell'inventario;
- **quante pronunce** leggere integralmente.

**`fattori.json`**: da 3 a 7 fatti o circostanze che, secondo l'ipotesi di partenza, cambiano l'esito, ciascuno con pochi valori chiusi. Si indicano come `"decisivo": true` quelli che l'utente considera determinanti, al massimo due o tre. Esempio di struttura (contenuto puramente illustrativo):

```json
{
 "tesi": "La struttura risponde per violazione dell'obbligo informativo quando il consenso è stato raccolto su modulo generico",
 "fattori": [
  {"nome": "forma_consenso", "domanda": "In che forma è stato raccolto il consenso?", "valori": ["scritto specifico", "scritto generico", "orale", "assente"], "decisivo": true},
  {"nome": "prova_testi", "domanda": "Il consenso è stato provato con testimoni?", "valori": ["sì", "no"]},
  {"nome": "urgenza", "domanda": "L'intervento era urgente?", "valori": ["sì", "no"]}
 ],
 "caso": {"forma_consenso": "scritto generico", "prova_testi": "no", "urgenza": "no"}
}
```

- `nome`: minuscole, cifre e trattino basso.
- `caso`: i valori nel caso del cliente; un fattore ignoto si omette, e la sua assenza si segnala tra i dati da chiedere.
- I fattori sono **provvisori** fino all'arresto che precede l'acquisizione dei testi (§5): lì si rivedono alla luce delle massime e dei risultati, e l'utente li conferma. Dopo restano fermi: fissarli prima della lettura integrale è ciò che impedisce di adattarli alle pronunce trovate. Al checkpoint si possono ancora correggere, ma è un rimedio costoso: le schede già scritte si rileggono per il fattore cambiato, e il report lo dichiara.

I fattori li propone la skill dai fatti; l'utente li conferma o li corregge nella domanda di Fase 0. Se l'utente non ha fornito un fatto necessario a fissare un valore del caso, lo si chiede: non si assume.

## 5. Fasi 1 e 2 — che cosa cambia nella ricerca

Fonti, ordine e regole restano quelli della skill (ricerca doppia BuddaLaw + Simpliciter, SentenzeWeb, connettori istituzionali, fonti via Chrome con le loro skill). Si aggiungono:

- **tesi contraria**: per ogni banca dati almeno un'interrogazione costruita sulla tesi opposta;
- **vertice**: almeno un'interrogazione mirata a Sezioni Unite, Consulta o Adunanza plenaria, se la materia le conosce;
- **registro**: ogni interrogazione si annota in `caso.md` (testo, banca dati, risultati, scelti);
- **`candidati.csv`**, colonne `id,fonte,autorita,tipo,data,numero,titolo,url_pagina,url_documento,formato,scelta,nota`:
  - `id`: minuscole, cifre e trattino, leggibile (es. `cass-civ-3-12345-2024`, `trib-catania-1234-2023`); per la BDM lo assegna lo script;
  - `fonte`: `buddalaw`, `simpliciter`, `entrambe`, `sentenzeweb`, `corte-costituzionale`, `giustizia-amministrativa`, `cgue`, `bdm`, `imprese`, `utente`;
  - `scelta`: `leggi`, `riserva`, `scarta`; `nota`: perché.

**Selezione.** Si scelgono le pronunce da leggere per varietà, non solo per autorevolezza: esiti diversi, valori dei fattori diversi, comprese le contrarie. Le pronunce di vertice pertinenti si leggono sempre. Si tengono 2-3 riserve. Le divergenze tra BuddaLaw e Simpliciter si annotano in `nota` e finiscono nel report come nella modalità ordinaria.

**Arresto prima dell'acquisizione.** Chiuse le Fasi 1 e 2 e compilato `candidati.csv`, prima di acquisire qualunque testo integrale ci si ferma e si presenta all'utente:

> Candidati trovati: N (X BuddaLaw, Y Simpliciter, Z entrambe, W altre fonti). Propongo di leggere integralmente: [id — autorità, data, numero — perché: favorevole / contraria / vertice / valore del fattore]. Riserve: […].
> Fattori, rivisti dopo le massime: [nome: valori] — decisivi: […]. Cambiati rispetto alla Fase 0: [quali e perché / nessuno].
> Confermi elenco e fattori, o correggi? Da qui i fattori restano fermi.

È l'ultimo punto in cui correggere costa poco: tutto ciò che segue (acquisizione, schede, seconda lettura) è la parte lunga del lavoro. Dopo la conferma si aggiorna `fattori.json`.

## 6. Acquisizione dei testi integrali

Entra in matrice solo una pronuncia di cui si ha il testo integrale. Una pronuncia nota solo in massima o per estratto resta fuori dalla matrice; può comparire nel report marcata «solo massima», come nella modalità ordinaria, e il checkpoint deve dire se tra quelle escluse ci sono pronunce di vertice.

**Cassazione: PDF ufficiale, se la cartella è raggiungibile.** Per ogni pronuncia di Cassazione da leggere, anche se trovata su BuddaLaw o Simpliciter:
1. chiama `cassazione_scarica_pdf` con numero, anno e **sempre** `archivio` `civile` o `penale` (con `tutti`, se il numero è comune ai due archivi, lo strumento restituisce il primo); basta il primo blocco di testo, quanto serve a controllare che estremi e oggetto siano quelli attesi: i blocchi successivi non si chiedono, perché il testo lo ricava lo script dal PDF;
2. individua dalla shell il file appena salvato in `~/Documents/SentenzeCassazione` e importalo: `sentenze.py importa "<cartella>" <id> "<percorso del PDF>" --fonte sentenzeweb`; in `candidati.csv` la colonna `fonte` resta quella in cui la pronuncia è stata trovata se lo indichi in `--nota` (es. «trovata su buddalaw; testo dal PDF SentenzeWeb»).

Così il testo non passa dal modello: è quello della fonte, e la posizione dei passaggi è la pagina del PDF. Se la prova d'ambiente (§2) dice che la cartella non è raggiungibile, o in chat, si procede come per gli altri testi da connettore, con `cassazione_testo_completo`.

**Testi da connettore** (BuddaLaw `get_judgement`, Simpliciter `fetch_legal_source`, SentenzeWeb `cassazione_testo_completo` quando il PDF non è utilizzabile, connettori di Corte costituzionale, giustizia amministrativa, EUR-Lex):
1. salva il testo **esattamente come restituito** in `acquisiti/<id>.txt`: nessun riassunto, nessuna correzione, nessuna riformattazione; per SentenzeWeb concatena tutti i blocchi da 30.000 caratteri, nell'ordine;
2. se lo strumento restituisce solo un estratto, una massima o un testo troncato, non è testo integrale: non importarlo e annotalo in `candidati.csv`. BuddaLaw avverte che `get_judgement` può troncare i provvedimenti molto lunghi: un testo che non arriva al dispositivo va trattato come troncato e cercato su un'altra fonte (per la Cassazione, il PDF);
3. importa: `sentenze.py importa "<cartella>" <id> "<cartella>/acquisiti/<id>.txt" --fonte <fonte>`.

Il testo da connettore passa attraverso il modello prima di arrivare nel file. La verifica dei passaggi garantisce che le citazioni corrispondano al file salvato, non alla fonte originale: per questo il report lo dichiara nei limiti, e la «Citazione per atto» di una pronuncia decisiva va confrontata con la fonte prima del deposito. In Cowork, se i subagenti dispongono dei connettori, l'acquisizione si affida a loro (una o due pronunce ciascuno) per non caricare il contesto principale con testi lunghi.

**Banca Dati di Merito.** Si usa secondo la regola della skill (Fase 2, punto 7) e con la skill `ricerca-banca-dati-merito`, che ne governa ricerca e scaricamento: autorizzazione prima di ogni download, file in una sottocartella `bdm/` della ricerca, nomi originali non modificati. Poiché l'esito del download non è verificabile dall'estensione, si chiede all'utente di confermare che i file sono nella cartella. Poi: `sentenze.py importa-bdp "<cartella>" "<cartella>/bdm"`.

**Sezioni specializzate impresa.** Con la skill `ricerca-giurisprudenza-imprese`; il PDF scaricato con l'autorizzazione dell'utente si importa con `importa ... --fonte imprese`.

**Il Caso.it e OneLegale.** Solo piste. Una pronuncia trovata lì va ritrovata su una fonte acquisibile; altrimenti resta fuori dalla matrice, marcata secondo la skill.

**Materiali dell'utente.** Si importano con `--fonte utente`.

Poi: `sentenze.py testi "<cartella>"`. Lo script segnala i testi in cui non trova il dispositivo (P.Q.M., «per questi motivi»): è l'indizio di un testo troncato, da confrontare con la fonte; se la pronuncia è davvero priva di quella formula lo si annota in `lacune`, altrimenti il testo si riacquisisce o la pronuncia esce dalla matrice. Le scansioni vengono lette con OCR se disponibile; il testo OCR è segnalato in `registro.json` e i suoi passaggi vanno controllati a vista. Una pronuncia senza testo leggibile non si scheda e finisce nei limiti.

## 7. Schedatura (sostituisce la Fase 3 della skill)

In Cowork le schede le fanno subagenti Sonnet (strumento Agent, `general-purpose`, modello sonnet), al massimo 4 pronunce ciascuno, lanciati tutti nello stesso turno. A ciascuno si passano: il percorso di questo file con l'indicazione di leggere solo il §7, la cartella, gli id, il percorso di `fattori.json`. Lavorano solo su file locali e senza ricerche. In chat la schedatura si fa in sequenza nella conversazione principale. Se lo strumento Agent manca, lo si dichiara nel report.

**Prima domanda: è pertinente?** Se la pronuncia non affronta nella motivazione la questione della tesi, non si scrive la scheda ma `scarti/<id>.txt` con una riga sul motivo. `candidati.csv` lo aggiorna l'orchestratore, non il subagente.

**La scheda `analisi/<id>.json`:**

```json
{
 "id": "cass-civ-3-12345-2024",
 "estremi": {"autorita": "Corte di cassazione", "organo": "Sezione terza civile", "tipo": "ordinanza", "data": "2024-05-10", "numero": "n. 12345/2024", "parti": "oscurate"},
 "domanda_affrontata": "…",
 "risposta": "…",
 "peso": "regge la decisione",
 "esito": "favorevole alla tesi",
 "fattori": {"forma_consenso": "scritto generico", "prova_testi": "non risulta", "urgenza": "no"},
 "passaggi": [
  {"testo": "…", "serve_a": "risposta"},
  {"testo": "…", "serve_a": "esito"},
  {"testo": "…", "serve_a": "fattore:forma_consenso"}
 ],
 "conseguenze": [],
 "norme": [],
 "precedenti": [],
 "lacune": []
}
```

Regole:
- **estremi**: tutti e sei i campi; ciò che il testo non dice è «non risulta». Data in forma AAAA-MM-GG. Le parti come nel testo, «oscurate» se lo sono; mai tentare di identificare persone oscurate.
- **domanda_affrontata** (max 30 parole) e **risposta** (max 50 parole): la risposta che dà la pronuncia, non un'opinione.
- **peso**, valutato capo per capo:
  - `regge la decisione`: senza la questione l'esito di almeno un capo cambierebbe;
  - `uno dei motivi`: pesa insieme ad altri motivi autonomi;
  - `detto di passaggio`: affermato ma non necessario (obiter);
  - `solo citato`.
- **esito**, rispetto alla tesi del caso: `favorevole alla tesi`, `contrario alla tesi`, `misto` (in parte sì e in parte no, per esempio per un capo o un fattore), `neutro`.
- **fattori**: tutti quelli di `fattori.json`, con un valore ammesso o «non risulta». Non si deduce: senza una frase della pronuncia che lo dica, è «non risulta». Un valore ricavato da calcoli propri (date, importi) non vale.
- **passaggi**: da 3 a 10, ciascuno copiato **parola per parola** da `testi/<id>.txt`, massimo 40 parole, tratto continuo senza omissioni «[…]», refusi compresi. `serve_a`:
  - `risposta`: almeno uno, obbligatorio;
  - `esito`: obbligatorio se il peso è «regge la decisione» o «uno dei motivi» (dispositivo o passaggio decisorio);
  - `fattore:<nome>`: obbligatorio per ogni fattore con un valore diverso da «non risulta».

  Non si scrivono pagine o paragrafi: li calcola lo script.
- **conseguenze**: misure, condanne, quantificazioni legate alla questione; una condanna unica per più capi non si attribuisce per intero alla questione.
- **norme** e **precedenti**: come citati nella pronuncia, senza integrazioni.
- **lacune**: dubbi, testo incompleto, refusi nelle date, OCR, estratto anziché integrale.
- **attualita** (campo facoltativo, lo compila l'orchestratore in Fase 4): vedi §9.

Prima di chiudere ogni scheda si rileggono i passaggi nel file di testo. Il subagente risponde in massimo 120 parole: id schedati, id scartati con il motivo, dubbi.

## 8. Seconda lettura, verifica e matrice

1. `sentenze.py campione "<cartella>"`: lo script sceglie tutte le schede con peso «regge la decisione», tutte le contrarie o miste, tutte le favorevoli con peso «uno dei motivi», quelle con lacune e almeno il 30% delle restanti. Su poche pronunce scelte per pertinenza è quasi sempre l'intero insieme: va bene in Cowork, dove rilegge un subagente diverso. **In chat** si usa `campione "<cartella>" --ridotta`, che sceglie solo le contrarie o miste, le schede con peso «detto di passaggio» o «solo citato» e quelle con lacune: lo stesso modello che rilegge tutto nello stesso contesto costa il doppio e controlla poco, mentre su queste schede un errore cambia il risultato. Il report dichiara che la seconda lettura è stata ridotta.
2. **Seconda lettura** (in Cowork un subagente Sonnet diverso da chi ha schedato; in chat la fai tu, rileggendo il testo integrale e non la scheda). Per ogni id di `seconda_lettura.txt` controlla sul testo integrale:
   - peso **sopravvalutato** (indicato come «regge» ma la decisione si regge su altro) e **sottovalutato** (indicato come passaggio o citazione ma regge almeno un capo): il secondo errore è il più costoso, perché fa sparire un precedente utile;
   - esito rispetto alla tesi;
   - fattori: ogni valore deve risultare dal testo; «non risulta» solo se il testo tace;
   - conseguenze attribuite solo se dipendono dalla questione.

   Corregge solo `peso`, `esito`, `fattori`, `conseguenze`, annotando in `lacune` «seconda lettura: <campo> <prima> -> <dopo>»; se corregge un fattore aggiunge il passaggio che lo regge. Scrive `seconda_lettura.md` con una tabella id / campo / prima / dopo / perché (il perché con una frase breve copiata dal testo), comprese le schede confermate.
3. `sentenze.py verifica "<cartella>"`: ogni passaggio va ritrovato nel testo integrale e ogni fattore deve poggiare su un passaggio. Per un passaggio assente lo script propone il tratto più simile: è un suggerimento da controllare sul testo, non una correzione automatica. Finché `verifiche.txt` non dice «in regola» si corregge. Un passaggio assente non è falso: va ritrovato o tolto.
4. `sentenze.py matrice "<cartella>"`. `matrice.md` contiene fattori per pronuncia (con i decisivi marcati e l'attualità), esiti per ciascun valore dei fattori (per ogni esito il totale e, tra parentesi quadre, quante pronunce sono a peso pieno e non superate; `*` segna «detto di passaggio» o «solo citato», `†` l'attualità «superata»), vicinanza al caso ordinata prima sui fattori decisivi uguali, passaggi verificati con pagina, paragrafo o dispositivo. Non si riscrive a mano.

## 9. Fase 4 — attualità dei precedenti

Il controllo di vigenza delle norme resta quello della skill. In più, per ogni pronuncia di legittimità con peso «regge la decisione» o «uno dei motivi», favorevole o contraria:
- si cercano su BuddaLaw e Simpliciter pronunce successive sulla stessa questione, e in particolare Sezioni Unite;
- se la norma applicata è cambiata dopo la pronuncia, lo si collega al controllo di vigenza;
- se serve stabilire conformi, difformi o Rv., si usano le modalità di `verifica-citazioni-giurisprudenza` per la sola parte «attualità», o `ricerca-italgiure` se la sessione è aperta.

L'esito si scrive nel campo `attualita` della scheda in una frase che comincia con una di queste formule: «non superata: …», «superata da …», «da verificare: …» (lo script riconosce la pronuncia superata dalla parola iniziale). Poi si rilancia `matrice`.

## 10. Checkpoint in modalità caso

> Lette integralmente N pronunce (X da BuddaLaw, Y da Simpliciter, Z da entrambe, W da altre fonti); escluse per mancanza del testo integrale: […], di cui di vertice: […]. Fattore che più si accompagna a esiti diversi: […]. Precedenti più vicini al caso: […]. Contrari: […], distinguibili per […] / non distinguibili. Passaggi verificati X/Y. Correzioni della seconda lettura: […].
> Vuoi correggere i fattori, aggiungere pronunce o fonti, o indirizzare la dottrina?

## 11. Report in modalità caso

Il report segue lo schema della Fase 6 della skill. La sezione «Giurisprudenza» è sostituita da queste sezioni, nell'ordine:

1. **Che cosa decide l'esito**: i fattori che, nelle pronunce lette, si accompagnano a esiti diversi, con gli id, commentando «Ogni valore dei fattori» della matrice. Si ragiona sul numero tra parentesi quadre (peso pieno e non superate); le pronunce marcate `*` o `†` si citano a parte, dicendo che cosa sono, e non si sommano alle altre.
2. **I precedenti più vicini al caso**, da 3 a 5, dalla «Vicinanza al caso»: estremi e fonte; che cosa ha deciso; perché somiglia; in che cosa se ne discosta; peso; attualità; «Citazione per atto» con un passaggio verificato di almeno due periodi consecutivi (regola 2-bis della skill) e la sua posizione nel testo, che serve alla verifica dei passaggi.
3. **I precedenti contrari** e se e come si distinguono dal caso. La sezione non si omette mai: se non ce ne sono, si scrive come sono stati cercati.
4. **Pronunce lette solo in massima**, fuori dalla matrice, marcate come nella modalità ordinaria.
5. **Divergenze tra banche dati** e tra uffici o sezioni.
6. **Matrice dei fattori**: la tabella «Provvedimenti e fattori» di `matrice.md`.

Restano le sezioni ordinarie su vigenza delle norme, dottrina, sintesi e applicazione, riferimenti non verificati, ricerche residue. Si aggiunge in fondo **Come è stata fatta la ricerca**: fonti e interrogazioni (comprese quelle per la tesi contraria), numeri (candidati, letti, scartati con il motivo, esclusi per mancanza del testo), passaggi verificati X/Y, correzioni della seconda lettura, rilievi della prova di resistenza accolti e respinti, limiti. Tra i limiti vanno sempre: che il campione dipende dalle interrogazioni e dal recupero delle banche dati; che i testi da connettore sono stati trascritti in file dal modello; che la vicinanza è un conteggio di fattori e non una misura di somiglianza giuridica.

**Regole di scrittura.**
- Ogni affermazione sui precedenti indica gli id che la reggono.
- Con meno di 10 pronunce lette niente formule di prevalenza: si scrive «in N delle M pronunce lette».
- Vietati «costante», «consolidato», «pacifico», «sempre», «mai», «primo», «unico» se le schede non lo dimostrano.
- Le frasi tra «» si prendono solo dai «Passaggi verificati» di `matrice.md`, con la posizione indicata lì; le citazioni dalle pronunce vanno sempre tra «» e mai tra altre virgolette.
- Nel report le caporali «» sono **riservate ai passaggi delle pronunce**. Nomi di sezioni, parole dell'utente e formule proprie si scrivono senza virgolette o in corsivo. Fanno eccezione, perché lo script le riconosce, le marcature della skill e il testo di norme e dottrina nelle rispettive sezioni.
- Le deduzioni proprie si scrivono come tali («Se ne può ricavare, ma le pronunce non lo dicono, che…»).
- «Non risulta nelle pronunce lette», mai «non esiste».

**Prova di resistenza**, sulla bozza del report, prima della consegna (in Cowork un subagente Sonnet che non modifica file; in chat la fai tu, in tre letture distinte). Massimo 500 parole, in tabella lettore / rilievo / gravità / correzione proposta:
- **avversario**: quali contrarie o miste userebbe, se sono presentate con il loro peso reale, su quali fattori il caso si discosta dai favorevoli;
- **giudice con poco tempo**: risposta nelle prime righe e proporzionata, formule di prevalenza non giustificate, autorità diverse sommate, peso pieno distinto dall'obiter;
- **verificatore**: id che reggono davvero ciò che si afferma, citazioni presenti tra i passaggi verificati, numeri coerenti con la matrice, limiti completi.

Ogni rilievo si controlla sul testo integrale prima di accoglierlo: anche chi attacca sbaglia. Il risultato va in `prova_di_resistenza.md`.

**Controllo finale**: `sentenze.py memo "<cartella>" "<percorso del report>"`. Ogni frase tra «» deve essere ritrovata nei testi integrali; si corregge finché nessuna risulta «NON TROVATA». Lo script non controlla le frasi molto brevi, le marcature e le sezioni su vigenza, novità, dottrina, riferimenti non verificati e ricerche residue, e dice quante ne ha saltate. Un «AVVISO attribuzione» significa che la frase esiste, ma in una pronuncia diversa da quelle nominate nello stesso capoverso: si controlla e, se l'attribuzione è sbagliata, si corregge. Solo allora il report si salva e si presenta.
