# Modèles de colonnes d’export enregistrés

Les modèles de colonnes d’export enregistrés permettent aux planificateurs et aux répartiteurs d’enregistrer une sélection de colonnes sous forme de modèle nommé, directement depuis les paramètres d’export. Pour un rapport récurrent, vous choisissez les colonnes une seule fois, et au moment d’exporter, vous sélectionnez simplement le modèle au lieu de choisir à nouveau les colonnes parmi environ deux cents champs.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur qui a accès à la liste à exporter, par exemple la page **Missions**. Dans la nouvelle interface, cette page s’appelle **Expéditions**.
* Sélectionnez les lignes à exporter, puis cliquez sur **Exporter**. La fenêtre **Exporter les données** s’ouvre. Voir [Périmètre d’export configurable](configurable-export-scope.md).

## Présentation de la fonctionnalité

* **Configurations enregistrées** : les modèles sont listés sous **Configurations enregistrées** dans la fenêtre **Exporter les données**, par exemple **Billing**, **DC daily report** et **Subcontractor**.
* **Nombre de colonnes et utilisateurs autorisés** : chaque modèle indique son nombre de colonnes, par exemple **3 colonnes** ou **192 colonnes**, et qui peut l’utiliser : **Moi uniquement**, **Utilisateurs internes** ou **Tout le monde**.
* **Nouvelle configuration** : enregistre la sélection de colonnes comme nouveau modèle, avec un **Nom** et **Qui peut l’utiliser**.
* **Renommer, dupliquer et supprimer** : les icônes crayon, copie et corbeille à côté du nom du modèle permettent de garder votre bibliothèque organisée.

![La fenêtre Exporter les données avec la configuration enregistrée Billing sélectionnée, 3 colonnes, Moi uniquement](../../.gitbook/assets/SavedExportTemplates_FR_001.jpg)

## Enregistrer une sélection de colonnes comme modèle

1. Dans la fenêtre **Exporter les données**, cliquez sur **Nouvelle configuration**.
2. Dans **Nom**, saisissez un nom pour le modèle, par exemple **Répartition hebdomadaire**.
3. Dans **Qui peut l’utiliser**, choisissez **Moi uniquement**, **Utilisateurs internes** ou **Tout le monde**.
4. Choisissez les colonnes : sélectionnez des champs dans **Champs disponibles** et cliquez sur **Ajouter**, ou sélectionnez des champs dans **Champs affichés** et cliquez sur **Retirer**. Utilisez les flèches pour réordonner les champs affichés.
5. Cliquez sur **Enregistrer la configuration**. Pour quitter sans enregistrer, cliquez sur **Annuler**.

![Le formulaire de nouvelle configuration avec les champs Nom et Qui peut l’utiliser, et Configuration sans titre Pas encore enregistrée dans la liste](../../.gitbook/assets/SavedExportTemplates_FR_003.jpg)

### Résultat

Le modèle apparaît sous **Configurations enregistrées**, avec son nombre de colonnes et qui peut l’utiliser.

## Exporter avec un modèle

1. Sélectionnez les lignes, puis cliquez sur **Exporter**.
2. Dans la fenêtre **Exporter les données**, sous **Configurations enregistrées**, cliquez sur le modèle, par exemple **DC daily report**.
3. Cliquez sur **Exporter**.

![La configuration enregistrée DC daily report avec 192 colonnes, pour les utilisateurs internes](../../.gitbook/assets/SavedExportTemplates_FR_002.jpg)

### Résultat

Le fichier contient les colonnes du modèle, dans l’ordre du modèle. Vous changez de modèle en un clic, par exemple **Billing** avec 3 colonnes pour la facturation, ou **DC daily report** avec 192 colonnes pour un rapport quotidien complet du dépôt.

## Renommer ou supprimer un modèle

1. Sous **Configurations enregistrées**, cliquez sur le modèle.
2. Pour le renommer ou modifier ses colonnes, cliquez sur l’icône crayon, faites vos modifications, puis cliquez sur **Enregistrer les modifications**.
3. Pour le supprimer, cliquez sur l’icône corbeille, puis confirmez avec **Supprimer**.

Pour toutes les options, y compris la duplication d’un modèle, voir [Périmètre d’export configurable](configurable-export-scope.md).

## Conseils

{% hint style="info" %}
**Un modèle pour chaque rapport récurrent** : créez un modèle pour chaque rapport que vous exportez régulièrement, pour que chaque export ait les mêmes colonnes et qu’aucune ne soit oubliée.
{% endhint %}

{% hint style="info" %}
**Partagez les modèles de l’équipe** : réglez **Qui peut l’utiliser** sur **Utilisateurs internes** pour les rapports que toute votre équipe exporte, et gardez **Moi uniquement** pour vos modèles personnels.
{% endhint %}

## Rubriques connexes

* [Périmètre d’export configurable](configurable-export-scope.md)
* [Comprendre la page des missions](README.md)
* [Version d’hiver 2027](../../winter-release-2027/winter-release-2027.md)
