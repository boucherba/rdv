# Grand Line — Mes rendez-vous V2

Un agenda personnel statique, en français, inspiré de la V1. Deux vues : liste de rendez-vous et fiche détaillée. Aucun compte, serveur, abonnement, installation de dépendances ou clé d’API nécessaire.

## Ouvrir sur ton PC

1. Décompresse le ZIP dans un dossier de ton choix.
2. Ouvre `index.html` dans Chrome, Edge ou Firefox.
3. Clique sur **Nouveau RDV**. Renseigne le titre, la date, éventuellement l’heure, le lieu, l’adresse, le lien et les notes, puis **Enregistrer**.
4. Clique sur un rendez-vous dans **Mes rendez-vous** pour ouvrir sa fiche. Tu peux ensuite le modifier ou le supprimer.

Les modifications sont conservées dans le stockage local du navigateur (*localStorage*), à condition que le navigateur l'autorise. En ouvrant directement un fichier local, le comportement varie selon le navigateur : utilise de préférence GitHub Pages ou un serveur local si nécessaire.

Si Python est déjà installé sur ton PC, tu peux aussi ouvrir un terminal dans le dossier décompressé, exécuter `python -m http.server 8000` (ou `py -m http.server 8000` sous Windows), puis ouvrir `http://localhost:8000`.

## Publier sur GitHub Pages

1. Dans ton dépôt GitHub existant (par exemple `rdv`), remplace les fichiers de la V1 par **le contenu** du ZIP décompressé, à la racine de la branche `main` (ne laisse pas un dossier ZIP intermédiaire).
2. Garde le dossier `assets/` avec l’image de référence, et le fichier `.nojekyll`.
3. Fais un commit.
4. Dans **Settings → Pages**, sélectionne **Deploy from a branch**, puis `main` et `/ (root)`.
5. Ouvre l’adresse GitHub Pages indiquée dans les paramètres (par exemple `https://TON-UTILISATEUR.github.io/rdv/`).

Tous les chemins de ressources sont relatifs pour fonctionner également dans un dépôt GitHub Pages qui a un nom.

## Modifier depuis le PC et republier

- **Gérer les données → Exporter JSON** : sauvegarde privée et portable. Conserve régulièrement ce fichier ; il contient les rendez-vous et les images que tu joins. L’image de départ reste dans le dossier `assets/` fourni.
- **Importer JSON** : restaure une sauvegarde, après confirmation du remplacement de la liste.
- **Exporter pour GitHub** : télécharge `rdv-data.js` contenant ta liste. Remplace ce fichier dans ton dépôt, à la racine, et fais un commit pour mettre à jour le site.
- **Réinitialiser** : supprime les modifications du navigateur pour revoir les données de départ du site. Fais une sauvegarde JSON si nécessaire avant de réinitialiser.

Une fois le fichier `rdv-data.js` republié, les nouveaux visiteurs verront cette liste. Dans un navigateur qui a déjà des modifications locales, celles-ci restent prioritaires : après sauvegarde, utilise **Réinitialiser** pour recharger la liste publiée.

Les fichiers sont aussi modifiables manuellement : `rdv-data.js` contient le tableau `window.RDV_DATA`.

## Vue 1 : Mes rendez-vous

Titre, date, heure et statut ; recherche, filtres, calendrier mensuel, accès au prochain rendez-vous.

## Vue 2 : Fiche détaillée

Titre, date, heure, format, lieu, adresse, lien, notes et image facultative. Pour un rendez-vous avec une adresse physique, le bouton **Afficher la carte** charge Google Maps ; le lien externe permet de chercher l’adresse dans Maps. Pour un rendez-vous en ligne, la fiche affiche la plateforme et le lien au lieu d’inventer une adresse. Internet est nécessaire pour les liens et la carte.

## Premier rendez-vous

JobTeaser × Studapart — Tirage au sort, le **28 mars 2024**, annoncé sur l’image fournie. Rendez-vous en ligne (live Instagram). Aucune heure ni adresse physique indiquée. Le lien du live n’étant pas visible, le lien du profil Instagram `@jobteaser_fr` est utilisé. Le rendez-vous est donc affiché dans l’historique.

La V2 ne reprend pas les anciens rendez-vous de la V1, qui contenaient des informations potentiellement sensibles.

## Confidentialité — important

GitHub Pages publie des fichiers statiques ; toutes les informations de `rdv-data.js` et `assets/` sont accessibles publiquement dès que tu les publies. Un mot de passe visuel ne protège pas ces données ; la V2 n'en utilise donc pas.

Pour tes rendez-vous privés ou médicaux, utilise uniquement le stockage local du navigateur et garde des sauvegardes JSON sur ton PC. Ne publie jamais de données sensibles ni de liens de visioconférence confidentiels. Le stockage du navigateur peut être effacé ou visible par les autres utilisateurs du même profil ; ce n’est pas un coffre sécurisé. L’application utilise le fuseau Europe/Paris pour les filtres de date.

## Fichiers

- `index.html` : interface
- `style.css` : design responsive
- `app.js` : logique de gestion
- `rdv-data.js` : liste publiée
- `assets/jobteaser-studapart.webp` : image fournie
- `.nojekyll` : compatibilité GitHub Pages
