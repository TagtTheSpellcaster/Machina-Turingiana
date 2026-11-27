# Machina Turingiana

![Versione](https://img.shields.io/badge/brevetto%20meccanico-1.2-b08a45)
![Formato](https://img.shields.io/badge/formato-HTML%20singolo-lightgrey)
![Rete](https://img.shields.io/badge/rete-non%20necessaria-lightgrey)

Simulatore didattico, in un unico file HTML, della macchina di Turing, pensato per studenti delle scuole medie inferiori e superiori. Non fa parte della serie OFFICINA DEGLI ENIGMI (non è steampunk e l'argomento è del 1936, non del 1894): il piè di pagina riporta quindi solo il titolo e «BREVETTO MECCANICO 1.2», senza numero di Machina né anno.

L'applicazione di partenza è stata fornita dall'autore (versione 0.9). Lo stile e l'aspetto generale sono rimasti quelli originali; le modifiche riguardano tutorial, funzioni e contenuti.

[Puoi usarla qui](https://tagtthespellcaster.github.io/Machina-Turingiana/)

## Contenuto

- **Tutorial**: 8 passi, ciascuno con una mini-macchina animata che cambia stato davvero (nastro, testina, stato, regola in uso). Comandi: ESEGUI, FASE (le quattro fasi di un passo: legge, scrive, muove, cambia stato), PASSO, azzera, modifica del nastro, scelta fra varianti.
- **Esercizi**: 17 esercizi di difficoltà crescente.
  1. Scrittura semplice
  2. Inversione di bit (NOT)
  3. Cancellazione del nastro
  4. Spostamento a destra di una cella
  5. Torna all'inizio (movimento verso sinistra)
  6. La macchina ricorda (stato come memoria)
  7. Parità (conteggio modulo 2)
  8. Incremento binario (+1)
  9. Decremento binario (−1)
  10. Addizione unaria
  11. Sottrazione unaria
  12. Raddoppio unario
  13. Riconoscimento del linguaggio 0ⁿ1ⁿ
  14. Palindromo binario
  15. Copia di una stringa binaria
  16. Confronto di uguaglianza
  17. Moltiplicazione unaria
- **Programmazione libera**: nastro iniziale modificabile, regole a piacere.
- Ogni esercizio ha descrizione, suggerimento, nastri di prova selezionabili, soluzione di esempio caricabile e VERIFICA.

## Il modello

Nastro infinito in entrambe le direzioni, simbolo vuoto `_`. Ogni regola è una quintupla: (stato, simbolo letto) → (simbolo scritto, mossa, nuovo stato). Stati `q0`…`q7` e `HALT`. La macchina parte in `q0` sulla prima cella del nastro. Se per la coppia (stato, simbolo) correnti non esiste una regola, si ferma con errore. Se due regole hanno la stessa coppia, vale la prima in elenco. Limite di sicurezza: 1500 passi.

## Funzioni principali

- **Riga di spiegazione** sotto il nastro: dice che cosa ha fatto l'ultimo passo e quale regola scatterà nel prossimo. Se manca la regola, lo segnala e il pulsante **Aggiungi la regola mancante** inserisce nel cassetto una riga con stato e simbolo già compilati (scrive lo stesso simbolo, va a destra, resta nello stesso stato; si modifica a piacere).
- **Regola in arrivo evidenziata** nel cassetto, con scorrimento automatico.
- **PASSO INDIETRO**: annulla l'ultimo passo, anche dopo HALT o un errore.
- **Nastro scorrevole**, con animazione.
- **VERIFICA**: esegue il programma su tutti i nastri di prova dell'esercizio (da 1 a 9, compresi i casi limite e quelli con risposta «no») e mostra una tabella con atteso, ottenuto e passi. Se una prova fallisce, carica il primo nastro sbagliato. L'esercizio risulta completato solo se tutte le prove passano. Nell'esercizio 5 si controlla anche la posizione finale della testina. Un programma che fa sempre «ferma e basta» viene respinto negli esercizi di riconoscimento (13, 14, 16). Nell'esercizio 7 gli zeri iniziali del risultato non contano.
- **Regola scritta**: campo di testo, per esempio `q0 1 0 R q1`. Stato, simbolo letto, simbolo scritto, mossa (`R`, `L`, `S` oppure `→`, `←`, `■`), nuovo stato. Più regole separate da `;`. Gli errori sono segnalati con il motivo.
- **Menu ridotti**: nei menu di un esercizio compaiono solo stati e simboli utili a quell'esercizio (quelli dei nastri e della soluzione, più `X`, `Y` e uno stato di riserva). Il pulsante «Menu» li mostra tutti. Nella programmazione libera sono sempre tutti.
- **Frecce** `→ ← ■` al posto di `R L S` nei menu, nel cassetto e nel tutorial, così `S` resta solo un simbolo.
- **Avviso sulle regole duplicate**: la seconda è segnata e non viene mai usata.
- **Layout a due colonne** su schermi di almeno 1280 px: cassetto delle regole a sinistra, plachette, nastro e spiegazione fissi a destra. Sotto i 1280 px resta la colonna unica.
- **Salvataggio nel browser** (`localStorage`): programma di ogni esercizio, programma e nastro della programmazione libera, ultimo esercizio aperto, esercizi completati. «cancella i dati salvati» nel piè di pagina azzera tutto.
- **File autonomo**: CSS (Tailwind compilato) e font (Cinzel, Playfair Display, Courier Prime, sottoinsieme latino) sono incorporati. Nessuna richiesta di rete; funziona anche dietro filtri scolastici.

## Cronologia delle versioni

- **0.9**: applicazione fornita dall'autore.
- **1.0**: tutorial riscritto con mini-macchine animate.
- **1.1**: riga di spiegazione, regola evidenziata, PASSO INDIETRO, nastro scorrevole; VERIFICA su più nastri; soluzioni degli esercizi 10 e 15 (numerazione originale) corrette: quelle originali non terminavano; esercizio sugli zeri iniziali.
- **1.2**: regola scritta, layout a due colonne, regola mancante e duplicati, frecce, menu ridotti, due nuovi esercizi (5 e 6), salvataggio nel browser, file autonomo.

Attenzione alla numerazione: con i due nuovi esercizi, quelli dal vecchio 5 in poi sono scalati di 2 (il vecchio 10 è ora il 12, il vecchio 15 è il 17).

## Uso

Aprire `machina-turingiana.html` in un browser moderno. Nessuna dipendenza, nessuna rete.

## Verifiche

Verificato con test automatici:
- Simulatore di riferimento (Node): per tutti i 17 esercizi, la soluzione di esempio supera tutte le prove (da 1 a 9 per esercizio, al massimo 111 passi); le soluzioni originali degli esercizi 10 e 15 (vecchia numerazione) non terminano; un programma «sempre S» è respinto negli esercizi di riconoscimento.
- Chromium (Playwright), con il file autonomo: VERIFICA verde con la soluzione in tutti i 17 esercizi; esercizio 5 senza ritorno della testina respinto; errori della regola scritta (numero di elementi, stato, simbolo, mossa, stato successivo); regola con frecce; avviso dei duplicati; regola mancante prima e dopo un errore; menu ridotti e completi; salvataggio dopo ricarica; layout a due colonne a 1440 px con colonna destra fissa; colonna singola a 1000 px; nessun overflow orizzontale a 375 px; nessun errore di script; i font incorporati risultano caricati.
- Tutorial: passi, mini-macchine, varianti e modifica del nastro riprovati nella 1.0 e dopo la 1.1; dopo la 1.2 rieseguiti i test del tutorial, con il solo esito diverso previsto (il completamento di un esercizio avviene ora solo con VERIFICA).

Non verificato:
- Aspetto con Tailwind e font originali da rete: il CSS incorporato è generato con la stessa versione di Tailwind (3.4.17) e confrontato nelle schermate, ma non pixel per pixel con l'originale.
- Dispositivi reali, tocco, Safari, Firefox; l'aspetto mobile è solo emulato.
- Comprensibilità e livello dei testi per medie inferiori e superiori; difficoltà degli esercizi non tarata con studenti.
- Il trascinamento dei blocchi dalla palette sul cassetto non è stato riprovato dopo la 1.2 con eventi reali di trascinamento (il pulsante «+ Aggiungi» sì).
- Carico dei font e dimensioni del file (circa 370 KB) su connessioni o dispositivi lenti.

Non implementato: vista a diagramma di stato (proposta opzionale).

## Licenza

Da definire con l'autore.

---
MACHINA TURINGIANA — Simulatore Didattico di Calcolabilità Meccanica · BREVETTO MECCANICO 1.2
