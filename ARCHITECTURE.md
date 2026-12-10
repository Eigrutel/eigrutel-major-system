# Architecture

Le fichier `majorsystem.html` regroupe le style, les vues, le code JavaScript et les dessins intégrés. Aucun outil de compilation à installer.

- `draw()` actualise la vue active.
- `wordParts()` relie les lettres marquées aux chiffres et à leurs couleurs.
- `reviewRange()` filtre les cartes en distinguant les unités des numéros à deux chiffres.
- `openDB()` ouvre IndexedDB. L’application prend aussi en charge les collections stockées dans localStorage.
- `posterPdf()` construit le PDF localement.
