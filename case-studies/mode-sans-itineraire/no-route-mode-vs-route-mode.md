# Mode Sans Itinéraire et mode Itinéraire

**Nomadia Delivery** fonctionne dans l’un de deux modes. En **mode Itinéraire**, vous planifiez, optimisez et suivez les tournées de vos livreurs. En **mode Sans Itinéraire**, vous gérez et tracez les missions sans tournées : les fonctionnalités liées à la planification des tournées sont masquées, et vous contrôlez comment chaque mission passe d’un statut au suivant. Utilisez cette page pour comprendre les différences entre les deux modes et choisir celui qui convient à vos opérations.

## Avant de commencer

* Connectez-vous à **Nomadia Delivery**.
* Vérifiez le mode de votre compte dans la barre de navigation. En mode Sans Itinéraire, la barre de navigation n’affiche que les modules essentiels, comme **Accueil**, **Missions**, **Tableau de bord** et **Configuration**. En mode Itinéraire, elle affiche aussi des modules comme **Simulation** et **Réalisation**.

## Présentation de la fonctionnalité

* **Mode Itinéraire** : Pour les entreprises qui planifient des tournées de livraison. Vous regroupez les missions en tournées, les affectez aux livreurs, les optimisez, les publiez sur l’application mobile et les suivez en temps réel.
* **Mode Sans Itinéraire** : Pour les entreprises qui privilégient la gestion et la traçabilité des missions plutôt que l’optimisation des tournées, par exemple pour des opérations dans des bâtiments ou des hubs. Les missions ne sont pas regroupées en tournées, et l’interface masque toutes les fonctionnalités liées à la planification des tournées.
* **Flux de travail des statuts** : En mode Sans Itinéraire, vous définissez vers quel statut une mission peut passer, et quels profils utilisateurs peuvent appliquer chaque changement.
* **Dépôts et bâtiments** : En mode Itinéraire, un dépôt est le point de départ et d’arrivée des tournées. En mode Sans Itinéraire, les bâtiments sont associés aux utilisateurs, pour que chaque utilisateur ne voie que les sites où il travaille.

## Comparer les deux modes

| Domaine | Mode Itinéraire | Mode Sans Itinéraire |
| --- | --- | --- |
| Objectif principal | Planifier, optimiser et suivre les tournées de livraison | Gérer et tracer les missions sans tournées |
| Barre de navigation | Tous les modules, y compris **Simulation** et **Réalisation** | Modules essentiels uniquement, comme **Accueil**, **Missions**, **Tableau de bord** et **Configuration** |
| Tournées | Créez des tournées manuellement ou avec l’optimisation, et consultez-les dans la **Vue Gantt** et l’**Éditeur d’itinéraire** | Non disponible : les missions ne sont pas regroupées en tournées |
| Optimisation et simulation | Disponibles dans le module **Simulation** | Non disponibles |
| Suivi des tournées en temps réel | Disponible dans le module **Réalisation** | Non disponible |
| Suivi des missions | Page **Missions**, avec la carte des missions | Page **Missions**, avec les onglets **Cartes** et **Détails** |
| Statuts des missions | Les statuts changent au fur et à mesure que le livreur avance dans sa tournée sur l’application mobile | Vous définissez les changements de statut autorisés et les profils utilisateurs qui peuvent les appliquer, dans l’onglet **Flux de travail** |
| Contrôle de proximité | Ne fait pas partie du flux de travail des statuts | Une option de **proximité** par changement de statut exige que l’utilisateur soit proche de l’adresse du client |
| Hiérarchie des statuts des conteneurs | Non disponible | Le statut d’un conteneur parent suit ses missions enfants, dans l’ordre de priorité que vous définissez |
| Dépôts / bâtiments | Les dépôts sont les points de départ et d’arrivée des tournées | Les bâtiments sont associés aux utilisateurs, avec un sélecteur rapide de bâtiment |
| Navettes | La **Gestion des missions navette** déplace les missions entre les sites avec des tournées navette | Les noms des navettes sont conservés dans un champ personnalisé et affectés aux missions avec la **Modification groupée** |
| Documents de tournée | La feuille de route, la feuille de chargement et la lettre de voiture (eCMR) sont générées pour chaque tournée | Non disponibles, car il n’y a pas de tournées. Les documents au niveau de la mission, comme les étiquettes et les extraits de mission, restent disponibles |
| Sous-traitants | Affectez des missions et des tournées aux sous-traitants | Affectez des missions aux sous-traitants, et communiquez avec eux via une iFrame intégrée |

## Choisir le bon mode

### Utilisez le mode Itinéraire lorsque

* Vos livreurs effectuent des tournées de livraison avec plusieurs arrêts.
* Vous voulez optimiser l’ordre des arrêts, la distance ou le temps de travail.
* Vous avez besoin de documents de tournée, comme des feuilles de route, des feuilles de chargement ou des lettres de voiture.
* Vous suivez vos livreurs en temps réel pendant la journée.

### Utilisez le mode Sans Itinéraire lorsque

* Vos missions sont traitées dans des bâtiments, des hubs ou des dépôts, sans tournées de livraison.
* Vous avez besoin d’un contrôle strict sur qui change chaque statut de mission, et dans quel ordre.
* Vous voulez une interface simple qui n’affiche que la gestion et le suivi des missions.

## Conseils

{% hint style="info" %}
**Fonctionnalités propres au mode Sans Itinéraire** : **Personnaliser le flux de travail** et **Personnaliser la hiérarchie des statuts** ne sont disponibles que pour les comptes configurés en mode Sans Itinéraire.
{% endhint %}

{% hint style="warning" %}
**Modules manquants** : Si vous ne voyez pas **Simulation** ou **Réalisation** dans la barre de navigation, votre compte est probablement configuré en mode Sans Itinéraire. Ces modules ne sont pas disponibles dans ce mode.
{% endhint %}

## Rubriques connexes

* [Mode Sans Itinéraire](README.md)
* [Personnaliser le flux de travail](personnaliser-le-flux-de-travail.md)
* [Personnaliser la hiérarchie des statuts](customizethestatushierarchy.md)
* [Gérer les dépôts / bâtiments](gerer-les-depots-batiments.md)
* [Création manuelle d’un itinéraire](../../routes/manualroutecreation.md)
* [Simulation](../../simulation/simulation.md)
* [Gestion des missions navette](../../routes/shuttle-mission-management.md)
* [Prise en charge des documents par type de mission](../../manage-document-templates/document-support-by-mission-type.md)
