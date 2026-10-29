# Partage et abonnements

Cockpit SteffPoint permet de transmettre un bloc de favoris à quelqu’un, ou de publier un bloc auquel toute une équipe s’abonne. Aucun serveur Cockpit n’est nécessaire.

---

## Partager un bloc par lien

1. Ouvrez le menu **⋯** du bloc.
2. Sélectionnez **Partager…**.
3. Copiez le **lien à envoyer** et transmettez-le.

Pour partager tous les blocs d’un espace en une fois, cochez **Partager tout l’espace** en haut du panneau.

À l’ouverture du lien, votre collègue voit la liste des blocs et des liens reçus, choisit l’espace où les ranger, puis confirme. Le bloc importé devient sa propre copie, modifiable.

### Confidentialité du lien

Le contenu du bloc voyage **dans le lien lui-même**, après le `#`. Cette partie de l’adresse n’est jamais envoyée au serveur : ni GitHub ni personne d’autre ne la reçoit.

En revanche, **toute personne qui possède le lien voit les adresses** qu’il contient. Ne partagez pas de cette façon des adresses confidentielles.

---

## Publier un bloc pour une équipe (abonnement)

Un abonnement permet de maintenir un bloc commun : la personne qui le publie le met à jour, et chaque abonné reçoit les changements.

### Publier

1. Menu **⋯** du bloc → **Partager…** → **Télécharger le fichier**.
2. Publiez ce fichier JSON à une adresse publique qui autorise la lecture depuis une autre page (CORS), par exemple :
   - un dépôt publié avec GitHub Pages ;
   - le bouton **Raw** d’un Gist GitHub.
3. Communiquez l’adresse du fichier à votre équipe.

Pour publier une mise à jour, remplacez simplement le fichier à la même adresse.

> SharePoint, OneDrive et les adresses qui demandent une connexion ne conviennent pas : le navigateur refuse de les lire depuis une autre page.

### S’abonner

1. Sélectionnez **+ Nouveau bloc**.
2. Dans **Modèle**, choisissez **S’abonner à une adresse**.
3. Collez l’adresse du fichier, choisissez l’espace, puis enregistrez.

Si le fichier contient plusieurs blocs, ils sont tous ajoutés.

### Fonctionnement d’un bloc abonné

- Il porte le badge **Abonné** et reste **en lecture seule** : ses liens se modifient à la source.
- Il se met à jour automatiquement toutes les **6 heures**, ou immédiatement avec menu **⋯ → Actualiser**.
- Vous pouvez changer son espace, sa couleur et son affichage.
- Si la source ne répond plus, le badge devient **Hors ligne** et le contenu actuel est conservé.
- **Se désabonner (garder une copie)** le transforme en bloc normal, modifiable.

---

## Sécurité

Qu’il s’agisse d’un lien de partage, d’un fichier d’abonnement ou d’un export JSON, Cockpit SteffPoint écarte les liens dont l’adresse n’est pas en `http`, `https`, `file`, `mailto` ou `ftp` (par exemple `javascript:`).

Vérifiez toujours les adresses reçues avant de les ouvrir.

---

## Liens modèles

Les liens qui utilisent `{tenant}` ou `{domain}` restent des modèles : chaque personne les ouvre avec son propre tenant. Voir [[Tenants]].

---

## Navigation

- [[Accueil|Home]]
- [[Favoris et blocs]]
- [[Sauvegarde et restauration]]
- [[Données et confidentialité]]
- [[FAQ]]
