# Périmètre d’export configurable

Le périmètre d’export configurable vous permet de choisir les colonnes à inclure dans le fichier lorsque vous exportez une liste. Dans la fenêtre **Exporter les données**, vous exportez les colonnes visibles dans le tableau, toutes les colonnes ou une configuration enregistrée, et vous pouvez ajouter, retirer et réordonner les champs avant d’exporter.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur qui a accès à la liste à exporter, par exemple la page **Missions**. Dans la nouvelle interface, cette page s’appelle **Expéditions**.
* Disposez les colonnes du tableau selon vos besoins. Voir [Filtres de colonnes de type Excel](excel-style-column-filters.md).
* Sélectionnez les lignes à exporter. L’action **Exporter** n’est disponible que lorsque des lignes sont sélectionnées.

![La page Expéditions avec trois expéditions sélectionnées et le bouton Exporter dans la barre d’outils](../../.gitbook/assets/ExportScope_FR_001.jpg)

## Présentation de la fonctionnalité

* **Fenêtre Exporter les données** : lorsque vous cliquez sur **Exporter**, une fenêtre vous permet de choisir les colonnes à inclure dans le fichier. La ligne **Lignes sélectionnées** indique le nombre de lignes exportées.
* **Colonnes visibles** : exporte les colonnes affichées dans le tableau. La liste **Champs affichés** est la liste des colonnes du fichier, de la colonne la plus à gauche à la dernière.
* **Toutes les colonnes** : exporte toutes les colonnes, y compris celles que vous avez masquées dans le tableau.
* **Configurations enregistrées** : des ensembles de colonnes nommés, par exemple **Billing** ou **DC daily report**. Chacun indique son nombre de colonnes et qui peut l’utiliser : **Moi uniquement**, **Utilisateurs internes** ou **Tout le monde**.
* **Sélection des champs** : la liste **Champs disponibles** contient les colonnes qui ne sont pas encore dans le fichier. La liste **Champs affichés** contient les colonnes du fichier. Utilisez **Ajouter** et **Retirer** pour déplacer des champs d’une liste à l’autre, recherchez un champ, filtrez par catégorie ou réordonnez les champs affichés. Cliquez sur **Réinitialiser** pour revenir à l’ensemble de colonnes d’origine.

## Ouvrir la fenêtre Exporter les données

1. Sur la page **Missions**, sélectionnez les missions à exporter.
2. Cliquez sur le bouton **Exporter** de la barre d’outils, ou cliquez sur **Actions** puis, sous **Documents & données**, sur **Exporter**.

![L’action Exporter sous Documents et données dans le menu Actions](../../.gitbook/assets/ExportScope_FR_002.jpg)

### Résultat

La fenêtre **Exporter les données** s’ouvre. Elle s’ouvre sur l’onglet ou la configuration enregistrée que vous avez utilisé en dernier. La première fois, elle s’ouvre sur l’onglet **Colonnes visibles**.

## Exporter les colonnes visibles

1. Dans la fenêtre **Exporter les données**, cliquez sur **Colonnes visibles**.
2. Si nécessaire, ajustez les champs. Sélectionnez des champs dans **Champs disponibles** et cliquez sur **Ajouter**, ou sélectionnez des champs dans **Champs affichés** et cliquez sur **Retirer**. Pour changer l’ordre des colonnes, sélectionnez des champs et utilisez les flèches à côté de la liste **Champs affichés**.
3. Cliquez sur **Exporter**.

### Résultat

Nomadia Delivery exporte les lignes sélectionnées avec les colonnes de la liste **Champs affichés**. Dans l’exemple, le fichier contient les 190 colonnes visibles.

![La fenêtre Exporter les données sur l’onglet Colonnes visibles](../../.gitbook/assets/ExportScope_FR_003.jpg)

## Exporter toutes les colonnes

1. Dans la fenêtre **Exporter les données**, cliquez sur **Toutes les colonnes**.
2. Cliquez sur **Exporter**.

### Résultat

Nomadia Delivery exporte les lignes sélectionnées avec toutes les colonnes, y compris les colonnes masquées. Dans l’exemple, le fichier contient 201 colonnes, et la liste **Champs disponibles** est vide car tous les champs sont déjà dans le fichier.

![La fenêtre Exporter les données sur l’onglet Toutes les colonnes](../../.gitbook/assets/ExportScope_FR_004.jpg)

## Exporter avec une configuration enregistrée

1. Dans la fenêtre **Exporter les données**, sous **Configurations enregistrées**, cliquez sur la configuration souhaitée, par exemple **Billing**.
2. Si nécessaire, cliquez sur la liste déroulante à côté du nom pour choisir qui peut utiliser la configuration : **Moi uniquement**, **Utilisateurs internes** ou **Tout le monde**.
3. Cliquez sur **Exporter**.

### Résultat

Nomadia Delivery exporte les lignes sélectionnées avec les colonnes de la configuration. Dans l’exemple, la configuration **Billing** contient 3 colonnes : **Succursale**, **Assigned Hub (Hub)** et **AssignedTransporttaion (Flow)**.

