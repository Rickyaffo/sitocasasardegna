Obiettivo: Passare dall'uso del CDN di Tailwind CSS all'utilizzo di un file CSS compilato per la produzione, ottimizzando le prestazioni del sito.

Esegui queste operazioni in ordine:

1. AGGIORNAMENTO DEI FILE HTML:
- Cerca in TUTTI i file HTML presenti nella cartella `public/` e nella sottocartella `public/en/`.
- Rimuovi la riga: `<script src="https://cdn.tailwindcss.com"></script>` (o simili riferimenti al CDN di Tailwind).
- Al suo posto, all'interno del tag `<head>`, aggiungi il collegamento al nuovo foglio di stile compilato: `<link rel="stylesheet" href="/css/tailwind.css">`.
- Assicurati di NON rimuovere altri script utili (come Flatpickr, Google Tag Manager o FontAwesome).

2. CONFIGURAZIONE TAILWIND:
- Crea un file nella cartella principale (fuori da public) chiamato `tailwind.config.js` con questo contenuto:
  module.exports = {
    content: ["./public/**/*.{html,js}"],
    theme: {
      extend: {},
    },
    plugins: [],
  }

3. CREAZIONE DEL FILE CSS SORGENTE:
- Crea una cartella chiamata `src` nella root del progetto (se non esiste).
- Crea un file chiamato `src/input.css` e inserisci al suo interno le direttive base di Tailwind:
  @tailwind base;
  @tailwind components;
  @tailwind utilities;