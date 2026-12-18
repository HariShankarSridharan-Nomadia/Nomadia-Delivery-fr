# Périmètre d’export configurable

Le périmètre d’export configurable vous permet de choisir les colonnes à inclure dans le fichier lorsque vous exportez une liste. Vous exportez uniquement les colonnes visibles dans le tableau, ou l’ensemble complet des données avec les colonnes masquées, et Nomadia Delivery mémorise votre choix pour le prochain export.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur qui a accès à la liste à exporter, par exemple la page **Missions**.
* Disposez les colonnes du tableau selon vos besoins. Voir [Filtres de colonnes de type Excel](excel-style-column-filters.md).
* Sélectionnez les lignes à exporter. L’action **Exporter** du menu **Actions**, sous **Documents & données**, n’est disponible que lorsque des lignes sont sélectionnées.

![Le menu Actions de la page Missions avec l’action Exporter sous Documents et données](../../.gitbook/assets/ExportScope_Actions_FR_001.jpg)

## Présentation de la fonctionnalité

* **Fenêtre Export missions** : lorsque vous cliquez sur **Exporter**, une fenêtre vous demande quelles colonnes inclure dans le fichier.
* **Visible columns only** (colonnes visibles uniquement) : exporte uniquement les colonnes affichées dans le tableau, par exemple **The 5 columns shown in the table**. Le fichier correspond à votre écran, colonne par colonne.
* **Full export** (export complet) : exporte toutes les colonnes, y compris celles que vous avez masquées, par exemple **All 14 columns, including hidden ones**.
* **Choix mémorisé** : Nomadia Delivery mémorise votre dernier choix pour chaque type d’objet, par exemple **Full export** pour les missions et **Visible columns only** pour les retours. La fois suivante, votre préférence est déjà sélectionnée.
* **Listes concernées** : le périmètre d’export fonctionne pour les **Missions**, les **Retours**, la **Réalisation**, les **Donneurs d’ordres**, les **Sous-traitants**, les **Utilisateurs**, les **Carnets d’adresses**, les **Points relais** et les **Zones**, dans Nomadia Delivery et dans TourSolver.

![La fenêtre Export missions avec Visible columns only et Full export](../../.gitbook/assets/ExportScope_001.jpg)

## Exporter uniquement les colonnes visibles

1. Sur la page **Missions**, sélectionnez les missions à exporter.
2. Cliquez sur **Actions**, puis, sous **Documents & données**, cliquez sur **Exporter**.

![L’action Export dans le menu Actions, avec trois missions sélectionnées](../../.gitbook/assets/ExportScope_002.jpg)

3. Dans la fenêtre **Export missions**, sélectionnez **Visible columns only**.
4. Cliquez sur **Export**.

### Résultat

Le fichier, par exemple **missions-export.csv**, contient les mêmes colonnes que votre tableau.

![Le fichier d’export avec les mêmes 5 colonnes que le tableau](../../.gitbook/assets/ExportScope_003.jpg)

## Exporter l’ensemble complet des données

1. Sélectionnez les missions, cliquez sur **Actions**, puis sur **Exporter**.
2. Dans la fenêtre **Export missions**, sélectionnez **Full export**.
3. Cliquez sur **Export**.

### Résultat

Le fichier contient toutes les colonnes, y compris celles qui sont masquées dans le tableau, par exemple **Sub-status**, **Customer**, **Address**, **City**, **Postcode**, **Time window**, **Weight (kg)**, **Parcels** et **Deliverer**.

![Le fichier d’export avec les 14 colonnes, les colonnes masquées étant mises en évidence](../../.gitbook/assets/ExportScope_004.jpg)

## Exporter à nouveau avec votre choix enregistré

1. La prochaine fois que vous exportez des missions, cliquez sur **Actions**, puis sur **Exporter**.

### Résultat

La fenêtre **Export missions** s’ouvre avec votre dernier choix déjà sélectionné, par exemple **Full export**. Cliquez sur **Export** pour télécharger le fichier, sans aucun réglage.

![La fenêtre Export missions avec Full export déjà sélectionné](../../.gitbook/assets/ExportScope_005.jpg)

## Conseils

{% hint style="info" %}
**Partagez un fichier ciblé** : utilisez **Visible columns only** lorsque vous envoyez un fichier à un collègue, pour qu’il ne contienne que les colonnes utiles à la tâche en cours.
{% endhint %}

{% hint style="info" %}
**Conservez toutes les données pour les intégrations** : utilisez **Full export** lorsque vous chargez le fichier dans un autre système, pour qu’aucune colonne ne manque, même celles que vous avez masquées à l’écran.
{% endhint %}

## Rubriques connexes

* [Comprendre la page des missions](README.md)
* [Filtres de colonnes de type Excel](excel-style-column-filters.md)
* [Sélection d’une plage par Maj+clic](shift-click-range-selection.md)
* [Version d’hiver 2027](../../winter-release-2027/winter-release-2027.md)
