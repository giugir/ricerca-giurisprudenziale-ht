# ricerca-giurisprudenziale-ht

Una skill per Claude che fa ricerca giurisprudenziale e dottrinale su una questione di diritto italiano e consegna un report che separa ciò che è stato verificato sul testo integrale da ciò che non lo è.

Autore: Avv. Giuseppe Girlando (Foro di Catania). Versione 3.2-ht del 19 novembre 2026, versione di prova.

## Da dove nasce

È un upgrade della mia skill di ricerca `ricerca-giurisprudenziale-aggiornata`. Ne conserva l'impianto:

- ricerca su due banche dati, BuddaLaw e Simpliciter, sempre entrambe, con le divergenze segnalate nel report;
- testo integrale della Cassazione tramite SentenzeWeb;
- controllo di vigenza per ogni norma citata;
- nessuna «citazione per atto» se la sentenza non è stata letta nel testo integrale, e comunque almeno due periodi consecutivi, mai una frase isolata;
- elenco separato dei riferimenti non verificati.

La novità è la **modalità caso**, cioè l'analisi per fattori. Quando c'è una causa concreta, la skill non chiede soltanto «come decide la giurisprudenza su X», ma «quali circostanze di fatto hanno deciso l'esito nei precedenti, e dove si colloca il caso del cliente». Le pronunce si leggono integralmente, si schedano su fattori fissati prima della lettura e si confrontano in una matrice fattori-esito, con i precedenti contrari sempre in evidenza.

Il modulo dell'analisi per fattori deriva, con revisioni, dalla skill `panucci-ricerca-sentenze` dell'**Avv. Giovanna Panucci**, rilasciata con licenza MIT. Da quella skill vengono il metodo dei fattori, il peso a quattro gradi, la seconda lettura, la verifica meccanica dei passaggi, la prova di resistenza e le regole di scrittura del report. Ho cambiato le fonti, l'acquisizione dei testi, il controllo di attualità dei precedenti e delle norme, i fattori decisivi e la struttura del report. Lo script `scripts/sentenze.py` deriva da quello della skill originale: la nota di licenza è in `scripts/LICENSE-panucci.txt` e va conservata in ogni copia.

## Cosa contiene

| File | A cosa serve |
|---|---|
| `SKILL.md` | Le istruzioni della skill: fasi, regole, schema del report |
| `modulo-connettori-ht.md` | Come la skill lavora con gli strumenti che trova: inventario iniziale, ordine delle fonti, cosa fare se uno strumento manca |
| `modulo-analisi-fattori.md` | La modalità caso: fattori, schede, seconda lettura, matrice, prova di resistenza |
| `scripts/sentenze.py` | Strumenti meccanici della modalità caso (importazione dei testi, verifica che ogni passaggio citato sia nel testo integrale, matrice). Solo libreria standard di Python 3, nessun accesso alla rete |
| `scripts/LICENSE-panucci.txt` | Licenza MIT della skill originale dell'Avv. Panucci |
| `LICENSE` | Licenza MIT di questa skill |

## Cosa fa

- Fa un inventario degli strumenti disponibili e lo dichiara all'inizio, prima di cercare.
- Interroga BuddaLaw e Simpliciter, legge i testi integrali, controlla gli estremi.
- Verifica il testo vigente di ogni norma citata e, se una pronuncia ha applicato un testo diverso, dice se il precedente resta utilizzabile.
- In modalità caso si ferma prima di acquisire i testi e ti chiede di confermare l'elenco delle pronunce e i fattori.
- Consegna un report in Markdown con fonti consultate, fonti non disponibili e riferimenti non verificati in testa.

## Cosa non fa

- **Non funziona senza connettori.** Dà il meglio con BuddaLaw e Simpliciter, che sono servizi in abbonamento, e con SentenzeWeb e un connettore per il testo delle norme. Senza banche dati lo dice e marca ogni riferimento come da verificare.
- **Richiama altre skill che qui non ci sono** (ItalGiure, Banca Dati di Merito, giurisprudenza delle imprese, Il Caso.it, OneLegale, link a Normattiva). Se non le hai, quelle fonti finiscono tra le «ricerche residue», con le query già pronte.
- **Non sostituisce la lettura dell'avvocato.** Le citazioni verificate corrispondono ai testi acquisiti nella sessione; prima del deposito la citazione di una pronuncia decisiva va confrontata con la fonte.
- **Non inserisce credenziali.** Ogni accesso (SPID, login, token) lo fa l'utente.
- È una versione di prova: va usata richiamandola per nome.

## Come si usa

Carica la cartella come skill in Claude seguendo la documentazione di Anthropic sulle skill, poi richiamala per nome: «ricerca-giurisprudenziale-ht» seguito dalla questione. Se descrivi i fatti di una causa, la skill ti proporrà la modalità caso.

## Licenza

MIT (file `LICENSE`). Il modulo dell'analisi per fattori e `scripts/sentenze.py` restano soggetti anche alla licenza MIT dell'Avv. Giovanna Panucci, la cui nota è in `scripts/LICENSE-panucci.txt` e va conservata.

## Avvertenza

Strumento di lavoro per professionisti. Non è consulenza legale e non garantisce la completezza della ricerca: l'assenza di risultati in una banca dati non prova l'assenza di precedenti.
