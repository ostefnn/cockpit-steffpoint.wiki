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
| Google | Favicons des sites publics |
| Adresse choisie | Fichier source d’un bloc abonné |

Chaque service externe applique ses propres conditions d’utilisation.

---

## Favicons et adresses internes

Le favicon est d’abord demandé au site lui-même, puis à Google, qui reçoit alors le nom de domaine du lien.

Les adresses internes ne sont **jamais** envoyées à Google : noms sans point, domaines `.local`, `.corp`, `.lan`, `.internal`, `.intranet`, `.home`, et adresses IP privées ou locales.

## Désactiver les favicons externes

L’appel au service de favicons peut être entièrement évité en utilisant les initiales.

Dans les réglages, sélectionnez :

**Favoris → Icônes → Initiales**

---

## Partage et abonnements

- Un **lien de partage** contient les adresses du bloc dans la partie située après le `#`. Elle n’est envoyée à aucun serveur, mais toute personne qui possède le lien voit ces adresses.
- Un **bloc abonné** interroge l’adresse de son fichier source, au plus toutes les six heures.
- Tout contenu reçu (lien de partage, fichier d’abonnement, export JSON) est filtré : les adresses `javascript:` et autres schémas non autorisés sont écartés.

Voir [[Partage et abonnements]].

## Statistiques d’utilisation

Le nombre d’ouvertures de chaque lien et la date de la dernière ouverture servent aux liens fréquents et au ménage. Ils restent dans ce navigateur et ne sont jamais envoyés.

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
- Ne partagez pas par lien un bloc qui contient des adresses confidentielles.

---

## Navigation

- [[Accueil|Home]]
- [[Sauvegarde et restauration]]
- [[Personnalisation]]
- [[Partage et abonnements]]
- [[FAQ]]