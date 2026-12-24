# Nouvelle interface des missions, des tournées et des formulaires

Les écrans Missions, Tournées et Formulaires ont été repensés sur le nouveau système de design Nomadia. Les utilisateurs du back-office bénéficient d’un design cohérent sur leurs écrans les plus utilisés : la liste des missions, le menu Actions, la tuile des tournées avec ses vues Gantt, liste, calendrier et tournée unique, l’assistant de création de mission et l’éditeur de mission. La nouvelle interface s’applique à tous les comptes, sans rien à activer.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur du back-office qui a accès à la page **Missions**.
* Rien n’est à activer : les nouveaux écrans sont disponibles dans tous les comptes.

## Présentation de la fonctionnalité

* **Liste des missions** : le tableau des missions utilise le nouveau composant de tableau. Les filtres et les couleurs de statut fonctionnent comme avant, et la sélection d’une mission active les actions groupées.
* **Menu Actions** : toutes les actions sont regroupées dans un seul menu, avec une zone de recherche, des épingles et les options **Personnaliser la liste** et **Coloration**.
* **Tuile des tournées** : entièrement reconstruite, avec quatre vues : **Gantt**, **liste**, **calendrier** (jour ou semaine) et **tournée unique**.
* **Assistant de création et éditeur de mission** : tous deux utilisent les composants du système de design pour leurs champs, leurs boutons et leurs fenêtres. Ils partagent un même moteur de validation : un champ ajouté une fois apparaît dans les deux.

![La page Missions avec une mission sélectionnée, les actions groupées activées et la tuile des tournées en vue Gantt en dessous](../.gitbook/assets/RedesignedScreens_FR_001.jpg)

## Utiliser la liste des missions et le menu Actions

1. Sur la page **Missions**, filtrez le tableau des missions comme d’habitude. Les couleurs de statut indiquent l’état de chaque mission.
2. Sélectionnez une ou plusieurs missions. Le bouton **Actions** affiche le nombre de missions sélectionnées, et les actions épinglées, comme **Affecter**, **Désaffecter**, **Réaffecter les missions**, **Optimiser**, **Exporter** et **Modification groupée**, deviennent disponibles.
3. Cliquez sur **Actions** pour ouvrir le menu Actions. Les actions sont regroupées par usage : **Optimiser**, **Affecter**, **Urgent**, **Créer & modifier**, **Regroupement & colis**, **Documents & données** et **Actions personnalisées**.
4. Pour trouver une action, tapez dans **Rechercher une action**. Pour afficher une action sous forme de bouton dans la barre d’outils, cliquez sur son épingle. Pour retirer toutes les épingles, cliquez sur **Tout désépingler**.
5. Pour modifier les colonnes ou les couleurs de la liste, cliquez sur **Personnaliser la liste** ou **Coloration** en bas du menu.

![Le menu Actions avec 6 actions épinglées, la zone Rechercher une action, les groupes d’actions, et Personnaliser la liste, Coloration et Supprimer en bas](../.gitbook/assets/RedesignedScreens_FR_002.jpg)

### Résultat

Chaque action est à un clic de la liste des missions. Pour en savoir plus sur les épingles, voir [Barre d’actions rapides](understanding-the-missions-page/quick-action-toolbar.md).

## Changer de vue dans la tuile des tournées

La tuile des tournées se trouve sous la liste des missions. Utilisez les icônes de sa barre d’outils pour changer de vue.

1. **Vue Gantt** : chaque tournée est placée sur une ligne de temps, avec son livreur, sa date et ses arrêts. C’est la vue affichée sous la liste des missions ci-dessus.
2. **Vue liste** : cliquez sur l’icône de liste pour comparer les tournées dans un tableau, avec leur **État**, leur **Date de tournée**, leur **Risque de capacité**, par exemple **Dans la capacité**, et leur **Taux de remplissage (réel)**, tournée par tournée.

   ![La tuile des tournées en vue liste avec les colonnes État, Tournée, Date de tournée, Risque de capacité et Taux de remplissage (réel)](../.gitbook/assets/RedesignedScreens_FR_003.jpg)

3. **Vue calendrier** : cliquez sur l’icône de calendrier, puis sur **Jour** pour voir une seule journée, ou sur **Semaine** pour voir toute la semaine d’un coup d’œil. Utilisez les flèches et la zone de date pour passer à un autre jour ou à une autre semaine.

   ![La tuile des tournées en vue calendrier, Semaine, avec le départ et les arrêts de chaque jour pour le livreur](../.gitbook/assets/RedesignedScreens_FR_004.jpg)

