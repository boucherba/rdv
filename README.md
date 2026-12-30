# RDV — Grand Line V2.3 pour GitHub Pages

Un agenda personnel statique, en français, inspiré de la V1. Deux vues : liste de rendez-vous et fiche détaillée. Aucun compte, serveur, abonnement, installation de dépendances ou clé d’API nécessaire.

## Nouveauté V2.3 : lien de l’image

Dans le formulaire, le champ **Lien de l’image (facultatif)** remplace l’envoi d’un fichier. Colle une adresse HTTPS qui affiche directement une image (par exemple `https://exemple.fr/image.jpg`). Tu peux ouvrir cette image depuis la fiche, et si le serveur empêche l’affichage direct, le bouton **Ouvrir le lien de l’image** reste disponible.

Le lien est enregistré dans la sauvegarde JSON version 2 : il fonctionne indifféremment sur PC et Android lorsque l’image est accessible en ligne. L’image distante n’est pas téléchargée dans la sauvegarde ; Internet est nécessaire. Un lien protégé, temporaire ou expiré peut ne plus fonctionner. Les anciennes images intégrées sont conservées et restent lisibles ; tu peux les retirer ou les remplacer par un lien HTTPS.

## Nouveautés V2.2 : compte à rebours et filtres précis

- Horloge Europe/Paris en direct, avec les secondes, même si le téléphone ou le PC est dans un autre fuseau.
- Compte à rebours global jusqu'au prochain rendez-vous dont l'heure de début est connue. S'il n'y en a pas mais qu'un RDV est en cours avec une heure de fin, le compteur indique sa fin.
- Compte à rebours individuel dans l'agenda et sur la fiche détaillée : début à venir ou fin d'un rendez-vous en cours. Les états se mettent à jour automatiquement.
- Filtres combinables : aujourd'hui, demain, 7 prochains jours, dates personnalisées, état (à venir, en cours, passé ou sans horaire), heures de début et recherche. Tri par priorité ou date/heure.
- Le bouton **Autour de maintenant** prend l'heure actuelle de Paris, arrondie à l'heure inférieure, puis sélectionne aujourd'hui de 1 heure avant à 2 heures après (bornes limitées à 00h00–23h59). Par exemple à **15h19**, il applique **14h00–17h00**. La plage choisie reste fixe tant que tu ne modifies pas les heures ou ne recliques pas sur le bouton.
- Pour régler une plage manuellement, choisis **Aujourd'hui** dans Période, **Tous les états** si tu veux aussi voir les RDV déjà passés, renseigne **14:00** et **17:00**. Par défaut, les heures de début sont comparées avec bornes incluses. Coche **Inclure aussi les rendez-vous qui chevauchent la plage** pour inclure par exemple un RDV 13h30–14h15. Un RDV sans heure n'est pas inclus dans une recherche par heure.
- Un RDV sans heure de fin dont le début est atteint est marqué **Début passé**, sans supposer qu'il est terminé. Son compte à rebours s'arrête au début. Les horloges utilisent l'heure de Paris et les décalages été/hiver.
- **Réinitialiser** efface seulement les filtres (pas les rendez-vous). La sauvegarde JSON reste au format version 2 : tes anciens fichiers et tes données locales sont compatibles.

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

- **Gérer les données → Exporter JSON** : sauvegarde privée et portable. Conserve régulièrement ce fichier ; il contient les rendez-vous, les nouveaux liens d’images et les anciennes images intégrées. L’image de départ reste dans le dossier `assets/` fourni.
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

### Mise à jour du dépôt rdv

Copie le contenu de cette archive à la racine du dépôt **https://github.com/boucherba/rdv** et fais un commit vers main. Conserve ton fichier `rdv-data.js` si tu l'as personnalisé depuis l'export. Tes rendez-vous dans le stockage local du navigateur sont préservés.
