# Heures 2027

Application mobile pour noter les heures de chantier (Tradibati). Un seul fichier HTML, sans serveur : les données restent sur le téléphone (stockage local du navigateur). Export PDF mensuel.

## Mise en ligne avec GitHub Pages
1. Créer un dépôt GitHub (ex. `heures-2027`) et y déposer **tout le contenu** de ce dossier (`index.html`, `manifest.webmanifest`, `sw.js`, `icons/`, `lib/`).
2. Dépôt > **Settings > Pages** > Source : `Deploy from a branch`, branche `main`, dossier `/ (root)` > Save.
3. Après 1 à 2 minutes, l'app est disponible sur `https://<utilisateur>.github.io/heures-2027/`.

## Installer sur iPhone
Ouvrir le lien dans Safari > bouton Partager > **Sur l'écran d'accueil**. L'app fonctionne ensuite hors ligne.

## Notes
- Chaque téléphone a ses propres données (pas de synchronisation).
- Pour mettre à jour l'app après modification, changer `CACHE` dans `sw.js` (ex. `heures-2027-v2`).
- Bibliothèques PDF incluses localement : jsPDF 2.5.1, jspdf-autotable 3.8.2.
