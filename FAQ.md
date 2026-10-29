# FAQ

Cette page rassemble les réponses aux questions les plus fréquentes concernant Cockpit SteffPoint.

---

## Où sont enregistrés mes favoris ?

Les favoris et les réglages sont enregistrés dans le stockage local du navigateur au moyen de `localStorage`.

Ils ne sont pas automatiquement envoyés vers un serveur.

---

## Mes données sont-elles synchronisées entre plusieurs appareils ?

Non.

Pour transférer une configuration vers un autre appareil, utilisez les fonctions d’export et d’import JSON.

Consultez la page [[Sauvegarde et restauration]].

---

## Pourquoi mes favoris ont-ils disparu ?

Les données peuvent disparaître si :

- les données de sites web ont été supprimées ;
- le stockage du navigateur a été réinitialisé ;
- vous utilisez un autre navigateur ;
- vous utilisez un autre profil ;
- vous êtes passé de la version locale à la version GitHub Pages ;
- vous avez ouvert le cockpit depuis une autre adresse.

Si vous disposez d’un export JSON, utilisez la fonction d’import pour restaurer votre configuration.

---

## La version locale et la version en ligne partagent-elles les mêmes données ?

Non.

La version locale et la version GitHub Pages utilisent des adresses différentes. Leur stockage local est donc séparé.

Utilisez l’export et l’import pour transférer la configuration.

---

## Cockpit SteffPoint fonctionne-t-il sans connexion ?

La version locale peut être ouverte sans serveur.

Certaines fonctionnalités nécessitent néanmoins une connexion, notamment :

- la météo ;
- les photos distantes ;
- les polices externes ;
- les favicons externes ;
- l’ouverture des favoris en ligne.

---

## Comment ajouter un favori ?

Activez le mode édition avec la touche `E`, puis utilisez l’option d’ajout disponible dans l’interface.

Une adresse peut également être ajoutée en la collant directement.

Consultez la page [[Favoris et blocs]].

---

## Comment changer d’espace ?

Sélectionnez l’espace depuis l’interface ou utilisez les touches `1` à `9`.

Consultez la page [[Espaces]].

---

## Comment changer de tenant ?

Sélectionnez le tenant depuis l’interface ou utilisez la touche `T`.

Consultez la page [[Tenants]].

---

## Comment changer d’environnement ?

Sélectionnez l’environnement depuis l’interface ou utilisez la touche `V`.

Consultez la page [[Environnements DEV, TEST et PROD|Environnements]].

---

## Comment reconnaître l’environnement actif ?

Lorsqu’un environnement DEV ou TEST est sélectionné :

- un indicateur visuel apparaît ;
- le titre de l’onglet est précédé de `[DEV]` ou `[TEST]`.

---

## Comment ouvrir un favori ou une action au clavier ?

Appuyez sur `Commande + K` (`Ctrl + K` sur Windows) pour ouvrir la palette de commandes.

Consultez la page [[Palette de commandes]].

---

## Comment partager des favoris avec un collègue ?

Ouvrez le menu **⋯** du bloc, puis **Partager…**, et envoyez le lien. Pour une équipe, publiez le fichier d’abonnement.

Consultez la page [[Partage et abonnements]].

---

## L’abonnement à mon fichier échoue

L’adresse doit être publique et autoriser la lecture depuis une autre page (CORS). GitHub Pages et le bouton **Raw** d’un Gist conviennent ; SharePoint, OneDrive et les pages qui demandent une connexion ne conviennent pas.

---

## Un bloc affiche « Hors ligne »

Sa source n’a pas répondu lors de la dernière mise à jour. Le contenu précédent est conservé. Menu **⋯ → Actualiser** relance la mise à jour.

---

## Pourquoi un site interne affiche-t-il des initiales ?

Le site ne fournit pas d’icône à l’adresse habituelle, et les adresses internes ne sont jamais envoyées au service de favicons de Google. Indiquez une icône personnalisée dans le favori si vous le souhaitez.

---

## Comment désactiver les favicons externes ?

Ouvrez les réglages et sélectionnez :

**Favoris → Icônes → Initiales**

Les initiales seront affichées à la place des favicons.

---

## Comment sauvegarder ma configuration ?

Ouvrez les réglages, accédez à la rubrique **Sauvegarde**, puis sélectionnez l’option d’export.

Conservez le fichier JSON dans un emplacement sécurisé.

---

## Puis-je publier ma propre version ?

Oui.

Vous pouvez créer un fork du dépôt et publier votre copie avec GitHub Pages.

Consultez la page [[Installation]].

---

## Puis-je modifier le code ?

Oui.

Le projet est distribué sous licence MIT. Consultez le fichier de licence du dépôt pour connaître les conditions applicables, et la page [[Développement]] pour la structure du code et les tests.

---

## Comment signaler un problème ?

Vous pouvez signaler un problème depuis le dépôt GitHub :

[Consulter le dépôt Cockpit SteffPoint](https://github.com/ostefnn/cockpit-steffpoint)

Avant de signaler un problème, indiquez si possible :

- le navigateur utilisé ;
- le contexte dans lequel le problème apparaît ;
- les étapes permettant de reproduire le comportement ;
- le résultat attendu ;
- le résultat observé.

Ne partagez pas d’adresse interne, d’export personnel ou d’information confidentielle.

---

## Navigation

- [[Accueil|Home]]
- [[Installation]]
- [[Prise en main]]
- [[Sauvegarde et restauration]]
- [[Données et confidentialité]]