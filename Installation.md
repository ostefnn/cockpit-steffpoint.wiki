# Installation

Cockpit SteffPoint peut être utilisé directement depuis GitHub Pages ou installé localement.

---

## Version en ligne

La version en ligne est la méthode recommandée.

[Ouvrir Cockpit SteffPoint](https://ostefnn.github.io/cockpit-steffpoint/)

Aucune installation n’est nécessaire. La configuration est enregistrée localement dans le navigateur.

Les mises à jour arrivent toutes seules : rechargez la page (`Commande + R`) pour obtenir la dernière version.

---

## Configuration dans Safari

Pour utiliser Cockpit SteffPoint comme page d’accueil dans Safari :

1. Ouvrez Safari.
2. Accédez aux réglages de Safari.
3. Sélectionnez l’onglet **Général**.
4. Dans le champ **Page d’accueil**, indiquez l’adresse suivante :

   `https://ostefnn.github.io/cockpit-steffpoint/`

5. Pour les nouvelles fenêtres, sélectionnez **Page d’accueil**.
6. Pour les nouveaux onglets, sélectionnez **Page d’accueil**.

---

## Version locale

La version locale permet d’ouvrir Cockpit SteffPoint directement depuis un fichier présent sur l’ordinateur.

### Cloner le dépôt

```bash
git clone https://github.com/ostefnn/cockpit-steffpoint.git
```

### Ouvrir le cockpit

Ouvrez ensuite le fichier `index.html` dans votre navigateur, puis indiquez son adresse comme page d’accueil, par exemple :

```text
file:///Users/votre-nom/cockpit-steffpoint/index.html
```

Le fichier `index.html` charge les dossiers `css/` et `js/` situés à côté de lui : conservez le dossier complet.

Une connexion reste nécessaire pour la météo, les photos distantes, les polices et les favicons externes.

> Les données de la version locale et de la version en ligne sont séparées. Voir [[Sauvegarde et restauration]].

---

## Publier sa propre copie

1. Créez un fork du dépôt.
2. Ouvrez **Settings → Pages**.
3. Choisissez **Deploy from a branch**.
4. Sélectionnez la branche `main` et le dossier `/ (root)`.
5. Enregistrez la configuration.

La copie est servie sur `https://<utilisateur>.github.io/cockpit-steffpoint/`.

---

## Précautions

GitHub Pages publie un site public. Ne placez jamais dans le dépôt un export JSON personnel, des adresses internes, des identifiants ou des informations confidentielles.

---

## Navigation

- [[Accueil|Home]]
- [[Prise en main]]
- [[Données et confidentialité]]
- [[Développement]]
- [[FAQ]]
