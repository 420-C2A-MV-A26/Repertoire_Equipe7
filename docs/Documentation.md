# NOVACLEAN

Projet de Contenu Web (420-C2A) au Cégep Marie-Victorin. NOVACLEAN est une entreprise fictive de nettoyage résidentiel et commercial à Montréal et dans les environs. Le site présente les services et simule une demande de soumission. Les tarifs, les coordonnées et les horaires sont fictifs.

## Objectif et public

Une famille qui déménage cherche un nettoyage ponctuel. Une PME peut avoir besoin d’un entretien de bureaux chaque semaine. Pour ces deux publics, le site doit expliquer les prestations, donner un prix de départ et faciliter la demande de soumission.

## Parcours du visiteur

| Page | Décision du visiteur |
| --- | --- |
| [Accueil](../index.html) | Découvrir les quatre services ou passer directement au formulaire. |
| [Services et tarifs](../services.html) | Comparer les prestations et choisir Essentiel (89 $), Confort (149 $) ou Intégral (229 $). Ces prix de départ sont en dollars canadiens. |
| [Contact](../contact.html) | Vérifier le forfait, choisir le type de nettoyage et décrire ses besoins. |

## Réalisation

1. Définir les utilisateurs, leurs besoins et l’objectif du site. Organiser les tâches dans le tableau Kanban de GitHub Projects et les regrouper par jalon.
2. Préparer l’identité visuelle et les maquettes Figma. Reprendre la navigation et les boutons sur les trois pages.
3. Rédiger les descriptions et les tarifs. Organiser le logo, la photographie et les quatre pictogrammes dans le dossier images.
4. Construire les pages en HTML, partager leur style dans style.css et gérer le choix du forfait dans script.js.
5. Vérifier les liens, les images, l’affichage et la validation du formulaire en local. Voir le [compte rendu des essais](Tests.md).

## Charte graphique et choix éditoriaux

Les titres vert foncé (#16352B) structurent la lecture. Le vert (#11754F) distingue les liens et les boutons. Le fond blanc et le vert pâle (#F4F8F6) séparent les sections. Les pictogrammes et les angles arrondis reprennent le style de la maquette. Le navigateur utilise Poppins pour les titres si elle est disponible, sinon Arial. Le texte courant utilise Arial ou Helvetica. Le projet fonctionne sans téléchargement de police.

Le site vouvoie le lecteur. Les boutons annoncent leur action, par exemple « Découvrir nos services ». Les forfaits détaillent les tâches comprises et la mention « À partir de » distingue une estimation du prix final. La [charte et les textes des trois pages](Contenus.md) accompagnent le code.

## Utilisation de l’intelligence artificielle

ChatGPT a aidé à préparer les consignes pour Figma, à rédiger les contenus et à produire puis corriger le HTML, le CSS et le JavaScript. La préparation des maquettes s’est faite page par page en précisant le public, les éléments à inclure et les choix visuels à conserver.

### Consignes conservées

- [Accueil](NOVACLEAN_Prompt_Figma.pdf)
- [Services et tarifs](NOVACLEAN_Prompt_Figma_Services_Tarifs.pdf)
- [Contact](NOVACLEAN_Prompt_Figma_Contact.pdf) et [consignes complémentaires](NOVACLEAN_Page_Contact_Figma.pdf)

Ces PDF contiennent les consignes préparées pour les maquettes. Les fichiers disponibles ne conservent pas le texte exact de toutes les demandes de programmation. En résumé, le travail consistait à intégrer les maquettes en HTML, CSS et JavaScript, à ajouter la page Contact et à relier les trois pages dans un dossier utilisable hors ligne.

### Corrections apportées au prototype

- Les trois boutons de forfait ouvraient la même page sans préciser le choix. Chaque lien indique maintenant le forfait, par exemple contact.html?forfait=confort. Le visiteur peut modifier sa sélection et la confirmation reprend le nom du forfait.
- Sur petit écran, les forfaits et les champs passent sur une colonne. Le menu peut revenir à la ligne et la navigation au clavier affiche un contour de sélection.
- Le bouton « Valider ma demande » et le message de confirmation expliquent le caractère simulé du formulaire. JavaScript empêche l’envoi. Aucun serveur ne reçoit la demande.

## Essai local

Extraire le dossier au complet puis ouvrir index.html dans un navigateur avec JavaScript activé. Pour tester la version de démonstration, choisir Confort et saisir uniquement des données fictives. Pour GitHub Pages, conserver index.html à la racine avec les deux autres pages, les dossiers images et docs, style.css et script.js.

## Sources

- Documents de conception de l’équipe, « Réfléchir à son projet NOVACLEAN » et « Étape 02 — Charte graphique / Étape 03 — Contenus textuels ».
- L’aperçu Figma du projet fournit le logo et la photographie, selon le README initial. Les pictogrammes residentiel.png, commercial.png, profondeur.png et demenagement.png proviennent de l’archive de travail NOVACLEAN_A_EXTRAIRE.zip. Les fichiers ne précisent pas les auteurs ni les licences d’origine des visuels. Vérifier ces droits avant une diffusion publique.
- Cégep Marie-Victorin, [étapes du projet](https://cegepmv.github.io/420-C2A/projetweb/etapesprojet/index.html), [GitHub Projects](https://cegepmv.github.io/420-C2A/projetweb/githubprojects/index.html) et [publication du site](https://cegepmv.github.io/420-C2A/projetweb/connectergitvscode/index.html).

## État de la remise

Le site a été synchronisé avec le dépôt officiel de l’équipe 7. Le Kanban et les jalons ont été terminés selon la vérification de l’équipe. GitHub Pages est bloqué sur le dépôt privé du cégep. Une démonstration locale reste possible.
