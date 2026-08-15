MA LISE — mise en ligne
=======================

1. Va sur https://app.netlify.com/drop  (aucun compte requis pour tester)
2. Glisse-dépose ce dossier entier (index.html + medias/) dans la page.
3. Tu obtiens un lien du type https://xxxx.netlify.app — c'est celui que tu envoies.
   (Dans "Site configuration > Change site name" tu peux le renommer, ex. ma-lise.netlify.app)

Alternative Vercel : https://vercel.com/new  >  "Deploy" > glisser le dossier.

Poids total : ~39 Mo. Les vidéos ne se chargent qu'au clic, donc l'ouverture est rapide
même en 4G. Les photos se chargent au fur et à mesure du scroll.

À vérifier avant d'envoyer
--------------------------
- La date de la rentrée : dans index.html, cherche DATE_RENTREE (2026-09-01).
- Les légendes des photos : cherche "const LOTS" et modifie le texte après l: "..."
- Pour remplacer/ajouter une image : dépose le fichier dans medias/ et ajoute une ligne
  dans le lot correspondant.
