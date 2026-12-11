# Essais locaux de NOVACLEAN

Le navigateur Chromium a ouvert chaque page directement depuis le dossier du projet, avec JavaScript activé.

| Essai | Résultat observé |
| --- | --- |
| Accueil, Services et tarifs, Contact à 320, 390, 768, 1 024 et 1 440 px | Aucun débordement horizontal du document dans les 15 cas. |
| Ressources | Toutes les images se chargent. Les liens locaux pointent vers des fichiers existants et la cible de « Voir les tarifs » existe. |
| Choix des trois forfaits | Chaque bouton ouvre Contact avec le bon forfait. |
| Nom manquant ou courriel incomplet | La confirmation reste masquée. |
| Nom et courriel fictifs valides | Une confirmation locale apparaît. Modifier le forfait la masque. |

Ces résultats concernent la copie locale révisée. Après mise en ligne, ouvrir le lien GitHub Pages dans une fenêtre privée et refaire le parcours. Vérifier le chargement des images, les liens et le nom du forfait. Aucun service de réception de courriels n’est prévu dans cette simulation.
