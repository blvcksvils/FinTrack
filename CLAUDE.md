# FinTrack

Appli web installable (PWA) de suivi mensuel des comptes. Tout le code est dans `index.html` ; fichiers : `index.html`, `sw.js`, `manifest.json`, `apple-touch-icon.png`.
Version en ligne : https://blvcksvils.github.io/FinTrack/ (GitHub Pages). Même style graphique que MacroTrack.

- Répondre en français, en tutoyant.
- Ne jamais écrire de montants personnels (soldes, crédits, salaires) dans le code : le dépôt est public, les données restent dans le localStorage de l'iPhone.
- Après chaque modification de `index.html`, incrémenter `<meta name="app-build" content="AAAAMMJJ-HHMM">` (déclenche la bulle « Mise à jour disponible ») et le numéro de version affiché dans les réglages.
- Tester dans un navigateur (Playwright, émulation iPhone 14) avant de publier, puis publier directement sur `main`, un commit par modification.
