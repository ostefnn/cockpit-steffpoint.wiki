# Cockpit SteffPoint

**Cockpit SteffPoint** est une page d’accueil personnalisable pour navigateur, pensée pour centraliser les liens et les outils utilisés au quotidien.

Elle permet notamment d’organiser ses favoris par espaces, de travailler avec plusieurs tenants et de distinguer facilement les environnements **DEV**, **TEST** et **PROD**.

---

## Menu

1. [[Installation]]
2. [[Prise en main]]
3. [[Favoris et blocs]]
4. [[Espaces]]
5. [[Tenants]]
6. [[Environnements DEV, TEST et PROD|Environnements]]
7. [[Recherche]]
8. [[Personnalisation]]
9. [[Sauvegarde et restauration]]
10. [[Raccourcis clavier]]
11. [[Données et confidentialité]]
12. [[FAQ]]

---

## Fonctionnalités

### Favoris et blocs

Organisez vos liens par catégories et choisissez une présentation sous forme de liste ou de grille.

Les favoris peuvent être réorganisés par glisser-déposer. De nouveaux liens peuvent également être ajoutés en collant directement leur adresse.

Pour les blocs contenant de nombreux liens, une option permet de limiter le nombre de favoris affichés et de rendre les autres accessibles au moyen de la fonction **Afficher plus**.

[[En savoir plus sur les favoris et les blocs|Favoris et blocs]]

---

### Espaces

Les espaces permettent de séparer plusieurs contextes d’utilisation.

Par exemple :

- Professionnel ;
- Personnel ;
- Lab ou démonstration.

Chaque espace peut contenir ses propres blocs et favoris. Il est ainsi possible de passer rapidement d’un contexte à un autre sans mélanger les différents usages.

Une bascule automatique vers l’espace personnel peut également être configurée pour le week-end.

[[En savoir plus sur les espaces|Espaces]]

---

### Tenants

Cockpit SteffPoint permet de gérer plusieurs tenants et d’adapter automatiquement les liens au tenant sélectionné.

Les variables suivantes peuvent être utilisées dans les adresses :

- `{tenant}` : identifiant ou nom du tenant ;
- `{domain}` : nom de domaine associé au tenant.

Exemple :

`https://{tenant}.example.com`

Lorsque le tenant sélectionné change, la variable présente dans l’adresse est automatiquement remplacée.

Autre exemple :

`https://mail.{domain}`

Si le domaine configuré est `client-a.com`, le lien généré sera :

`https://mail.client-a.com`

Les tenants peuvent être ajoutés, modifiés ou supprimés depuis les réglages.

[[En savoir plus sur les tenants|Tenants]]

---

### Environnements DEV, TEST et PROD

Un même favori peut disposer de plusieurs adresses correspondant aux différents environnements :

- DEV ;
- TEST ;
- PROD.

L’adresse principale correspond à l’environnement **PROD**. Des adresses complémentaires peuvent être configurées pour les environnements **DEV** et **TEST**.

Le changement d’environnement adapte automatiquement les liens disponibles.

Lorsqu’un environnement autre que PROD est sélectionné, un indicateur visuel permet de le reconnaître. Le titre de l’onglet est également précédé de `[DEV]` ou `[TEST]`.

Cette distinction réduit le risque de confusion entre les environnements lors de la navigation.

[[En savoir plus sur les environnements|Environnements]]

---

### Recherche

La barre de recherche permet de retrouver rapidement un favori enregistré dans le cockpit.

Les résultats sont filtrés automatiquement pendant la saisie.

Lorsque des résultats sont disponibles :

- les flèches permettent de naviguer dans la liste ;
- la touche `Entrée` ouvre le résultat sélectionné ;
- `Commande + Entrée` ouvre le résultat dans un nouvel onglet.

Si aucun favori correspondant n’est trouvé, la recherche peut être envoyée vers un moteur de recherche.

Les moteurs disponibles sont :

- Bing ;
- Google ;
- DuckDuckGo ;
- Ecosia.

[[En savoir plus sur la recherche|Recherche]]

---

### Personnalisation

L’apparence du cockpit peut être adaptée selon les préférences de l’utilisateur.

Les principales options comprennent :

- le thème clair ;
- le thème sombre ;
- le thème du système ;
- une photo d’arrière-plan ;
- un dégradé ;
- une couleur unie ;
- une image chargée depuis une adresse ;
- une image locale ;
- le niveau de flou ;
- la luminosité ;
- le niveau du voile ;
- l’affichage des blocs ;
- la présentation des favoris ;
- l’affichage des icônes ou des initiales.

Les photos d’arrière-plan peuvent changer à chaque nouvel onglet, chaque heure ou chaque jour.

[[En savoir plus sur la personnalisation|Personnalisation]]

---

### Sauvegarde et restauration

La configuration est enregistrée localement dans le navigateur.

Elle comprend notamment :

- les espaces ;
- les blocs ;
- les favoris ;
- les tenants ;
- les environnements ;
- les préférences d’affichage ;
- les réglages généraux.

Il est possible :

- d’exporter la configuration dans un fichier JSON ;
- d’importer une configuration précédemment exportée ;
- d’importer les signets de Safari.

Il est recommandé d’effectuer régulièrement un export de la configuration.

La suppression des données de sites web dans le navigateur peut également supprimer les données enregistrées par Cockpit SteffPoint.

[[En savoir plus sur la sauvegarde et la restauration|Sauvegarde et restauration]]

---

## Installation

### Version en ligne

La version en ligne est accessible depuis la page suivante :

[Ouvrir Cockpit SteffPoint](https://ostefnn.github.io/cockpit-steffpoint/)

Dans Safari, cette adresse peut être définie comme page d’accueil et comme page d’ouverture pour les nouvelles fenêtres ou les nouveaux onglets.

[[Consulter les instructions d’installation|Installation]]

### Version locale

Le dépôt peut également être téléchargé ou cloné afin d’utiliser Cockpit SteffPoint localement.

```bash
git clone https://github.com/ostefnn/cockpit-steffpoint.git
