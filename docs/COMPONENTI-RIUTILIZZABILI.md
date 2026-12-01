# Inventario dei componenti riutilizzabili — ISKRA — cirillico e prime frasi

Analisi 2026-12-01 sul ramo main all'origine della PR. Documento di orientamento al riuso, non piano di implementazione approvato. Nessuna modifica runtime.

## Legenda

P = portabile dopo verifica; E = estrarre/adattare; D = riferimento progettuale o dati; X = non riutilizzare l'implementazione. A = prioritario, B = utile, C = solo se necessario.

| ID | Sorgente | API/elementi | Funzione | Applicazione | Valutazione e vincoli |
|---|---|---|---|---|---|
| RU01 | [src/data.mjs](../src/data.mjs) | raw, words, phrases, letterAudioText | Dati di lettere, parole, frasi e pronuncia | Sillabi alfabetici e linguistici | D/A: lingua specifica; revisione fonetica necessaria |
| RU02 | [index.html](../index.html) | lessonLetters, renderLetters, nextQuiz | Lezioni e riconoscimento a scelta | Apprendimento di alfabeti | E/B: estrarre stato, generatore e renderer; random non necessariamente riproducibile |
| RU03 | [index.html](../index.html) | getPhraseTokens, checkPhrase, normalizeRu | Riordino parole e scrittura con confronto normalizzato | Esercizi di composizione linguistica | E/A: accettazione limitata alla frase attesa; non è correzione grammaticale |
| RU04 | [index.html](../index.html) | renderPhrases | Tastiera virtuale cirillica e attività di scrittura | Input per alfabeti non latini | E/A: separare tastiera e lingua; verificare focus, tastiere native e accessibilità |
| RU05 | [src/audio-player.mjs](../src/audio-player.mjs) | createAudioPlayer, prepare, play, stop, available | Lettore preregistrato con manifest, file validati e fallback | Audio linguistico a richiesta | P/A: voce e normalizzazione ru-RU hardcoded, parametrizzare; fetcher/audio iniettati facilitano test; non promettere offline |
| RU06 | [scripts/audio-inventory.mjs](../scripts/audio-inventory.mjs) | buildInventory | Inventario audio derivato dalla stessa fonte dati | Generazione ripetibile dei clip | E/A: estrarre funzione add e schema; adattare letterAudioText, verificare collisioni e copertura |
| RU07 | [.github/workflows/pages.yml](../.github/workflows/pages.yml) | Pipeline Piper e MP3 (README) | Generazione audio al build, checksum modello e validazione manifest | Distribuzione di audio statico per corsi | E/A: Piper, ONNX, FFmpeg e licenze; verificare workflow e voce prima del trasferimento |
| RU08 | [README.md](../README.md) | Contratto audio, TTS di fallback, limiti | Modello di accessibilità linguistica | Progettare lezioni senza riproduzione automatica | D/B: audit ascolto reale e revisore; confrontare MATITA |

## Adozione

Non creare un terzo player audio. Confrontare createAudioPlayer e createNeuralPlayer di MATITA, estrarre un contratto generico con voce, normalizzazione, manifest e fallback iniettati. Separare inventario, build vocale e player; preferire asset locali e verificare licenze.

## Limiti

Ispezione statica selettiva di sorgenti e documentazione; non eseguiti test, browser, verifiche di licenza, sicurezza o servizi remoti. Prima di importare fissare commit, licenze, dipendenze, schema, API e test. Non trasferire dati operativi o servizi. Aggiornare l'inventario dopo estrazioni e verifiche.
