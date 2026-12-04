# Machina Turingiana

[![Licenza codice: GPL v3](https://img.shields.io/badge/licenza%20codice-GPL%20v3-blue)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Licenza contenuti: CC BY-SA 4.0](https://img.shields.io/badge/licenza%20contenuti-CC%20BY--SA%204.0-lightgrey)](https://creativecommons.org/licenses/by-sa/4.0/deed.it)
![Versione](https://img.shields.io/badge/versione-1.2.1-b08a45)
![Formato](https://img.shields.io/badge/formato-HTML%20singolo-lightgrey)
![Rete](https://img.shields.io/badge/rete-non%20necessaria-lightgrey)

Simulatore didattico, in un unico file HTML, della macchina di Turing, pensato per studenti delle scuole medie inferiori e superiori. Fa parte della serie OFFICINA DEGLI ENIGMI (Machina N° 012).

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

- **0.9**: versione iniziale.
- **1.0**: tutorial riscritto con mini-macchine animate.
- **1.1**: riga di spiegazione, regola evidenziata, PASSO INDIETRO, nastro scorrevole; VERIFICA su più nastri; soluzioni degli esercizi 10 e 15 (numerazione originale) corrette: quelle originali non terminavano; esercizio sugli zeri iniziali.
- **1.2**: regola scritta, layout a due colonne, regola mancante e duplicati, frecce, menu ridotti, due nuovi esercizi (5 e 6), salvataggio nel browser, file autonomo.
- **1.2.1**: piè di pagina della serie (Officina degli Enigmi, Machina N° 012, «Versione»).

## Uso

Aprire `index.html` in un browser moderno. Nessuna dipendenza, nessuna rete.

## Licenze

- **Codice** (`index.html` e script): GNU GPL versione 3 o successive (`GPL-3.0-or-later`) — testo completo nel file `LICENSE`. Lo stesso vale per le applicazioni del museo, ciascuna nel proprio repository.
- **Testi e contenuti** (`reperti.json`, schede, percorsi): [Creative Commons Attribuzione – Condividi allo stesso modo 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.it) (CC BY-SA 4.0).
- **Immagini** (`img/`): CC BY-SA 4.0. Gli screenshot mostrano le interfacce delle applicazioni; l'immagine di anteprima per le condivisioni (`og-image.png`) è stata realizzata per questo progetto. Eventuali elementi di terzi visibili nelle app mantengono la propria licenza.
- **Font Cinzel** (`fonts/`): © The Cinzel Project Authors, SIL Open Font License 1.1 — testo in `fonts/Cinzel-OFL.txt`. Il font resta sotto la propria licenza e non è coperto dalla GPL.

Copyright © 2026 Alessandro Valli.

---
OFFICINA DEGLI ENIGMI · Machina N° 012 · VERSIONE 1.2.1
