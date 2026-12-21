# Ordre des statuts unifié pour les missions de conteneur

L’ordre des statuts unifié permet à un administrateur du back-office de définir un seul classement des statuts pour tout le compte. Nomadia Delivery l’applique automatiquement à chaque mission enfant de vos conteneurs : vous ne configurez plus l’ordre des statuts de chaque type de conteneur, et chaque mission et chaque colis affichent la même liste de statuts dans le back-office et dans le portail logistique.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil administrateur qui a accès à la page **Configuration**.
* Vos expéditions voyagent dans des conteneurs, par exemple des boîtes, des cartons, des palettes et des colis. Les types de conteneurs sont listés dans **Configuration** > **Marchandises et conteneurs** > **Type de contenants**. Voir [Gérer les types de conteneurs](README.md).

![La page Type de contenants avec les types BOX, CARDBOARD, PALLET et PARCEL](../.gitbook/assets/StatusOrder_Containers_FR_001.jpg)

* Les statuts et leurs libellés sont listés dans **Configuration** > **Terminologie et libellés** > **Personnaliser les libellés de statut**.

![La page Personnaliser les libellés de statut avec la Couleur, le Statut, l’Alias et les Traductions de chaque statut](../.gitbook/assets/StatusOrder_Labels_FR_001.jpg)

## Présentation de la fonctionnalité

* **Un seul ordre des statuts pour le compte** : le panneau **Status order** (ordre des statuts), marqué **Account level** (niveau du compte), classe une seule fois les statuts pour tout le compte, par exemple **En attente**, **Réceptionné**, **À charger**, **Chargé**, **À livrer**, **Livré** et **Non livré**.
* **Statuts masqués** : le même endroit contient une liste de statuts masqués (**Hidden statuses**), pour que les statuts dont personne n’a besoin, par exemple **À visiter**, **Visité** et **Non visité**, restent hors de vue.
* **Appliqué à chaque mission enfant** : l’ordre est appliqué automatiquement à chaque mission enfant de vos conteneurs. Chaque type de conteneur affiche **Inherited, no setup** (hérité, sans configuration).
* **Aucune configuration par type de conteneur** : auparavant, chaque type de conteneur avait besoin de sa propre configuration des statuts, et un administrateur devait reprendre chaque type de conteneur, un par un, à chaque changement de l’ordre des statuts.
* **Une expérience cohérente** : chaque mission et chaque colis affichent la même liste de statuts, dans le back-office et dans le portail logistique.

![Avant : un administrateur devait modifier un par un l’ordre des statuts des types de conteneurs BOX, CARDBOARD, PALLET et PARCEL](../.gitbook/assets/StatusOrder_001.jpg)

## Définir l’ordre des statuts du compte

1. Ouvrez le panneau **Status order**, marqué **Account level**.
2. Classez les statuts dans l’ordre voulu, du premier statut d’une mission au dernier.

![Le panneau Status order au niveau du compte avec dix statuts classés et une liste Hidden statuses vide](../.gitbook/assets/StatusOrder_002.jpg)

3. Déplacez dans **Hidden statuses** les statuts dont personne n’a besoin, par exemple **À visiter**, **Visité** et **Non visité**.

![Le Status order avec sept statuts, et À visiter, Visité et Non visité dans Hidden statuses](../.gitbook/assets/StatusOrder_003.jpg)

### Résultat

L’ordre des statuts du compte est appliqué automatiquement à chaque mission enfant de vos conteneurs. Les types de conteneurs **BOX**, **CARDBOARD**, **PALLET** et **PARCEL** affichent **Inherited, no setup**.

![L’ordre des statuts du compte hérité par les missions enfants de chaque type de conteneur](../.gitbook/assets/StatusOrder_004.jpg)

## Vérifier la liste des statuts de vos missions

1. Ouvrez une mission ou un colis, dans n’importe quel type de conteneur.

### Résultat

Chaque mission et chaque colis affichent la même liste de statuts, quel que soit le type de conteneur, par exemple une mission dans une palette, une mission dans une boîte et un colis.

![La même liste de statuts pour une mission dans une palette, une mission dans une boîte et un colis](../.gitbook/assets/StatusOrder_005.jpg)

Vos utilisateurs retrouvent la même liste de statuts dans le back-office et dans le portail logistique.

![La même liste de statuts dans le back-office et dans le portail logistique](../.gitbook/assets/StatusOrder_006.jpg)

## Modifier l’ordre des statuts

1. Lorsque l’ordre change, modifiez une seule fois le **Status order** du compte.

### Résultat

Le nouvel ordre s’applique à tous les types de conteneurs en même temps. Aucun type de conteneur n’est à reprendre.

## Conseils

{% hint style="info" %}
**Masquez ce que personne n’utilise** : déplacez dans **Hidden statuses** les statuts que vos équipes n’utilisent jamais, pour que les listes de statuts restent courtes et claires pour tous.
{% endhint %}

{% hint style="info" %}
**Une modification, partout** : modifiez l’ordre des statuts à un seul endroit. La modification atteint chaque mission enfant, dans chaque type de conteneur, dans le back-office et dans le portail logistique.
{% endhint %}

## Rubriques connexes

* [Gérer les types de conteneurs](README.md)
* [Modifier un type de conteneur](edit-a-container-type.md)
* [Missions enfants de conteneur](container-child-missions.md)
* [Version d’hiver 2027](../winter-release-2027/winter-release-2027.md)
