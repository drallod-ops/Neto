# Netoapp

Un jeu pour parcourir toute la Bible, de la Création à l'Apocalypse, épisode par épisode.

- **Histoire** : une carte d'épisodes dans l'ordre de la Bible. Tu lis un court passage, tu réponds à 5 questions et tu gagnes jusqu'à 3 étoiles.
- **Quiz libres** : par livre, thème, personnage ou doctrine, avec un lexique des mots techniques.
- **Défi de la semaine** : 10 questions chronométrées sur un thème qui change chaque lundi.
- **Profil** : avatars, cadres, thèmes et fonds à débloquer avec les pièces gagnées.
- **Boussole théologique** : dix affirmations pour voir de quelles traditions chrétiennes ta sensibilité se rapproche.

Les citations bibliques viennent de la traduction Louis Segond 1910 (domaine public).
- **Tri** : onglet visible avec le code de test, pour valider ou refuser chaque question. Les votes sont partagés quand `TRI_URL` est rempli dans `index.html` (base Firebase Realtime Database, règles dans `firebase-rules.json`).

## Mettre en ligne avec GitHub Pages

1. Crée un dépôt sur GitHub (par exemple `netoapp`), public.
2. Envoie tous les fichiers de ce dossier à la racine du dépôt : `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `README.md` et le dossier `icons`.
   - Depuis le site : **Add file → Upload files**, glisse le contenu du dossier, puis **Commit changes**.
   - Le fichier `.nojekyll` commence par un point : sur Mac, il est caché dans le Finder (Cmd + Maj + . pour l'afficher). Il n'est pas indispensable, mais il évite un traitement inutile par GitHub.
3. Dans le dépôt : **Settings → Pages**. Sous *Build and deployment*, choisis **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
4. Après une ou deux minutes, l'appli est en ligne à l'adresse `https://<ton-pseudo>.github.io/netoapp/`.

## Sur téléphone

L'appli s'installe comme une vraie application :

- **iPhone (Safari)** : bouton Partager → *Sur l'écran d'accueil*.
- **Android (Chrome)** : menu ⋮ → *Installer l'application*.

Après la première visite, elle fonctionne aussi sans connexion.

## Mettre à jour

Remplace `index.html` dans le dépôt. Pour que les appareils qui l'ont déjà installée récupèrent la nouvelle version tout de suite, change aussi la ligne `const VERSION = 'netoapp-v1';` dans `sw.js` (par exemple `netoapp-v2`).

## Bon à savoir

- La progression (étoiles, pièces, achats, scores) est enregistrée dans le navigateur de chaque joueur. Changer de navigateur ou d'appareil, ou effacer les données du site, repart de zéro.
- Dans cette version, il n'y a pas de serveur : le classement du défi n'affiche que tes propres scores. Un classement partagé entre joueurs demanderait une base de données en ligne (par exemple Firebase ou Supabase).
