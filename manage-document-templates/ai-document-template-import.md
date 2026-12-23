# Import de modèles de documents par IA

L’import de modèles de documents par IA permet aux administrateurs et aux intégrateurs de transformer un document qu’ils ont déjà en un nouveau modèle de document, en quelques minutes au lieu de plusieurs heures. Vous importez un PDF ou un document Word à vos couleurs, l’IA lit sa mise en page et son contenu et propose la variable de modèle qui correspond à chaque champ, vous vérifiez les propositions, et vous obtenez un brouillon qui garde l’apparence de votre document. Vous peaufinez ensuite le brouillon dans l’éditeur de modèles.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery** avec un profil utilisateur qui a accès à **Configuration**.
* Ayez le document à réutiliser au format **PDF** ou **DOCX**, par exemple votre bon de livraison à vos couleurs.

## Présentation de la fonctionnalité

* **Trois façons de commencer** : quand vous créez un modèle, vous pouvez **Le construire dans l’éditeur**, **Importer un document existant**, ou partir d’un modèle existant.
* **Trois agents** : quand vous importez un document, **Document Reader** en extrait le texte et la mise en page, **Parameter Matcher** associe ce qu’il trouve à vos paramètres et **Template Generator** assemble le modèle.
* **Étapes de l’assistant** : **Document source**, **Analyse**, **Vérifier l’association**, **Brouillon** et **Enregistrer**. Rien n’est enregistré avant la dernière étape.
* **Analyse avancée** : une option où l’IA associe elle-même chaque champ. Elle est plus lente, et elle peut reconnaître des libellés que l’analyse normale manque.
* **Éditeur de modèles** : vous peaufinez le brouillon avec des champs, des textes, des tableaux et des images, vous l’affichez en aperçu PDF et vous voyez le modèle au format JSON.

![La page Modèles de documents sous Documents et enquêtes, avec le bouton Nouveau modèle](../.gitbook/assets/AIDocTemplate_FR_001.jpg)

## Importer votre document

1. Allez dans **Configuration** > **Documents et enquêtes** > **Modèles de documents**.
2. Cliquez sur **Nouveau modèle**. La page **Créer un modèle de document** s’ouvre.
3. Sous **Importer un document existant**, cliquez sur **Importer un document**.

   ![La page Créer un modèle de document avec les types de modèle et les options Le construire dans l’éditeur et Importer un document existant](../.gitbook/assets/AIDocTemplate_FR_002.jpg)

4. Sous **Type de modèle**, choisissez l’usage du modèle, par exemple **Modèle de compte-rendu de visite** ou **Modèle de lettre de voiture**.
5. Pour que l’IA associe elle-même chaque champ, activez **Analyse avancée**.
6. Déposez votre fichier PDF ou DOCX dans la zone, ou cliquez sur **Déposez le fichier ici, ou cliquez pour parcourir** et sélectionnez-le.

![L’étape Importez votre document à vos couleurs, avec le type de modèle, l’option Analyse avancée et la zone pour déposer un fichier PDF ou DOCX](../.gitbook/assets/AIDocTemplate_FR_003.jpg)

{% hint style="info" %}
Le type multi-température ne peut pas être analysé à partir d’un document. Il reste disponible quand vous créez le modèle dans l’éditeur.
{% endhint %}

### Résultat

L’étape **Analyse** commence : l’IA lit la mise en page et le contenu de votre document.

## Vérifier l’association de champs proposée

Les images de cette section sont des illustrations avec des données d’exemple, et non de véritables écrans de l’application.

1. À l’étape **Vérifier l’association**, contrôlez chaque proposition : pour chaque champ trouvé dans votre document, par exemple **N° de mission** ou **Tél. du destinataire**, l’IA propose une variable de modèle, par exemple **Mission / Numéro** ou **Mission / Destinataire / Téléphone**.
2. Si une proposition est fausse, ouvrez sa liste et choisissez la bonne variable. Par exemple, si **Tél. du destinataire** est associé à **Mission / Expéditeur / Téléphone**, remplacez-le par **Mission / Destinataire / Téléphone**.
3. Quand toutes les propositions sont justes, appliquez-les au brouillon.

![Illustration avec des données d’exemple : un bon de livraison à gauche et l’association de champs proposée à droite, appliquée au brouillon](../.gitbook/assets/AIDocTemplate_FR_004.jpg)

### Résultat

L’étape **Brouillon** affiche le brouillon du modèle à côté de votre document d’origine. Le brouillon garde l’apparence de votre document, y compris son logo, ses images et ses tableaux, et les champs associés sont remplacés par des variables de modèle.

![Illustration avec des données d’exemple : le document d’origine et le brouillon du modèle avec ses variables, le logo, les images et les tableaux conservés](../.gitbook/assets/AIDocTemplate_FR_005.jpg)

## Peaufiner le brouillon dans l’éditeur de modèles

1. Dans l’éditeur de modèles, ajoutez des composants depuis le panneau **Composants** : faites-les glisser sur la page, ou cliquez dessus pour les ajouter. Les composants sont **Champ**, **Texte**, **Séparateur**, **Image**, **Tableau**, **Grille**, **Numéro de page** et **Groupe**.
2. Cliquez sur un élément de la page pour le modifier. Faites glisser un élément pour le déplacer, ou ses poignées pour le redimensionner.
3. Pour vérifier le résultat, cliquez sur **Aperçu PDF**. Pour ajouter une page, cliquez sur **Ajouter une page**.
4. Pour voir le modèle au format JSON, cliquez sur **Voir le JSON**, puis sur **Fermer** pour continuer à modifier.
5. Cliquez sur **Continuer**, puis enregistrez le modèle à l’étape **Enregistrer**.

![L’éditeur de modèles avec le panneau Composants, le brouillon d’un modèle de compte-rendu de visite et les boutons Voir le JSON, Aperçu PDF et Continuer](../.gitbook/assets/AIDocTemplate_FR_006.jpg)

![La fenêtre Voir le JSON avec le format de page, l’en-tête, le pied de page et les pages du modèle](../.gitbook/assets/AIDocTemplate_FR_007.jpg)

### Résultat

Le nouveau modèle est enregistré et apparaît dans la liste **Modèles de documents**. Pour quitter l’assistant à tout moment sans enregistrer, cliquez sur **Fermer**.

## Conseils

{% hint style="info" %}
**Vérifiez chaque proposition** : l’IA propose, vous décidez. Relisez chaque variable associée avant d’appliquer les propositions au brouillon, surtout pour des champs proches comme l’expéditeur et le destinataire.
{% endhint %}

{% hint style="info" %}
**Essayez l’analyse avancée pour les libellés inhabituels** : si l’analyse normale manque des champs aux libellés inhabituels, importez à nouveau le document avec **Analyse avancée** activée.
{% endhint %}

## Rubriques connexes

* [Gérer les modèles de documents](README.md)
* [Personnalisation des modèles Word](customizing-word-templates.md)
* [Prise en charge des documents par type de mission](document-support-by-mission-type.md)
* [Version d’hiver 2027](../winter-release-2027/winter-release-2027.md)
