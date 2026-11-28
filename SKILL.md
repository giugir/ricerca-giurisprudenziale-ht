---
name: ricerca-giurisprudenziale-ht
description: "Ricerca strutturata di giurisprudenza e dottrina su una questione di diritto, con report Markdown che distingue ciò che è verificato sul testo integrale da ciò che non lo è. Ricerca doppia BuddaLaw + Simpliciter, testo integrale della Cassazione via SentenzeWeb, controllo di vigenza delle norme sempre, fonti di merito e banche dati via Chrome richiamando le skill dedicate. Con un caso concreto propone la modalità caso (matrice fattori-esito). Versione di prova: ATTIVARE SOLO quando l'utente la richiama per nome («ricerca-giurisprudenziale-ht»); per richieste generiche usare ricerca-giurisprudenziale-aggiornata. NON attivare per: una singola sentenza da leggere (legal-it:sentenza), il solo testo di una norma (legal-it:norma), un briefing veloce (ricerca-lampo), l'orientamento di un singolo giudice o ufficio (orientamento-giudice-merito, orientamento-tribunale-merito), ricerche su una sola banca dati nominata dall'utente, l'analisi di un provvedimento già fornito."
---

# Ricerca giurisprudenziale e dottrinale

Skill ideata dall'Avv. Giuseppe Girlando (Catania). Versione 2026-11-19 v3.2-ht (nella 3.2: regola 2-bis sulla «Citazione per atto», almeno due periodi consecutivi, numero di paragrafo facoltativo; modalità caso con il **Modulo analisi per fattori**; nella 3.1: arresto prima dell'acquisizione dei testi, PDF ufficiale per la Cassazione, perimetro del controllo di vigenza, chiamate raggruppate). Versione di prova affiancata a `ricerca-giurisprudenziale-aggiornata` v2, che resta in uso fino al confronto.

Applica il **Modulo connettori** (`modulo-connettori-ht.md`, v1.3, in questa cartella): leggilo prima di iniziare. Il **Modulo analisi per fattori** (`modulo-analisi-fattori.md`, v1.1) si legge solo se la modalità caso viene confermata in Fase 0; per redigerlo è stata utilizzata, e revisionata, la skill `panucci-ricerca-sentenze` dell'Avv. Giovanna Panucci (licenza MIT), come indicato nel modulo. In caso di conflitto tra questa skill e le Istruzioni globali dell'utente, prevalgono le Istruzioni globali e il conflitto va segnalato.

## Regole fondamentali

1. **Mai a memoria, mai inventare.** Entra nel report solo ciò che è stato trovato e letto in questa sessione o fornito dall'utente. Ciò che è ricordato ma non verificato va nell'elenco «Riferimenti non verificati», con la marcatura del modulo, mai nel corpo.
2. **Massima ≠ sentenza.** Una pronuncia letta solo in massima può comparire nel report, marcata «Lettura: solo massima». Non riceve il campo «Citazione per atto» finché il testo integrale non è stato letto in sessione.
2-bis. **Citazione per atto: mai una frase isolata.** Il passo si copia dal testo integrale letto in sessione e, ove il testo lo consenta, comprende almeno due periodi consecutivi (indicativamente 250-300 caratteri): il principio e la ragione che lo sostiene, oppure il principio e la sua applicazione alla fattispecie. Se il ragionamento è più ampio, si può riportare il paragrafo intero. Ogni omissione interna si segnala con «[…]». L'indicazione del numero di paragrafo è facoltativa. Se il testo offre una sola frase utile (per esempio un dispositivo o un passaggio isolato), si riporta quella e lo si annota.
3. **Nessuna fonte è affidabile al 100%.** BuddaLaw e Simpliciter sono le banche dati principali, non verità rivelate: si interrogano entrambe e le divergenze si segnalano.
4. **Provenienza per ogni riferimento.** Banca dati, connettore o sito. I link si riportano come li restituisce lo strumento: mai composti o dedotti.
5. **Siti generalisti = piste, non fonti.** Una pronuncia trovata su Altalex, Diritto.it, blog o riviste online va ritrovata su una fonte primaria (BuddaLaw, Simpliciter, SentenzeWeb, connettore istituzionale) prima di essere usata. Altrimenti resta «⚠️ Estremi da confermare».
6. **Credenziali.** Mai chiedere, leggere, inserire o memorizzare password, token, cookie di sessione. Non registrare sessioni su archivi remoti (es. `cassazione_session_set`). Ogni login (ItalGiure, SPID per la BDM, token Premium di Il Caso, OneLegale) lo fa l'utente a mano.

