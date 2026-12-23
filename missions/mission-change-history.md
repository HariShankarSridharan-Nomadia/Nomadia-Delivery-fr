# Historique des modifications de mission

Lorsqu’une livraison est remise en question, vous devez savoir ce qui a changé, quand, et qui l’a modifié. L’onglet **Modifications** de la fiche d’expédition d’une mission affiche tout l’historique des modifications de la mission : qui a fait chaque modification, quand, depuis où, et la valeur de chaque champ avant et après. Ainsi, lorsqu’un client demande pourquoi sa livraison a été déplacée, vous pouvez le vérifier vous-même en quelques instants, et exporter l’historique.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur qui peut ouvrir les missions de la page **Missions**. Dans la nouvelle interface, cette page s’appelle **Expéditions**, et l’historique emploie le mot *expédition*.
* Repérez la mission que vous voulez vérifier, par exemple grâce à son numéro d’expédition.

## Présentation de la fonctionnalité

* **Onglet Modifications** : le dernier onglet de la fiche d’expédition. Il liste les modifications de la mission, de la plus récente à la plus ancienne, regroupées par jour.
* **En-tête de l’entrée** : chaque entrée indique qui a fait la modification, l’heure et la source, par exemple **Transporter Sarah a modifié 1 champ, 7:14 PM · via Back-office**. Un badge **Modifié** signale une modification, et un badge **Créé** signale la création de la mission.
* **Avant et après** : sous l’en-tête, chaque champ modifié est listé avec sa valeur **Avant** et **Après**. Une valeur vide s’affiche **Non renseigné**.
* **Modifications regroupées** : lorsque vous modifiez plusieurs champs en un seul enregistrement, ils restent ensemble dans une seule entrée, pour que l’historique se lise facilement.
* **Champs personnalisés** : vos champs personnalisés sont aussi suivis, juste à côté des champs standard.
* **Source** : la source indique comment la modification a eu lieu : dans le back-office, par scan, par import, via l’API, par modification groupée ou sur mobile.
* **Valeurs à la création** : l’entrée **Créé** liste la valeur de chaque champ à la création de la mission.
* **Exporter** : exporte l’historique des modifications de la mission.

## Ouvrir l’historique des modifications d’une mission

1. Sur la page **Missions** (**Expéditions** dans la nouvelle interface), cliquez sur l’icône en forme de crayon de la mission pour ouvrir sa fiche d’expédition.

![La fiche d’expédition d’une mission, avec l’onglet Modifications en bas de la liste des onglets](../.gitbook/assets/MissionHistory_FR_001.jpg)

2. Dans la liste des onglets à gauche, cliquez sur **Modifications**.

### Résultat

L’onglet **Modifications** s’ouvre avec l’historique de la mission, sous la date de chaque jour. Dans l’exemple, **Transporter Sarah a modifié 1 champ** à 7:14 PM via le back-office : le champ **Chauffeur affecté** est passé de **Non renseigné** à **User1 Albert**.

![L’onglet Modifications avec les entrées de la mission et les valeurs avant et après du champ Chauffeur affecté](../.gitbook/assets/MissionHistory_FR_002.jpg)

## Lire une entrée

1. Dans l’en-tête de l’entrée, vérifiez qui a fait la modification, l’heure et la source après **via**.
2. Sous **Champ**, **Avant** et **Après**, vérifiez la valeur de chaque champ modifié avant et après la modification.

Lorsque vous modifiez plusieurs champs en un seul enregistrement, ils apparaissent ensemble dans une seule entrée, par exemple **a modifié 5 champs**. Les champs personnalisés apparaissent avec les champs standard, avec la mention **Champ personnalisé** au-dessus de leur nom. Les champs du point de livraison apparaissent avec la mention du point de livraison au-dessus de leur nom.

![Illustration d’une entrée avec cinq champs modifiés en un seul enregistrement, dont le champ personnalisé Chaîne du froid](../.gitbook/assets/MissionHistory_FR_004.jpg)

## Savoir d’où vient une modification

1. Dans l’en-tête de l’entrée, vérifiez la source après **via**.

| Source | Comment la modification a eu lieu |
| ------ | --------------------------------- |
| **Back-office** | Un utilisateur a modifié la mission dans le back-office. |
| **Scan** | Un chauffeur a scanné un colis, par exemple au chargement. |
| **Import** | La mission a été mise à jour par un import de fichier. |
| **API** | Un système externe a mis à jour la mission via l’API. |
| **Modification groupée** | Un utilisateur a modifié plusieurs missions en une fois avec **Modification groupée**. |
| **Mobile** | Un chauffeur a mis à jour la mission dans l’application mobile, par exemple à la livraison. |

![Illustration d’une entrée pour chaque source : Back-office, Scan, Import, API, Modification groupée et Mobile](../.gitbook/assets/MissionHistory_FR_005.jpg)

{% hint style="info" %}
**Les modifications faites par des personnes** : les optimisations et les recalculs de l’heure d’arrivée (ETA) sont faits automatiquement par le système et ne figurent pas dans l’historique, pour que vous voyiez les modifications faites par des personnes.
{% endhint %}

![Illustration de ce qui ne figure pas dans l’historique (optimisations et recalculs d’ETA) et de ce qui y figure](../.gitbook/assets/MissionHistory_FR_006.jpg)

## Vérifier les valeurs à la création

1. Faites défiler jusqu’à l’entrée **Créé**, en bas de l’historique.
2. Sous **Valeurs à la création**, vérifiez la valeur de chaque champ à la création de la mission, par exemple l’adresse de livraison, la ville et le code postal.

![L’entrée Créé avec les valeurs à la création de la mission](../.gitbook/assets/MissionHistory_FR_003.jpg)

## Exporter l’historique des modifications

1. En haut de l’onglet **Modifications**, cliquez sur **Exporter**.

### Résultat

L’historique des modifications de la mission est exporté, pour que vous puissiez le partager, par exemple avec un client qui demande pourquoi sa livraison a été déplacée.

## Conseils

{% hint style="info" %}
**Répondre rapidement à un client** : lorsqu’un client demande pourquoi sa livraison a été déplacée, ouvrez l’onglet **Modifications** et cherchez la modification du champ **Date de livraison demandée** ou **Chauffeur affecté**. L’entrée vous indique qui l’a modifié, quand et comment.
{% endhint %}

{% hint style="info" %}
**Utiliser le journal de la mission pour les événements d’exécution** : l’onglet **Modifications** affiche les modifications des données de la mission. Pour les événements de livraison comme le chargement, la livraison, les signatures et les photos, utilisez les [Journaux des missions](journaux-des-missions.md).
{% endhint %}

## Rubriques connexes

* [Missions](README.md)
* [Journaux des missions](journaux-des-missions.md)
* [Protection contre les modifications simultanées des missions](mission-concurrent-edit-guard.md)
* [Nouvelle interface des missions, des tournées et des formulaires](redesigned-missions-routes-and-forms.md)
* [Afficher les informations d’une mission](understanding-the-missions-page/view-a-mission-information.md)
* [Version d’hiver 2027](../winter-release-2027/winter-release-2027.md)
