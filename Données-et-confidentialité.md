# Données et confidentialité

Cockpit SteffPoint enregistre la configuration directement dans le navigateur.

---

## Stockage local

Les données sont enregistrées au moyen de `localStorage`.

Ce stockage permet de conserver la configuration entre plusieurs visites.

Les données restent normalement disponibles :

- après la fermeture du navigateur ;
- après le redémarrage de l’ordinateur ;
- après une mise à jour du code.

---

## Absence de synchronisation automatique

La configuration n’est pas automatiquement synchronisée :

- entre plusieurs navigateurs ;
- entre plusieurs ordinateurs ;
- entre plusieurs profils de navigateur ;
- entre la version locale et GitHub Pages.

Utilisez les fonctions d’export et d’import pour transférer une configuration.

---

## Suppression des données

La configuration peut être supprimée si les données de sites web sont effacées dans le navigateur.

Il est donc recommandé d’effectuer régulièrement un export JSON.

---

## Services externes

Cockpit SteffPoint peut appeler les services externes suivants :

| Service | Utilisation |
|---|---|
| Open-Meteo | Données météorologiques |
| Picsum | Photos d’arrière-plan |
| Google Fonts | Polices |
| Google | Favicons des sites |

Chaque service externe applique ses propres conditions d’utilisation.

---

## Désactiver les favicons externes

L’appel au service de favicons peut être évité en utilisant les initiales.

Dans les réglages, sélectionnez :

**Favoris → Icônes → Initiales**

---

## GitHub Pages

Une page publiée avec GitHub Pages est publique.

Ne placez jamais directement dans le dépôt :

- un export JSON personnel ;
- des liens internes ;
- des adresses confidentielles ;
- des identifiants ;
- des mots de passe ;
- des clés d’accès ;
- des informations propres à un client ou à une organisation.

Les données configurées directement depuis l’interface restent dans le stockage local du navigateur.

---

## Recommandations

- Exportez régulièrement la configuration.
- Conservez les exports dans un emplacement sécurisé.
- Ne partagez pas un export contenant des liens internes.
- Vérifiez le contenu d’un fichier avant de le publier.
- N’enregistrez jamais de secrets dans les URL.
- Utilisez les initiales si vous ne souhaitez pas charger les favicons externes.

---

## Navigation

- [[Accueil|Home]]
- [[Sauvegarde et restauration]]
- [[Personnalisation]]
- [[FAQ]]