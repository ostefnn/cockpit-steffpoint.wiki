# Environnements DEV, TEST et PROD

Cockpit SteffPoint permet d’associer plusieurs adresses à un même favori afin de faciliter le passage entre DEV, TEST et PROD.

## Environnements disponibles

| Environnement | Utilisation |
|---|---|
| DEV | Développement |
| TEST | Test ou validation |
| PROD | Production |

L’adresse principale correspond à PROD. Les adresses DEV et TEST sont facultatives.

## Exemple

```text
DEV  : https://dev.example.com
TEST : https://test.example.com
PROD : https://www.example.com
```

Le lien ouvert dépend de l’environnement actif.

## Changer d’environnement

Sélectionnez l’environnement depuis l’interface ou utilisez la touche `V`.

### Ouvrir un lien dans un autre environnement

Dans la [[Palette de commandes]], `!dev`, `!test` ou `!prod` ouvre un lien dans cet environnement **sans changer** celui de la page :

```text
console !test
```

## Identification visuelle

En DEV ou TEST, un liseré apparaît autour de la capsule et le titre de l’onglet est précédé de `[DEV]` ou `[TEST]`.

## Utilisation avec les tenants

Les variables de tenant peuvent être utilisées dans les adresses d’environnement :

```text
https://dev.{tenant}.example.com
```

## Recommandations

- Utilisez toujours l’adresse principale pour PROD.
- Vérifiez l’environnement actif avant une action sensible.
- Conservez un nom de favori cohérent entre les environnements.
- Ne placez aucune information d’authentification dans les adresses.

## Navigation

- [[Accueil|Home]]
- [[Favoris et blocs]]
- [[Tenants]]
- [[Palette de commandes]]
- [[Raccourcis clavier]]
- [[FAQ]]
