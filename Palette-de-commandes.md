# Palette de commandes

La palette de commandes permet d’ouvrir un favori ou de lancer une action sans quitter le clavier.

---

## Ouvrir la palette

- `Commande + K` sur Mac ;
- `Ctrl + K` sur Windows ;
- ou le bouton `⌘K` dans la barre de recherche.

`Échap` ferme la palette et remet le curseur où il était.

---

## Ce que la palette trouve

**Tous vos favoris**, dans tous les espaces, ainsi que des **actions** :

| Action | Exemple de saisie |
|---|---|
| Changer d’espace | `espace perso` |
| Changer de tenant | `tenant contoso` |
| Changer d’environnement | `environnement test` |
| Créer un bloc ou ajouter un lien | `nouveau bloc` |
| S’abonner à une adresse | `abonner` |
| Passer en mode édition | `éditer` |
| Faire le ménage | `ménage` |
| Changer de disposition ou de thème | `sombre`, `cockpit` |
| Exporter, ouvrir les réglages ou l’aide | `exporter` |

Sans saisie, la palette affiche vos liens les plus ouverts, puis les actions.

---

## Recherche tolérante

Inutile de taper le nom exact :

- les lettres dans l’ordre suffisent : `shrpt` trouve **SharePoint** ;
- plusieurs mots se combinent : `sp admin` ;
- les accents sont ignorés ;
- les liens que vous ouvrez souvent remontent en tête.

---

## Ouvrir un lien dans un autre contexte

Deux préfixes changent le contexte **pour ce seul lien**, sans modifier le tenant ni l’environnement de la page :

| Préfixe | Effet | Exemple |
|---|---|---|
| `@nom` | Ouvre le lien pour ce tenant | `sharepoint @fabrikam` |
| `!dev`, `!test`, `!prod` | Ouvre le lien dans cet environnement | `console !test` |

Les deux se combinent : `sharepoint @fab !test`. Le bas de la palette rappelle le contexte utilisé, par exemple **Ouvre en TEST Fabrikam**.

Un nom de tenant partiel suffit (`@fab`). Un tenant inconnu est signalé.

---

## Clavier

| Touche | Action |
|---|---|
| `↑` `↓` | Choisir un résultat |
| `Entrée` | Ouvrir le lien ou lancer l’action |
| `Commande + Entrée` | Ouvrir le lien dans un nouvel onglet |
| `Échap` | Fermer la palette |

---

## Accessibilité

La palette est utilisable entièrement au clavier et avec un lecteur d’écran : le nombre de résultats est annoncé, et le résultat sélectionné est indiqué.

---

## Navigation

- [[Accueil|Home]]
- [[Recherche]]
- [[Raccourcis clavier]]
- [[Tenants]]
- [[Environnements DEV, TEST et PROD|Environnements]]
