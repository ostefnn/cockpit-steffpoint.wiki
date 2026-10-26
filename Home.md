# Cockpit SteffPoint

**Cockpit SteffPoint** est une page d’accueil personnalisable pour navigateur, pensée pour centraliser les liens et les outils utilisés au quotidien.

Elle permet d’organiser ses favoris par espaces, de travailler avec plusieurs tenants et de distinguer facilement les environnements **DEV**, **TEST** et **PROD**.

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

Organisez vos liens par catégories et choisissez une présentation sous forme de liste ou de grille. Les favoris peuvent être réorganisés par glisser-déposer. De nouveaux liens peuvent également être ajoutés en collant directement leur adresse.

[[En savoir plus sur les favoris et les blocs|Favoris et blocs]]

### Espaces

Les espaces permettent de séparer plusieurs contextes d’utilisation, par exemple professionnel, personnel, laboratoire ou démonstration. Chaque espace peut contenir ses propres blocs et favoris.

[[En savoir plus sur les espaces|Espaces]]

### Tenants

Cockpit SteffPoint permet de gérer plusieurs tenants et d’adapter automatiquement les liens grâce aux variables `{tenant}` et `{domain}`.

[[En savoir plus sur les tenants|Tenants]]

### Environnements DEV, TEST et PROD

Un même favori peut disposer d’adresses différentes pour les environnements DEV, TEST et PROD. Un indicateur visuel permet d’identifier l’environnement actif.

[[En savoir plus sur les environnements|Environnements DEV, TEST et PROD]]

### Recherche

La barre de recherche filtre les favoris pendant la saisie. Si aucun favori ne correspond, la recherche peut être envoyée vers Bing, Google, DuckDuckGo ou Ecosia.

[[En savoir plus sur la recherche|Recherche]]

### Personnalisation

Le cockpit propose plusieurs thèmes, types d’arrière-plan et options d’affichage pour adapter l’interface aux préférences de l’utilisateur.

[[En savoir plus sur la personnalisation|Personnalisation]]

### Sauvegarde et restauration

La configuration est enregistrée localement dans le navigateur. Elle peut être exportée et restaurée au moyen d’un fichier JSON.

[[En savoir plus sur la sauvegarde et la restauration|Sauvegarde et restauration]]

---

## Installation rapide

La version en ligne est disponible ici :

[Ouvrir Cockpit SteffPoint](https://ostefnn.github.io/cockpit-steffpoint/)

Pour utiliser une version locale :

```bash
git clone https://github.com/ostefnn/cockpit-steffpoint.git
```

Ouvrez ensuite le fichier `index.html` dans votre navigateur.

[[Consulter les instructions d’installation|Installation]]

---

## Raccourcis principaux

| Touche | Action |
|---|---|
| `/` | Rechercher |
| `↑` et `↓` | Naviguer dans les résultats |
| `Entrée` | Ouvrir le résultat sélectionné |
| `E` | Activer ou désactiver le mode édition |
| `,` | Ouvrir les réglages |
| `1` à `9` | Changer d’espace |
| `T` | Passer au tenant suivant |
| `V` | Passer à l’environnement suivant |
| `Échap` | Fermer ou vider la recherche |

[[Consulter tous les raccourcis|Raccourcis clavier]]

---

## Données et confidentialité

Les préférences et favoris sont enregistrés dans le stockage local du navigateur avec `localStorage`. Ils ne sont pas automatiquement synchronisés entre plusieurs appareils, navigateurs ou adresses.

[[En savoir plus sur les données et la confidentialité|Données et confidentialité]]

---

## Besoin d’aide ?

Consultez la [[FAQ]] ou la page [[Prise en main]].

[Consulter le dépôt GitHub](https://github.com/ostefnn/cockpit-steffpoint)

---

## Licence

Cockpit SteffPoint est distribué sous licence **MIT**.

© 2026 ostefnn