![La fenêtre Exporter les données avec la configuration enregistrée Billing](../../.gitbook/assets/ExportScope_FR_005.jpg)

## Le fichier exporté

Lorsque vous cliquez sur **Exporter**, Nomadia Delivery télécharge un fichier Excel nommé d’après la page, par exemple `Shipments.xlsx`. Le fichier contient une feuille. La première ligne contient les noms des colonnes, dans l’ordre de la liste **Champs affichés**, et chaque ligne sélectionnée a une ligne en dessous. Une cellule est vide lorsque l’expédition n’a pas de valeur pour cette colonne.

Dans l’exemple, la configuration **Billing** avec une expédition donne un fichier avec les colonnes **Succursale**, **Assigned Hub (Hub)** et **AssignedTransporttaion (Flow)**, et une ligne de données.

## Exporter à nouveau avec l’export rapide

L’**export rapide** répète votre dernier export sans ouvrir la fenêtre. L’action porte le nom de la configuration utilisée en dernier, par exemple **Export rapide - Billing**.

1. Sélectionnez les lignes à exporter.
2. Cliquez sur **Actions** puis, sous **Documents & données**, sur **Export rapide - Billing**.

![L’action Export rapide dans le menu Actions](../../.gitbook/assets/ExportScope_FR_008.jpg)

### Résultat

Le fichier se télécharge immédiatement, avec les colonnes de la configuration utilisée en dernier.

## Créer une configuration enregistrée

1. Dans la fenêtre **Exporter les données**, cliquez sur **Nouvelle configuration**.
2. Dans **Nom**, saisissez un nom pour la configuration.
3. Dans **Qui peut l’utiliser**, choisissez **Moi uniquement**, **Utilisateurs internes** ou **Tout le monde**.
4. Ajoutez, retirez et réordonnez les champs. La nouvelle configuration commence avec les colonnes visibles.
5. Cliquez sur **Enregistrer la configuration**.

Pour quitter sans enregistrer, cliquez sur **Annuler**.

![Une nouvelle configuration avec les champs Nom et Qui peut l’utiliser](../../.gitbook/assets/ExportScope_FR_006.jpg)

### Résultat

La configuration apparaît sous **Configurations enregistrées**. Tant qu’elle n’est pas enregistrée, elle s’affiche comme **Configuration sans titre** avec le statut **Pas encore enregistrée**.

## Modifier une configuration enregistrée

1. Dans la fenêtre **Exporter les données**, sous **Configurations enregistrées**, cliquez sur la configuration.
2. Cliquez sur l’icône en forme de crayon.
3. Modifiez le nom, ou ajoutez, retirez et réordonnez les champs.
4. Cliquez sur **Enregistrer les modifications**. Pour quitter sans enregistrer, cliquez sur **Annuler**.

![Modification de la configuration enregistrée Billing](../../.gitbook/assets/ExportScope_FR_007.jpg)

## Dupliquer ou supprimer une configuration enregistrée

1. Dans la fenêtre **Exporter les données**, sous **Configurations enregistrées**, cliquez sur la configuration.
2. Pour en faire une copie, cliquez sur l’icône de copie. Une configuration nommée **Copie de** suivi du nom d’origine s’ouvre avec les mêmes champs. Modifiez-la si vous le souhaitez, puis cliquez sur **Enregistrer la configuration**.
3. Pour supprimer la configuration, cliquez sur l’icône de corbeille, puis cliquez sur **Supprimer** lorsque Nomadia Delivery demande **Supprimer** suivi du nom et d’un point d’interrogation. Pour la conserver, cliquez sur **Annuler**.

![Le message de confirmation avant la suppression d’une configuration enregistrée](../../.gitbook/assets/ExportScope_FR_009.jpg)

### Résultat

Une copie apparaît sous **Configurations enregistrées** lorsque vous l’enregistrez. Une configuration supprimée disparaît de la liste, et la fenêtre affiche l’onglet **Colonnes visibles**.

{% hint style="info" %}
Pendant la modification d’une configuration, **Qui peut l’utiliser** s’affiche sous forme de texte et ne peut pas être changé. Modifiez-le depuis la liste déroulante à côté du nom lorsque vous n’êtes pas en cours de modification.
{% endhint %}

## Conseils

{% hint style="info" %}
**Conservez toutes les données pour les intégrations** : utilisez **Toutes les colonnes** lorsque vous chargez le fichier dans un autre système, pour qu’aucune colonne ne manque, même celles que vous avez masquées à l’écran.
{% endhint %}

{% hint style="info" %}
**Réutilisez un export récurrent** : utilisez une configuration enregistrée pour un rapport que vous exportez souvent, afin de ne pas sélectionner les champs à chaque fois. Définissez-la sur **Utilisateurs internes** ou **Tout le monde** pour la partager avec vos collègues.
{% endhint %}

## Rubriques connexes

* [Comprendre la page des missions](README.md)
* [Filtres de colonnes de type Excel](excel-style-column-filters.md)
* [Sélection d’une plage par Maj+clic](shift-click-range-selection.md)
* [Version d’hiver 2027](../../winter-release-2027/winter-release-2027.md)
