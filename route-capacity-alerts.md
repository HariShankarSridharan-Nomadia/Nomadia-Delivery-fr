# Alertes de capacité des tournées

Les alertes de capacité des tournées aident les planificateurs à vérifier que chaque véhicule peut transporter sa tournée, avant le dispatch. La table des tournées affiche un risque de capacité en couleur et les taux de remplissage de chaque tournée, en poids et en volume. Les administrateurs définissent une règle dans **Gestion des seuils d’alerte**, et quand les quantités des missions d’une tournée dépassent le seuil, une alerte arrive dans le panneau **Alertes** avec les chiffres exacts. Vous repérez les surcharges avant qu’elles ne quittent le dépôt.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur qui a accès à la page **Missions**.
* Pour définir la règle d’alerte, utilisez un profil utilisateur qui a accès à **Configuration**.
* Vérifiez que vos véhicules ont une capacité et que vos missions ont des quantités, comme un poids et un volume.

## Présentation de la fonctionnalité

* **Risque de capacité** : une colonne en couleur de la table des tournées : un **Proche de la limite** orange, ou un **Dans la capacité** vert.
* **Taux de remplissage** : **Taux de remplissage (réel)** et **Taux de remplissage (prévu)** indiquent la charge de chaque tournée, en poids et en volume, par exemple 90 % sur une tournée et 30 % sur une autre.
* **Totaux par tournée** : les colonnes **Total Weight** et **Total Volume** indiquent les quantités de chaque tournée.
* **Alerte Dépassement de capacité** : une règle qui se déclenche quand le total des quantités des missions d’une tournée dépasse un pourcentage de la capacité de son véhicule, par exemple 80 %, et qui notifie les profils utilisateur choisis.
* **Panneau Alertes** : les alertes déclenchées, avec la tournée, le pourcentage atteint, et le poids et le volume par rapport à la capacité.

![La table des tournées en vue liste avec la colonne Risque de capacité : Proche de la limite pour OverCapacity et Dans la capacité pour New trip 1](.gitbook/assets/RouteCapacityAlerts_FR_001.jpg)

## Vérifier la capacité de vos tournées

1. Sur la page **Missions**, dans la tuile des tournées, cliquez sur l’icône de liste pour afficher la table des tournées.
2. Lisez la colonne **Risque de capacité**. Par exemple, la tournée **OverCapacity** affiche un **Proche de la limite** orange, et **New trip 1** est vert, **Dans la capacité**.
3. Faites défiler vers la droite pour lire **Taux de remplissage (réel)** et **Taux de remplissage (prévu)**, en poids (Q1) et en volume (Q2). Par exemple, 90 % sur une tournée, 30 % sur l’autre.

   ![Les colonnes Taux de remplissage (réel) et Taux de remplissage (prévu) avec 90 % pour une tournée et 30 % pour l’autre, en poids et en volume](.gitbook/assets/RouteCapacityAlerts_FR_002.jpg)

4. Faites défiler encore vers la droite pour les totaux par tournée dans les colonnes **Total Weight** et **Total Volume**, par exemple 900 en poids et en volume sur une tournée, et 300 sur la suivante.

![Les colonnes Total Weight et Total Volume avec 900 et 300](.gitbook/assets/RouteCapacityAlerts_FR_003.jpg)

### Résultat

Vous voyez d’un coup d’œil quelles tournées approchent de la limite de leur véhicule, avant de les lancer.

## Définir l’alerte Dépassement de capacité

1. Allez dans **Configuration** > **Alertes et notifications** > **Gestion des seuils d’alerte**.
2. Dans l’alerte **Dépassement de capacité** (catégorie **Conducteur/Véhicule**), réglez le **Seuil**, par exemple **80** %, et la **Condition**, par exemple **>**. L’alerte se déclenche quand le total des quantités des missions d’une tournée dépasse ce pourcentage de la capacité de son véhicule.
3. Dans **Profils cibles**, choisissez qui est notifié, par exemple **WebUser**.
4. Pour faire remonter l’alerte à l’agence, activez **Escalade d’agence**.
5. Enregistrez vos modifications.

![L’alerte Dépassement de capacité avec le seuil 80 %, la condition >, la cible de base et le profil cible WebUser](.gitbook/assets/RouteCapacityAlerts_FR_004.jpg)

Si l’alerte n’est pas encore dans la liste, cliquez sur **Ajouter une alerte**, recherchez **capacité**, sélectionnez **Dépassement de capacité**, puis cliquez sur **Enregistrer**.

![La fenêtre Créer une alerte avec la recherche capacité et l’alerte Dépassement de capacité sélectionnée](.gitbook/assets/RouteCapacityAlerts_FR_005.jpg)

### Résultat

La ligne sous l’alerte résume la règle, par exemple : le système d’alerte déclenche une notification quand **Dépassement de capacité est > 80%**.

## Lire les alertes déclenchées

1. Cliquez sur **Alertes** en haut de la page.
2. Dans l’onglet **Alerte non traitée**, repérez les alertes de type **Dépassement de capacité**.
3. Lisez la **Description**. Par exemple, l’alerte de la tournée **OverCapacity** a relevé 120 % de la capacité du véhicule : un poids de 1 200 pour une capacité de 1 000.

![Le panneau Alertes avec une alerte Dépassement de capacité : User2 Smith sur OverCapacity a atteint 120 % de la capacité du véhicule, Weight 1 200 / 1 000, Volume 1 200 / 1 000](.gitbook/assets/RouteCapacityAlerts_FR_006.jpg)

### Résultat

L’alerte indique au planificateur exactement quoi corriger : quelle tournée, de combien, et sur quelle quantité.

## Conseils

{% hint style="info" %}
**Fixez le seuil sous 100 %** : un seuil comme 80 % vous prévient quand il est encore temps de déplacer des missions vers une autre tournée, avant qu’un véhicule ne soit surchargé.
{% endhint %}

{% hint style="info" %}
**Notifiez les bonnes personnes** : choisissez comme profils cibles les planificateurs qui construisent les tournées, et activez **Escalade d’agence** si l’agence doit aussi être informée.
{% endhint %}

## Rubriques connexes

* [Gestion des alertes](alertmanagement.md)
* [Nouvelle interface des missions, des tournées et des formulaires](missions/redesigned-missions-routes-and-forms.md)
* [Contrôle de distance par géorepérage et congestion horaire](geofence-distance-check-and-hourly-congestion.md)
* [Version d’hiver 2027](winter-release-2027/winter-release-2027.md)
