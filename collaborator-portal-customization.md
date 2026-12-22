# Personnalisation du portail collaborateur

Chaque équipe travaille différemment. Avec **Affichage et navigation**, un administrateur du compte peut adapter le portail collaborateur à la façon de travailler de son équipe : l’ordre des modules, les modules masqués, la page où les utilisateurs arrivent après connexion, les actions rapides de la page d’accueil, la disposition du formulaire d’expédition, les couleurs et les logos. Tout se trouve au même endroit, et vos modifications sont enregistrées dès que vous les sauvegardez, sans déploiement et sans rien demander à Nomadia.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** en tant qu’administrateur du compte avec accès à **Configuration**.
* Gardez à l’esprit que ces réglages s’appliquent à tous les utilisateurs et sous-utilisateurs du compte.
* Si vous avez déjà réglé l’ordre et la visibilité des onglets sur la page **Ordre des onglets du bandeau**, rien n’est à migrer : l’ordre et la visibilité de vos modules sont repris automatiquement. Voir [Personnaliser les onglets de navigation](customize-navigation-tabs.md).

## Présentation de la fonctionnalité

* **Modules** : la liste des modules du bandeau, comme **Accueil**, **Expéditions**, **Retours**, **Simulation** et **Tableau de bord**, avec leur ordre, la **Page de démarrage** et leur **Visibilité** (**Visible** ou **Masqué**). Le compteur en haut indique combien de modules sont visibles, par exemple **11 sur 11 visibles**.
* **Actions rapides de la page d’accueil** : les boutons **Créer une expédition** et **Créer un point de livraison** affichés sur l’accueil aux utilisateurs qui ont le droit correspondant.
* **Boutons de création de la page d’accueil** : des boutons affichés sur l’accueil pour créer une expédition à partir d’une configuration, pour tous les profils ou seulement certains.
* **Colonnes du formulaire d’expédition** : le nombre de colonnes sur lesquelles le créateur et l’éditeur d’expédition répartissent leurs champs : **2 colonnes**, **3 colonnes** ou **4 colonnes**.
* **Ignorer la première page du créateur d’expédition** : ouvre le créateur d’expédition directement sur sa deuxième page.
* **Couleurs** : l’**Arrière-plan du portail**, l’arrière-plan des **Champs en lecture seule** et la **Couleur principale**, à choisir parmi des couleurs prédéfinies ou en **Couleur personnalisée**. Des contrôles de contraste gardent le texte lisible.
* **Logos** : votre propre **Logo large** et votre **Petit logo carré**, à la place des logos Nomadia.
* **Aperçu** : un contenu d’exemple qui montre vos modifications avant de les enregistrer.
* **Réinitialiser par défaut** et **Enregistrer** : les boutons en bas de la page.

## Ouvrir la page Affichage et navigation

1. Allez dans **Configuration**. Dans la section **Interface web et mobile**, cliquez sur **Affichage et navigation**.

![La section Interface web et mobile de la Configuration, avec Affichage et navigation](.gitbook/assets/PortalCustom_FR_001.jpg)

La page s’ouvre sur la liste des modules, suivie des réglages de l’accueil, du formulaire d’expédition, des couleurs et des logos.

## Réordonner et masquer les modules

1. Faites glisser un module par sa poignée jusqu’à sa nouvelle position. Vous pouvez aussi cliquer sur une ligne et appuyer sur **Alt + ↑** ou **Alt + ↓**.
2. Sous **Visibilité**, cliquez sur **Masqué** pour chaque module dont vos équipes n’ont pas besoin. Pour l’afficher de nouveau, cliquez sur **Visible**.

![La liste des modules avec leur page de démarrage et leur visibilité](.gitbook/assets/PortalCustom_FR_002.jpg)

{% hint style="info" %}
La page de démarrage ne peut pas être masquée : choisissez d’abord une autre page de démarrage. L’onglet **Configuration** ne peut pas non plus être masqué, car il contient cet écran.
{% endhint %}

## Choisir la page de démarrage

1. Sous **Page de démarrage**, cliquez sur le bouton du module où les utilisateurs arrivent lorsqu’ils se connectent, par exemple **Accueil**.

## Régler les actions de l’accueil et le formulaire d’expédition

