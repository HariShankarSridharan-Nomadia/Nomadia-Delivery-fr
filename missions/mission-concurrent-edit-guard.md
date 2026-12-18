# Protection contre les modifications simultanées des missions

La protection contre les modifications simultanées protège votre travail lorsque plusieurs personnes utilisent la même mission en même temps. Lorsque vous cliquez sur **Modifier** pour une mission qu’un autre utilisateur a modifiée depuis l’ouverture de votre liste, Nomadia Delivery vous avertit et vous demande de recharger d’abord la dernière version, afin qu’aucune modification ne soit perdue ou écrasée sans que vous le sachiez.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur qui peut modifier les missions sur la page **Missions**.
* Ouvrez la page **Missions**. Les dispatcheurs et les planificateurs travaillent souvent sur les mêmes missions en même temps : la protection est utile dès que plusieurs personnes modifient une mission.

## Présentation de la fonctionnalité

* **Contrôle à la modification** : lorsque vous cliquez sur **Modifier** pour une mission, Nomadia Delivery vérifie si la mission a changé depuis que vous l’avez ouverte. Il compare la version chargée dans votre liste avec celle du serveur.
* **Fenêtre d’avertissement** : si les deux versions ne correspondent pas, la fenêtre **Mission modified by another user** (mission modifiée par un autre utilisateur) explique qu’un autre utilisateur a modifié la mission depuis son ouverture. Elle vous demande de recharger la dernière version avant de modifier, pour ne pas écraser ses changements.
* **Reload latest version** (recharger la dernière version) : un seul clic apporte la modification de votre collègue.
* **Cancel** (annuler) : cliquez sur ce bouton si vous ne souhaitez pas recharger la mission maintenant.
* **Pas d’interrogation en arrière-plan** : le contrôle s’exécute uniquement au moment de la modification. Nomadia Delivery n’interroge pas le serveur en arrière-plan, et chaque conflit est tout de même détecté.

## Modifier une mission qu’un collègue a changée

Dans cet exemple, la page **Missions** est ouverte chez vous. Pendant ce temps, un collègue affecte le conteneur de stockage **RACK-B12** à la mission **727878249-c19c0c24** et enregistre la modification. Votre liste ne change pas d’elle-même : la colonne **Conteneur de stockage** de cette mission est donc toujours vide sur votre écran.

![La page Missions, avec la colonne Conteneur de stockage encore vide pour les trois missions](../.gitbook/assets/ConcurrentEditGuard_FR_001.jpg)

1. Dans le tableau **Missions**, cliquez sur l’icône crayon au début de la ligne de la mission à modifier.

### Résultat

Nomadia Delivery vérifie si la mission a changé depuis que vous l’avez ouverte. Les versions ne correspondent pas : la fenêtre **Mission modified by another user** s’ouvre. Elle indique que la mission, par exemple **727878249-c19c0c24**, a été modifiée par un autre utilisateur depuis son ouverture, et vous demande de recharger la dernière version avant de la modifier.

![La fenêtre Mission modified by another user, avec les boutons Cancel et Reload latest version](../.gitbook/assets/ConcurrentEditGuard_002.jpg)

## Recharger la dernière version

1. Dans la fenêtre **Mission modified by another user**, cliquez sur **Reload latest version**.

### Résultat

Nomadia Delivery apporte la modification de votre collègue. La colonne **Conteneur de stockage** de la mission affiche maintenant **RACK-B12**.

![Le tableau Missions après le rechargement, avec RACK-B12 dans la colonne Conteneur de stockage](../.gitbook/assets/ConcurrentEditGuard_003.jpg)

2. Modifiez la mission selon vos besoins. La section **Mission Information** affiche l’enregistrement à jour, avec la valeur enregistrée par votre collègue, par exemple **RACK-B12**.

### Résultat

Vous modifiez l’enregistrement à jour, et la modification de votre collègue est conservée. Rien n’est écrasé.

![La section Mission Information avec RACK-B12 dans le champ Conteneur de stockage](../.gitbook/assets/ConcurrentEditGuard_004.jpg)

## Fermer la fenêtre sans recharger

1. Dans la fenêtre **Mission modified by another user**, cliquez sur **Cancel**.

### Résultat

La fenêtre se ferme et la mission n’est pas rechargée.

## Conseils

{% hint style="info" %}
**Le contrôle a lieu au moment de la modification** : Nomadia Delivery vérifie la mission uniquement lorsque vous cliquez sur **Modifier**. Votre liste n’est pas actualisée en arrière-plan : une modification enregistrée par un collègue apparaît lorsque vous rechargez la dernière version.
{% endhint %}

{% hint style="info" %}
**Modifiez en toute confiance** : les dispatcheurs et les sous-traitants peuvent modifier les mêmes enregistrements, car aucune modification n’est perdue sans avertissement.
{% endhint %}

## Rubriques connexes

* [Missions](README.md)
* [Comprendre la page des missions](understanding-the-missions-page/README.md)
* [Version d’hiver 2027](../winter-release-2027/winter-release-2027.md)
