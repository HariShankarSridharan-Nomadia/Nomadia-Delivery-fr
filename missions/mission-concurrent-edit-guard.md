# Protection contre les modifications simultanées des missions

La protection contre les modifications simultanées protège votre travail lorsque plusieurs personnes utilisent la même mission en même temps. Lorsque vous enregistrez une mission qu’un autre utilisateur ou processus a modifiée depuis que vous l’avez ouverte, Nomadia Delivery vous montre ce qui a changé et vous permet de charger la dernière version, afin qu’aucune modification ne soit perdue ou écrasée sans que vous le sachiez.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur qui peut modifier les missions sur la page **Missions**. Dans la nouvelle interface, cette page s’appelle **Expéditions**, et la fenêtre utilise le mot *expédition*.
* Ouvrez la mission que vous souhaitez modifier. Les dispatcheurs et les planificateurs travaillent souvent sur les mêmes missions en même temps : la protection est utile dès que plusieurs personnes modifient une mission.

## Présentation de la fonctionnalité

* **Contrôle à l’enregistrement** : lorsque vous cliquez sur **Enregistrer**, Nomadia Delivery vérifie si la mission a changé depuis que vous l’avez ouverte.
* **Fenêtre Expédition modifiée** : si c’est le cas, la fenêtre **Expédition modifiée** explique qu’un autre utilisateur ou processus a modifié la mission depuis son ouverture. Elle liste chaque champ modifié, avec la **Valeur à l’ouverture**, la valeur **Maintenant** enregistrée sur le serveur et **Votre valeur non enregistrée**.
* **Charger et réappliquer la sélection** : charge la dernière version et réapplique vos modifications non enregistrées pour les champs que vous laissez cochés. Le nombre entre parenthèses est le nombre de champs sélectionnés.
* **Charger la dernière version** : charge la dernière version sans réappliquer vos modifications non enregistrées.
* **Sélection des champs** : chaque champ de la liste a une case à cocher, ce qui vous permet de choisir les valeurs non enregistrées qui remplacent les valeurs enregistrées. Vos valeurs marquées d’un crayon remplacent les valeurs enregistrées si vous réappliquez vos modifications.

## Enregistrer une mission qu’un collègue a modifiée

Dans cet exemple, vous ouvrez une mission dont le champ **Conteneur de stockage** est vide. Pendant ce temps, un collègue sélectionne le conteneur de stockage **PAL-2026-001** sur la même mission et l’enregistre.

![Le formulaire de la mission tel que vous l’avez ouvert, avec le champ Conteneur de stockage vide](../.gitbook/assets/ConcurrentEditGuard_FR_001.jpg)

![La même mission dans la session de votre collègue, avec PAL-2026-001 dans le champ Conteneur de stockage](../.gitbook/assets/ConcurrentEditGuard_FR_002.jpg)

1. Dans votre propre formulaire, toujours ouvert sur la version précédente, modifiez le champ **Conteneur de stockage**, par exemple en **001**.
2. Cliquez sur **Enregistrer**.

### Résultat

Nomadia Delivery détecte que la mission a changé depuis que vous l’avez ouverte, et la fenêtre **Expédition modifiée** s’ouvre. Dans l’exemple, le champ **Conteneur de stockage** était vide à l’ouverture et vaut maintenant **PAL-2026-001**. Le champ **Type de contenant** a aussi changé, pour **Palette**, à cause du conteneur de votre collègue. Votre valeur non enregistrée est **001**.

![La fenêtre Expédition modifiée avec les champs modifiés et les boutons Charger et réappliquer la sélection et Charger la dernière version](../.gitbook/assets/ConcurrentEditGuard_FR_003.jpg)

## Charger la dernière version et réappliquer vos modifications

1. Dans la fenêtre **Expédition modifiée**, laissez cochée la case de chaque champ pour lequel vous souhaitez conserver votre valeur non enregistrée.
2. Cliquez sur **Charger et réappliquer la sélection**.

### Résultat

La fenêtre se ferme, et le formulaire affiche la dernière version de la mission, avec la modification de votre collègue, par exemple le type de contenant **Palette**. Votre valeur sélectionnée, par exemple **001**, est de nouveau appliquée dans le formulaire mais n’est pas encore enregistrée.

![Le formulaire de la mission après le rechargement, avec le type de contenant Palette et votre valeur 001 réappliquée](../.gitbook/assets/ConcurrentEditGuard_FR_004.jpg)

3. Vérifiez le formulaire, puis cliquez sur **Enregistrer** pour enregistrer la mission.

## Charger la dernière version sans vos modifications

1. Dans la fenêtre **Expédition modifiée**, cliquez sur **Charger la dernière version**.

### Résultat

Le formulaire affiche la dernière version de la mission, telle que votre collègue l’a enregistrée. Vos valeurs non enregistrées ne sont pas réappliquées.

## Conseils

{% hint style="info" %}
**Le contrôle a lieu à l’enregistrement** : Nomadia Delivery vérifie la mission lorsque vous cliquez sur **Enregistrer**. Votre formulaire ouvert n’est pas actualisé en arrière-plan : une modification enregistrée par un collègue apparaît lorsque vous chargez la dernière version.
{% endhint %}

{% hint style="info" %}
**Ne conservez que les valeurs voulues** : décochez la case d’un champ lorsque vous préférez la valeur enregistrée par votre collègue, et réappliquez uniquement vos autres modifications.
{% endhint %}

## Rubriques connexes

* [Missions](README.md)
* [Historique des modifications de mission](mission-change-history.md)
* [Comprendre la page des missions](understanding-the-missions-page/README.md)
* [Version d’hiver 2027](../winter-release-2027/winter-release-2027.md)
