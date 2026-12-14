Fase 1 — Simulatore Enigma (base)
Costruiamo prima una versione funzionante di Enigma in Python puro, senza Z3. L'obiettivo è avere una macchina che cifra e decifra correttamente. Partiamo con una versione semplificata (un solo rotore, niente plugboard) e poi aggiungiamo i pezzi. Alla fine di questa fase abbiamo un test che verifica: cifra un messaggio, decifra con la stessa chiave, ottieni il messaggio originale.
Fase 2 — Enigma completa
Estendiamo il simulatore a 3 rotori + riflettore + plugboard. Testiamo che tutto funzioni con i parametri storici reali (rotori I, II, III della Wehrmacht, riflettore B).
Fase 3 — Z3 cracker completo
Estendiamo il solver Z3 per gestire i 3 rotori e il plugboard. Qui è dove lavoriamo sulla modellazione dei vincoli. Facciamo 3 livelli incrementali: solo posizioni rotori → rotori + poche coppie plugboard → plugboard pieno.
Fase 4 — Documentazione e pulizia
README, commenti nel codice, eventuale relazione. Tu studi il codice e ti prepari a spiegarlo.