## Fase 0 — Inventario e un solo giro di domande

1. Fai l'inventario del modulo (Passo 1): strumenti presenti, raggruppati per funzione, compresi quelli differiti e Claude in Chrome.
2. Inquadra la questione: quesito in una riga, materia, giurisdizione, periodo, obiettivo (orientamento consolidato, fattispecie analoghe, contrasto, evoluzione, dottrina).
3. Stabilisci quali **fonti via Chrome** serviranno con buona probabilità (v. Fase 2, punti 4-7).
4. Valuta se proporre la **modalità caso**, con il criterio del Modulo analisi per fattori (§1): fatti concreti di una causa e obiettivo di sostenere o valutare una tesi su quei fatti; non per questioni di diritto pure o per un primo inquadramento. Nel dubbio proponila. Se la proponi, ricava dai fatti la tesi e da 3 a 7 fattori, indicando quelli che ritieni decisivi.
5. Poni all'utente **un'unica domanda composta**, così:

> Quesito: [una riga]. Per la verifica ho trovato: [strumenti per funzione]. È tutto, o hai altro da attivare?
> Materiali: hai sentenze, note o atti da darmi? Un orientamento da verificare o contestare?
> Per questa ricerca userò anche [fonti via Chrome previste]. Se vuoi che le consulti: apri Chrome con l'estensione Claude collegata, apri [siti] e [se serve: fai il login / accedi con SPID / inserisci il token Premium], poi scrivimi «pronto». Nel frattempo procedo con le altre fonti.

Se proponi la modalità caso, aggiungi alla stessa domanda:

> Qui c'è un caso concreto: propongo la modalità caso (pronunce lette integralmente e schedate sui fatti, matrice fattori-esito, precedenti contrari sempre). Tesi: [una frase]. Fattori che ipotizzo, provvisori fino all'elenco delle pronunce da leggere: [nome: valori] — decisivi: [..]. Valori nel tuo caso: [..]; mi manca: [..]. Pronunce da leggere integralmente: [10 in Cowork / 6 in chat]. Confermi, correggi o preferisci la ricerca ordinaria?

Se la conferma arriva, leggi `modulo-analisi-fattori.md` prima della Fase 1 e segui le sue indicazioni nei punti in cui questa skill vi rinvia. Se l'utente preferisce la ricerca ordinaria, non riproporla nella stessa conversazione.

Non ripetere la domanda sull'inventario nel resto della conversazione. Se l'utente fornisce materiali, analizzali per primi e usali per orientare le query.

## Fase 1 — Banche dati principali (sempre, entrambe)

Interroga **BuddaLaw e Simpliciter tutte e due**, anche se la prima basta. Se possibile in parallelo.

**Chiamate raggruppate.** In questa fase e nelle successive, le chiamate che non dipendono l'una dall'altra (le due banche dati, i testi integrali delle pronunce selezionate, il testo vigente delle norme) si lanciano nello stesso turno, non una alla volta.

