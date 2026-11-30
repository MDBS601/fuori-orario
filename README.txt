FUORI ORARIO - webapp statica

CONTENUTO
- index.html: app
- manifest.webmanifest: installazione PWA
- sw.js: cache offline
- icon.svg: icona

PUBBLICAZIONE
Carica tutti i file nella root di un hosting statico con HTTPS, ad esempio GitHub Pages, Cloudflare Pages o Netlify.

USO SU IPHONE
1. Apri l'URL pubblicato con Safari.
2. Condividi > Aggiungi alla schermata Home.
3. In Comandi crea un'automazione Ora del giorno alle 18:00, ripetizione giornaliera; aggiungi Apri URL con l'URL dell'app.
4. Facoltativo: crea una seconda automazione alle 19:00 per ricordare di chiudere la sessione extra.

LIMITI DELLA VERSIONE
- I dati sono salvati localmente nel browser/dispositivo: non si sincronizzano tra dispositivi e possono perdersi cancellando i dati del sito.
- Il promemoria programmato è affidato a Comandi iOS, non alla webapp.
- La webapp non può verificare se hai davvero smesso di lavorare.
- La ricarica delle carte avviene al primo accesso del nuovo mese.