4. **Vue tournée unique** : dans la vue Gantt, double-cliquez sur une tournée, par exemple **DC North AM**, pour suivre ses arrêts : la tournée sur sa ligne de temps et un tableau des événements avec leur **Statut**, leur **Durée**, leur **Heure de départ**, leur **Heure d’arrivée** et leur **Durée de conduite**. Utilisez les flèches à côté du nom de la tournée pour passer à la tournée précédente ou suivante, et cliquez sur **Revenir** pour retrouver toutes les tournées.

   ![La vue tournée unique de DC North AM avec sa ligne de temps, les boutons Revenir et Personnaliser la liste, et le tableau des événements](../.gitbook/assets/RedesignedScreens_FR_005.jpg)

### Résultat

Vous passez de la vue d’ensemble de toutes vos tournées à la comparaison de leur capacité et de leur taux de remplissage, au calendrier et au détail d’une tournée, dans la même tuile.

## Créer une mission avec l’assistant de création

1. Dans le menu **Actions**, sous **Créer & modifier**, cliquez sur **Ajouter**. La page **Ajouter une nouvelle mission** s’ouvre.
2. À la première étape, choisissez l’**Identifiant du donneur d’ordres**, le **Sous-traitant**, le **Type de mission** et l’**Agence**, puis cliquez sur **Suivant**.

   ![La première étape d’Ajouter une nouvelle mission avec les champs Identifiant du donneur d’ordres, Sous-traitant, Type de mission et Agence, et les boutons Précédent, Suivant, Ajouter et Ajouter et imprimer](../.gitbook/assets/RedesignedScreens_FR_006.jpg)

3. Remplissez le formulaire de la mission. Ses sections, comme **Mission Information**, **Container** et **Pickup point**, dépendent de la configuration choisie en haut à droite, par exemple **Allfields**.
4. Cliquez sur **Ajouter**, ou sur **Ajouter et imprimer** pour imprimer aussi les documents de la mission. Utilisez **Précédent** pour revenir à la première étape.

   ![Le formulaire de mission d’Ajouter une nouvelle mission avec les sections Mission Information, Container et Pickup point](../.gitbook/assets/RedesignedScreens_FR_007.jpg)

### Résultat

La mission est créée. Si vous cliquez sur la flèche de retour avant de l’ajouter, la fenêtre **Retourner à la liste** vous demande de confirmer que vous voulez quitter la page sans enregistrer vos modifications : cliquez sur **Oui** pour quitter, ou sur **Non** pour rester.

![La fenêtre Retourner à la liste : Voulez-vous vraiment quitter cette page sans enregistrer vos modifications ? avec les boutons Oui et Non](../.gitbook/assets/RedesignedScreens_FR_008.jpg)

## Modifier une mission avec l’éditeur de mission

1. Dans le tableau des missions, cliquez sur l’icône de crayon d’une mission. L’éditeur de mission s’ouvre, avec le code-barres de la mission en haut.
2. Utilisez les onglets de gauche pour passer d’une partie de la mission à l’autre : **Mission**, **Items**, **Opening window**, **PoD (Photos)**, **PoD (Sign)**, **Docs**, **Ticket**, **Scan Logs** et **Modifications**.
3. Modifiez les champs nécessaires, puis enregistrez vos modifications.

![L’éditeur de mission avec le code-barres de la mission, les onglets à gauche et la section Mission Information](../.gitbook/assets/RedesignedScreens_FR_009.jpg)

### Résultat

L’éditeur de mission reprend l’assistant de création, onglets compris. Pour l’historique des modifications, voir [Historique des modifications de mission](mission-change-history.md).

## Conseils

{% hint style="info" %}
**Épinglez vos actions quotidiennes** : épinglez dans le menu Actions les actions que vous utilisez tous les jours, pour qu’elles apparaissent sous forme de boutons dans la barre d’outils de la liste des missions.
{% endhint %}

{% hint style="info" %}
**Choisissez la bonne vue des tournées** : utilisez la vue Gantt pour planifier la journée, la vue liste pour vérifier la capacité et le taux de remplissage, le calendrier pour voir la semaine de chaque livreur, et la vue tournée unique pour suivre les arrêts d’une tournée.
{% endhint %}

## Rubriques connexes

* [Missions](README.md)
* [Comprendre la page des missions](understanding-the-missions-page/README.md)
* [Barre d’actions rapides](understanding-the-missions-page/quick-action-toolbar.md)
* [Historique des modifications de mission](mission-change-history.md)
* [Dispositions de l’espace de travail](workspace-layouts.md)
* [Version d’hiver 2027](../winter-release-2027/winter-release-2027.md)