1. Sous **Actions rapides de la page d’accueil**, cochez ou décochez **Créer une expédition** et **Créer un point de livraison**.
2. Sous **Boutons de création de la page d’accueil**, cliquez sur **Choisir une configuration**, choisissez une configuration, puis cliquez sur **+**. Dans la liste des profils à côté du bouton, choisissez les profils qui le voient. Laissez les profils vides pour afficher le bouton à tout le monde. Pour supprimer un bouton, cliquez sur l’icône de corbeille.
3. Sous **Colonnes du formulaire d’expédition**, cliquez sur **2 colonnes**, **3 colonnes** ou **4 colonnes**.
4. Si vous le souhaitez, activez **Ignorer la première page du créateur d’expédition**. La première page s’affiche encore quand un choix y est nécessaire, comme la succursale ou le type d’expédition.

![Les actions rapides de la page d’accueil, les boutons de création de la page d’accueil et les colonnes du formulaire d’expédition](.gitbook/assets/PortalCustom_FR_003.jpg)

## Régler les couleurs

1. Sous **Couleurs**, choisissez l’**Arrière-plan du portail**, par exemple **Bleu doux**. Le menu latéral garde sa propre couleur.
2. Choisissez l’arrière-plan des **Champs en lecture seule**, par exemple **Jaune**, pour les distinguer des champs modifiables blancs.
3. Choisissez la **Couleur principale** des boutons, du menu latéral et des accents, ou cliquez sur **Couleur personnalisée** pour choisir n’importe quelle couleur.
4. Vérifiez les résultats de contraste sous chaque couleur, par exemple **Conforme : contraste du texte 13.3:1**.

![La section Couleurs avec les couleurs prédéfinies de l’Arrière-plan du portail et des Champs en lecture seule](.gitbook/assets/PortalCustom_FR_004.jpg)

## Ajouter vos logos

1. Sous **Logos**, cliquez sur **Charger** sous **Logo large**, puis choisissez votre logo pour l’en-tête du menu déployé. Utilisez un fichier PNG, JPEG ou SVG de 1 Mo maximum, plus large que haut.
2. Cliquez sur **Charger** sous **Petit logo carré**, puis choisissez votre logo carré pour le menu réduit.
3. Pour revenir au logo Nomadia, cliquez sur **Retirer**. Un emplacement pour lequel vous n’ajoutez pas de logo garde son logo par défaut.

![La section Logos avec le Logo large et le Petit logo carré](.gitbook/assets/PortalCustom_FR_005.jpg)

## Prévisualiser et enregistrer vos modifications

1. Sous **Aperçu**, vérifiez le contenu d’exemple : il montre vos modules, vos couleurs, vos logos et vos champs en lecture seule avant de les enregistrer.
2. Cliquez sur **Enregistrer**. Pour rétablir les réglages par défaut, cliquez sur **Réinitialiser par défaut**.

![La section Aperçu avec un contenu d’exemple](.gitbook/assets/PortalCustom_FR_006.jpg)

![Illustration de l’aperçu avec un logo personnalisé, une couleur principale verte et des champs en lecture seule jaunes](.gitbook/assets/PortalCustom_007.jpg)

### Résultat

**Enregistré** s’affiche en bas de la page. Vos réglages sont enregistrés immédiatement, sans déploiement. À leur prochaine connexion, vos utilisateurs ont le nouveau menu et arrivent sur la page que vous avez choisie. Si vous aviez réglé les onglets avant cette version, l’ordre et la visibilité de vos modules sont repris automatiquement, sans rien à migrer.

![Illustration d’un ordre des modules et d’un module masqué repris d’avant la version](.gitbook/assets/PortalCustom_008.jpg)

## Conseils

{% hint style="info" %}
**Prévisualiser avant d’enregistrer** : essayez plusieurs couleurs et logos et vérifiez l’**Aperçu** à chaque fois. Rien ne change pour vos utilisateurs tant que vous n’avez pas cliqué sur **Enregistrer**.
{% endhint %}

{% hint style="info" %}
**Garder le texte lisible** : choisissez des couleurs qui affichent **Conforme** dans les contrôles de contraste, pour que chaque utilisateur lise facilement le portail.
{% endhint %}

## Rubriques connexes

* [Personnaliser les onglets de navigation](customize-navigation-tabs.md)
* [Configuration des raccourcis clavier](keyboard-shortcuts-configuration.md)
* [Page d’accueil](page-daccueil/README.md)
* [Version d’hiver 2027](winter-release-2027/winter-release-2027.md)
