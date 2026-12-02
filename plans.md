# Plan de la version 1

## Ce qu’on construit
Une page web (app.html) où l’on saisit ce qu’on a fait et où l’on voit sa
journée heure par heure, avec un récap simple. Les données restent sur l’appareil.

## Maintenant / Plus tard / Suppositions
Maintenant : saisie, journée par heure, récap calculé, sauvegarde, suppression, export.
Plus tard : voix, récap par IA (demande une clé API), notifications, appli mobile.
Suppositions : le client accepte une version web sans notifications ;
l’export JSON suffit comme sauvegarde ; [À COMPLÉTER].

## Écrans
Un seul écran : saisie, journée, récap, gestion des données.

## Approche technique
Un fichier HTML. Tout se passe dans le navigateur, les entrées sont dans localStorage.

## Difficulté
Simple. Point délicat : le stockage peut être bloqué (navigation privée).

## Ce dont j’ai besoin
Aucun nouveau compte pour l’app. Un compte Stripe (test) pour la partie 2.

## Étapes et contrôles
1. Saisie. Contrôle : « 15h courses » apparaît à 15h.
2. Journée par heure. Contrôle : lisible à 375 px, sans défilement horizontal.
3. Sauvegarde. Contrôle : je ferme l’onglet, je rouvre, tout est là.
4. Suppression et export. Contrôle : écran vide explicite, export téléchargé.
5. Liens index ↔ app. Contrôle : chaque bouton mène au bon endroit.