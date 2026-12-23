# Filtres avancés ET/OU

Les filtres avancés ET/OU permettent aux répartiteurs et aux planificateurs de faire une recherche « l’un ou l’autre » dans le tableau des missions, sans exporter vers Excel ni jongler avec plusieurs filtres enregistrés. Vous créez des groupes de conditions : les conditions d’un même groupe sont reliées par ET, et les groupes sont reliés par OU. Le filtre reformule votre requête en langage courant et indique combien d’enregistrements correspondent avant que vous l’appliquiez.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur qui a accès à la page **Missions**.
* Réglez le préfiltre pour qu’il charge les missions dans lesquelles vous voulez chercher. Le filtre avancé ne cherche que dans les enregistrements déjà chargés par le préfiltre. Voir [Pré-filtres](pre-filters/README.md).

## Présentation de la fonctionnalité

* **Les filtres simples fonctionnent comme avant** : les filtres de colonnes et la zone **Filtrer les missions** relient toutes les conditions par ET. Voir [Filtrer le tableau à l’aide de critères](filter-the-table-using-criteria.md).
* **Avancé** : le bouton **Avancé**, à l’extrémité droite de la barre de filtre du tableau des missions, ouvre la fenêtre **Filtre avancé** pour tout le reste.
* **Groupes et conditions** : chaque condition a un **Champ**, un **Opérateur** et une **Valeur**. Les conditions appartiennent à un groupe, et vous pouvez ajouter autant de conditions et de groupes que nécessaire.
* **Tous ou au moins un** : en haut, **Satisfaire au moins un groupe** relie les groupes par OU, et **Satisfaire tous les groupes** les relie par ET. Dans chaque groupe, **Satisfaire toutes les conditions** relie ses conditions par ET, et **Satisfaire au moins une condition** les relie par OU.
* **Compteur en direct et langage courant** : sous les groupes, la fenêtre indique combien d’enregistrements correspondent, par exemple **4 enregistrements sur 14 correspondent**, et **Se lit** reformule votre requête en langage courant.

![La page Missions avec le bouton Avancé à l’extrémité droite de la barre de filtre du tableau des missions](../../.gitbook/assets/AdvancedFilters_FR_001.jpg)

## Créer un filtre avancé

Dans cet exemple, vous cherchez les missions de **User2 Smith** dont le numéro commence par **7267**, ou toute mission de **User3 Johnson**.

1. Sur la page **Missions**, cliquez sur **Avancé** à l’extrémité droite de la barre de filtre. La fenêtre **Filtre avancé** s’ouvre avec un groupe vide.

   ![La fenêtre Filtre avancé vide avec Satisfaire au moins un groupe, Satisfaire toutes les conditions et les zones Champ, Opérateur et Valeur](../../.gitbook/assets/AdvancedFilters_FR_002.jpg)

2. Dans la première condition, cliquez sur **Champ**, tapez le début du nom du champ pour chercher dans la liste, puis sélectionnez-le, par exemple **Livreur affecté**.
3. Cliquez sur **Opérateur**, puis sélectionnez un opérateur, par exemple **est**.

   ![La liste Opérateur d’une condition : est, n’est pas, contient, ne contient pas, commence par, finit par, est parmi, n’est pas parmi, est vide](../../.gitbook/assets/AdvancedFilters_FR_003.jpg)

4. Dans **Valeur**, tapez la valeur, par exemple **User2 Smith**. Le compteur se met à jour tout de suite, par exemple **3 enregistrements sur 14 correspondent**.
5. Pour ajouter une condition au même groupe, cliquez sur **Ajouter une condition**, puis réglez-la, par exemple **Numéro de la mission** **commence par** **7267**. Avec **Satisfaire toutes les conditions**, les deux conditions doivent être vraies.
6. Pour ajouter un autre groupe, cliquez sur **Ajouter un groupe**, puis réglez sa condition, par exemple **Livreur affecté** **est** **User3 Johnson**. Avec **Satisfaire au moins un groupe**, une mission peut correspondre à l’un ou l’autre groupe : c’est votre OU.
7. Vérifiez le compteur et la ligne **Se lit**, par exemple **4 enregistrements sur 14 correspondent** et **(Livreur affecté est User2 Smith ET Numéro de la mission commence par 7267) OU Livreur affecté est User3 Johnson**.
8. Cliquez sur **Appliquer**. Pour fermer la fenêtre sans filtrer, cliquez sur **Annuler**.

![La fenêtre Filtre avancé avec deux groupes, 4 enregistrements sur 14 correspondent, et la requête reformulée en langage courant](../../.gitbook/assets/AdvancedFilters_FR_004.jpg)

Les opérateurs disponibles sont **est**, **n’est pas**, **contient**, **ne contient pas**, **commence par**, **finit par**, **est parmi**, **n’est pas parmi**, **est vide** et **n’est pas vide**. Pour supprimer une condition ou un groupe, cliquez sur son **×**.

### Résultat

Le tableau des missions affiche exactement les missions qui correspondent, par exemple **Total : 4**. La barre de filtre affiche votre requête, et les filtres de colonnes affichent **Défini dans Avancé** : ils sont verrouillés tant que le filtre avancé est actif.

![Le tableau des missions filtré sur 4 missions, avec la requête dans la barre de filtre, Effacer, Modifier le filtre avancé et les filtres de colonnes qui affichent Défini dans Avancé](../../.gitbook/assets/AdvancedFilters_FR_005.jpg)

## Modifier ou effacer un filtre avancé

1. Quand un filtre avancé est actif, le bouton **Avancé** devient **Modifier le filtre avancé**. Cliquez dessus pour rouvrir la fenêtre avec vos groupes et vos conditions.
2. Modifiez les groupes ou les conditions, puis cliquez sur **Appliquer**.
3. Pour retirer le filtre avancé et afficher à nouveau toutes les missions chargées, cliquez sur **Effacer** dans la barre de filtre.

### Résultat

Le tableau des missions affiche les missions qui correspondent au filtre modifié, ou toutes les missions chargées par le préfiltre après **Effacer**. La requête de la barre de filtre ne peut pas être modifiée à la main : utilisez **Modifier le filtre avancé** pour la changer.

## Conseils

{% hint style="info" %}
**Vérifiez d’abord le préfiltre** : le filtre avancé ne cherche que dans les enregistrements déjà chargés par le préfiltre. Si une mission attendue est absente, élargissez le préfiltre, par exemple la période, puis réessayez.
{% endhint %}

{% hint style="info" %}
**Relisez avant d’appliquer** : utilisez la ligne **Se lit** et le compteur en direct pour vérifier votre requête avant de cliquer sur **Appliquer**. Si le compteur est à 0, une condition est sans doute trop stricte, ou un groupe devrait utiliser **Satisfaire au moins une condition**.
{% endhint %}

## Rubriques connexes

* [Filtrer le tableau à l’aide de critères](filter-the-table-using-criteria.md)
* [Filtres de colonnes de type Excel](excel-style-column-filters.md)
* [Pré-filtres](pre-filters/README.md)
* [Comprendre la page des missions](README.md)
* [Version d’hiver 2027](../../winter-release-2027/winter-release-2027.md)
