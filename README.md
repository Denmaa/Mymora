Mymora
Ce que fait l’application

Mymora est un journal de bord. La version web d’essai (app.html) permet de noter ce qu’on a fait, de voir sa journée heure par heure et d’obtenir un récap simple. Les données restent dans le navigateur de l’utilisateur.

L’ouvrir sur un poste

Ouvrir index.html ou app.html dans un navigateur. Aucune installation. mymora.css doit rester dans le même dossier : c'est le design system commun aux trois pages.

Mise en ligne

GitHub Pages sert le dépôt tel quel, à https://mymora.xyz. Un git push sur main suffit ; la mise à jour prend une à deux minutes (onglet Actions). Le domaine est défini par le fichier CNAME.

Données des utilisateurs

Dans localStorage, clé « mymora:v1 », sur l’appareil uniquement. Export JSON disponible dans l’application, et import du même fichier (bouton « Importer (JSON) ») pour retrouver son journal sur un autre appareil : les entrées déjà présentes sont gardées, les doublons (même identifiant, ou même jour + heure + texte) sont ignorés, donc importer deux fois le même fichier ne change rien. Aucun serveur Mymora.

Paiement

Lien de paiement Stripe (actuellement en environnement de test), placé derrière le bouton de la section « Accès anticipé » de index.html. Aucune clé dans le dépôt. La page de remerciement est merci.html.

Modifications probables
Changer le prix ou le lien : section #tarif de index.html.
Changer les couleurs, polices, espacements : mymora.css, section 1 « Tokens » (valable pour toutes les pages).
Changer les textes : index.html.
Modifier l’app : app.html.
Version 2
Webhook Stripe : n’ouvrir l’app qu’aux abonnés (demande un serveur et un secret).
Récap généré par IA (demande une clé API saisie par l’utilisateur).
Mode vocal.
Notifications et application mobile.