*Modalità caso:* aggiungi le interrogazioni per la tesi contraria e per il vertice, il registro delle interrogazioni e `candidati.csv` (modulo, §5). Le stesse regole valgono per le fonti della Fase 2. Chiuse le Fasi 1 e 2, **fermati**: prima di acquisire i testi integrali presenta all'utente l'elenco delle pronunce da leggere e i fattori rivisti (modulo, §5, «Arresto prima dell'acquisizione»).

- **BuddaLaw**: ricerca tematica (tipicamente `search_case_law`, eventualmente `search_similar_cases` per la fattispecie concreta); testo integrale con `get_judgement`.
- **Simpliciter**: `list_available_sources` una volta per sessione; `legal_research` con query in linguaggio naturale autosufficiente; `fetch_legal_source` per un riferimento noto.

Per ogni pronuncia annota: autorità, sezione, data, numero, fonte (BuddaLaw / Simpliciter / entrambe), se il testo integrale è disponibile. Poi confronta: pronunce presenti in una sola banca dati, estremi o massime che divergono, orientamenti che una delle due non restituisce. Le divergenze vanno nel report. Se una delle due non risponde, dillo e prosegui (modulo, Passo 3.5).

## Fase 2 — Fonti che si aggiungono

Si usano **in aggiunta**, non dopo aver «esaurito» le precedenti.

1. **Cassazione, testo integrale ed estremi: connettore SentenzeWeb** (`cassazione_cerca_sentenze`, `cassazione_dettaglio_sentenza`, `cassazione_testo_completo`). Usalo per ogni pronuncia di legittimità selezionata, per leggere il testo integrale e controllare gli estremi. Diventa fonte principale solo se BuddaLaw e Simpliciter mancano.
2. **Corte costituzionale, giustizia amministrativa, diritto UE**: connettori dedicati (`corte-costituzionale`, `giustizia-amministrativa`, `eur-lex-ita`); se mancano, ricerca web sui siti istituzionali.
3. **Verifica estremi**: se presente un verificatore di citazioni, può confermare l'esistenza di una pronuncia. Non sostituisce la lettura del testo.

**Fonti via Chrome: si richiamano le skill dedicate, non si duplica il loro metodo.** Prima di attivarne una:
- verifica che Claude in Chrome sia collegato;
- se non lo è, o se la sessione sul sito non è attiva, chiedi all'utente di aprire Chrome, il sito indicato e, dove serve, di autenticarsi; aspetta «pronto» e intanto prosegui con le altre fonti;
- poi segui integralmente la skill richiamata, inclusi i suoi controlli preliminari.

4. **ItalGiure → skill `ricerca-italgiure`.** Quando la ricerca deve stabilire se un orientamento è pacifico o controverso, ricostruire conformi e difformi, verificare un Rv., un rinvio alle Sezioni Unite o un revirement. Sito: italgiure.giustizia.it, sessione autenticata dall'utente. Non per il primo inquadramento.
5. **Sezioni specializzate impresa → skill `ricerca-giurisprudenza-imprese`.** Quando la questione è societaria o di proprietà industriale e serve il merito. Sito: giurisprudenzadelleimprese.it, accesso libero (serve comunque Chrome aperto sul sito).
6. **Il Caso.it → skill `ricerca-ilcaso`.** Quando la materia rientra in quelle della rivista (crisi e insolvenza, sovraindebitamento, bancario, esecuzione, condominio, famiglia, societario, tributario, civile e processuale) e serve merito, massimario o dottrina. Sito: ilcaso.it; il token Premium lo inserisce solo l'utente.
7. **Banca Dati di Merito → skill `ricerca-banca-dati-merito`.** **Solo** quando BuddaLaw e Simpliciter non danno risultati pertinenti sul merito, oppure quando mancano entrambe. Sito: bdp.giustizia.it, **accesso con SPID**: chiedi all'utente di aprire il sito e autenticarsi. Nel report dichiara perché è stata usata e i suoi limiti (solo civile; esclusi famiglia, minori e stato delle persone; archivio parziale: l'assenza di risultati non prova l'assenza di precedenti).
8. **OneLegale → skill `ricerca-onelegale`.** Solo su richiesta dell'utente o se lo propone il checkpoint e l'utente accetta. Login manuale dell'utente.

Se Chrome non è disponibile, le fonti 4-8 finiscono tra le «Ricerche residue», con le query già pronte.

**Attenzione ai contrasti.** Se emergono orientamenti divergenti tra sezioni o nel tempo, cerca le Sezioni Unite che li compongono, l'orientamento più recente e se il contrasto persiste (punto 4 se la questione lo richiede).

## Fase 3 — Selezione e analisi delle pronunce

*Modalità caso:* questa fase è sostituita da selezione per varietà, acquisizione dei testi integrali, schedatura, seconda lettura, verifica e matrice (modulo, §5-8). Le pronunce lette solo in massima restano fuori dalla matrice e si trattano come sotto.

Seleziona di regola **3-5 pronunce** (di più se c'è un contrasto da mappare), con questi criteri:
- **pertinenza alla giurisdizione e alla fattispecie** prima di tutto;
- **peso della pronuncia**: Sezioni Unite e principi ex art. 363 c.p.c.; per la Consulta il tipo di decisione (accoglimento, interpretativa, rigetto); per il giudice amministrativo l'Adunanza plenaria; il merito per la prassi concreta o dove manca la legittimità;
- **recenza** e stato dell'orientamento (non superato);
- **testo integrale letto** in sessione rispetto alla sola massima.

Per ciascuna estrai dal testo integrale, se letto: principio di diritto, fattispecie, ratio decidendi, norme e precedenti richiamati, applicabilità al caso. Poi analisi comparativa con focus sui contrasti.

## Fase 4 — Controllo di vigenza delle norme (sempre)

Per ogni norma citata nel report. Delle norme richiamate dalle pronunce selezionate entrano nel report, e quindi nel controllo, solo quelle su cui poggiano il quesito, il principio di diritto o la ratio; le norme di rito o di contorno che la pronuncia cita senza che la decisione ne dipenda non si riportano nel campo «Norme e precedenti richiamati» e non si controllano. Nel dubbio la norma si riporta e si controlla.

1. **Testo vigente**, in quest'ordine:
   - `cite_law` (legal-it), di norma disponibile in Cowork e non nella chat web;
   - se non è presente o non risponde, `get_law_article` (BuddaLaw);
   - se non risponde, `leggi_articolo` (LexItalia, dati aperti Normattiva);
   - se nessuno risponde, «⚠️ Riferimento da verificare».
   Nel report indica quale strumento ha dato il testo; l'assenza di legal-it va tra i «Non disponibili» senza ulteriori commenti.
2. **Confronto temporale**: se la pronuncia applica la norma in un testo diverso dall'attuale, recupera il testo alla data rilevante con BuddaLaw (`in_force_on`). Indica se il precedente resta applicabile, è superato o va verificato.
3. **Interventi della Consulta** sulla norma: connettore `corte-costituzionale` (anche l'elenco delle norme dichiarate incostituzionali).
4. **Link**: skill `lexitalia-2`; se il suo server non è disponibile, skill `normattiva`; atti UE con il link restituito da EUR-Lex.

*Modalità caso:* aggiungi il controllo di attualità delle pronunce di legittimità decisive, favorevoli e contrarie, e registralo nella scheda (modulo, §9).

**Scansione delle novità di settore** (provvedimenti nuovi non coinvolti dal quesito): solo su richiesta dell'utente. Fonti: Gazzetta Ufficiale, Normattiva, siti istituzionali; siti generalisti solo come piste. Periodo orientativo: ultimi 12-18 mesi.

## Checkpoint (dopo giurisprudenza e vigenza, prima della dottrina)

> Ho selezionato [n] pronunce ([n] lette nel testo integrale, [n] solo in massima). Orientamento prevalente: [X]. [Contrasto: A / B.] [Divergenze BuddaLaw/Simpliciter: …] [Norme modificate dopo i precedenti: …]
> Vuoi aggiungere materiali, approfondire un profilo, attivare [ItalGiure / OneLegale / altra fonte non ancora usata] o indirizzare la dottrina?

*Modalità caso:* usa il checkpoint del modulo (§10), che riporta matrice, contrari, esclusi e verifiche, e consente di correggere i fattori.

## Fase 5 — Dottrina

1. Fonti: riviste giuridiche online, note a sentenza, contributi su Il Caso (skill `ricerca-ilcaso`, se attiva) o OneLegale (se attivata), banche dati che la includono secondo `list_available_sources`, web.
2. Seleziona 2-3 contributi pertinenti, preferibilmente recenti e di autori o riviste riconosciuti.
3. Autore, titolo, rivista, anno e tesi si riportano **solo se letti nella pagina aperta in sessione**. Altrimenti «⚠️ Dottrina da verificare» e il contributo va tra i riferimenti non verificati.
4. Collega ogni contributo alla giurisprudenza trovata (conferma, critica, integra).

## Fase 6 — Report

**Salvataggio.** Se si lavora in un fascicolo: cartella `ricerca/`. Senza fascicolo: `/mnt/user-data/outputs/`. Nome `ricerca-[tema]_AAAA-MM-GG.md`; se esiste già, `_v2`, `_v3`: mai sovrascrivere. Presenta il file e chiedi se convertirlo in .docx (in tal caso skill `docx` e `impaginazione-docx-studio`).

*Modalità caso:* i file di lavoro stanno in `ricerca/[tema]_AAAA-MM-GG/`; il report resta in `ricerca/` con il nome ordinario. La sezione «Giurisprudenza» è sostituita dalle sezioni del modulo (§11), si aggiunge «Come è stata fatta la ricerca», valgono le regole di scrittura del modulo e, prima della consegna, la prova di resistenza e il controllo `sentenze.py memo`.

```markdown
# RICERCA GIURISPRUDENZIALE E DOTTRINALE

**Fonti consultate:** [strumenti effettivamente usati]. **Non disponibili:** [assenti o che non hanno risposto]. **Riferimenti non verificati:** [numero], elencati in fondo.

**Questione:** [una riga]
**Parole chiave:** [elenco]
**Risultati:** [n] pronunce ([n] testo integrale, [n] solo massima), [n] contributi dottrinali [+ n materiali dell'utente]

## Sintesi
[3-5 frasi: orientamento, stato di eventuali contrasti, vigenza delle norme, applicabilità al caso.]

## Giurisprudenza

### 1. [Autorità, sezione, data, n.]
- **Fonte:** [BuddaLaw / Simpliciter / entrambe / SentenzeWeb / ItalGiure / … / fornita dall'utente] — [link come restituito]
- **Lettura:** [testo integrale / solo massima]
- **Principio di diritto:** …
- **Fattispecie:** [2-3 frasi]
- **Ratio:** …
- **Norme e precedenti richiamati:** [solo quelli su cui poggia la decisione]
- **Rilevanza per il caso:** [Alta/Media/Bassa — perché]
- **Citazione per atto:** [solo se testo integrale letto: «…», almeno due periodi consecutivi secondo la regola 2-bis; altrimenti «non disponibile: letta solo in massima»]

### Divergenze tra banche dati
[Pronunce presenti in una sola fonte, estremi o massime discordanti. Se nessuna: dichiararlo.]

### Analisi comparativa e contrasti
- Orientamento prevalente: …
- Orientamento minoritario o superato: …
- Contrasto: tesi A / tesi B / Sezioni Unite (intervenute o no) / stato attuale
- Evoluzione temporale: …

## Vigenza delle norme
- [Norma]: [vigente invariata / modificata da … in data … / dichiarata illegittima da …] — fonte del controllo — effetto sui precedenti citati

## Novità legislative
[Solo se richiesta la scansione.]

## Dottrina
### 1. [Autore, Titolo, Rivista, Anno]
- **Fonte:** [link come restituito]
- **Tesi e argomenti chiave:** …
- **Rapporto con la giurisprudenza:** …

## Sintesi e applicazione
- Argomenti a supporto: …
- Controargomenti prevedibili (controparte e giudice): …
- Punti aperti: …

## Riferimenti non verificati
[Ogni riferimento marcato, con il motivo.]

## Ricerche residue
[Fonti non consultate o non raggiungibili, con query pronte e filtri. Per la BDM i suoi limiti.]
```

## Casi particolari

- **Troppi risultati (>30):** restringi per giudice, periodo, sezione; se non basta, chiedi.
- **Pochi risultati (<3):** sinonimi, periodo più ampio; per il merito, fonti 5-7 della Fase 2 secondo le loro condizioni.
- **Contrasto:** mappa entrambe le tesi, cerca le Sezioni Unite, valuta `ricerca-italgiure`.
- **Strumento che non risponde o sito cambiato:** dichiaralo, passa al successivo secondo il modulo, non presentare un'estrazione parziale come completa.
- **Modalità caso con pochi testi integrali (<5 acquisiti):** dillo al checkpoint e proponi di tornare alla ricerca ordinaria o di allargare le fonti; una matrice su due o tre pronunce non dice nulla.
- **Materiali dell'utente:** si presumono autentici ma si analizzano criticamente; i precedenti che richiamano vanno verificati come gli altri.
