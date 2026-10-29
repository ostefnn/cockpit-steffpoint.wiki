# Sauvegarde et restauration

La configuration de Cockpit SteffPoint est enregistrée localement dans le navigateur.

Une fonction d’export et d’import permet de sauvegarder ou de transférer cette configuration.

---

## Données enregistrées

La sauvegarde peut comprendre les éléments configurés dans le cockpit, notamment :

- les espaces ;
- les blocs ;
- les favoris ;
- les tenants ;
- les environnements ;
- les préférences d’affichage ;
- les réglages.

---

## Exporter la configuration

Pour créer une sauvegarde :

1. Ouvrez les réglages.
2. Accédez à la rubrique **Sauvegarde**.
3. Sélectionnez **Exporter**.
4. Enregistrez le fichier JSON dans un emplacement sécurisé.

Cockpit SteffPoint peut afficher un rappel lorsqu’aucun export récent n’a été effectué.

---

## Importer une configuration

Pour restaurer une sauvegarde :

1. Ouvrez les réglages.
2. Accédez à la rubrique **Sauvegarde**.
3. Sélectionnez **Importer**.
4. Choisissez le fichier JSON précédemment exporté.
5. Vérifiez la configuration restaurée.

---

## Importer les signets Safari

Cockpit SteffPoint permet également d’importer des signets provenant de Safari.

Après l’import, vérifiez l’organisation des favoris et replacez-les dans les blocs appropriés.

---

## Changer d’appareil

Les données ne sont pas automatiquement synchronisées entre les appareils.

Pour transférer votre configuration :

1. Exportez la configuration depuis le premier appareil.
2. Transférez le fichier JSON de manière sécurisée.
3. Ouvrez Cockpit SteffPoint sur le second appareil.
4. Importez le fichier JSON.

---

## Version locale et version en ligne

Les données de la version locale et de la version GitHub Pages sont séparées.

Par exemple, les configurations correspondant aux adresses suivantes ne sont pas automatiquement partagées :

```text
file:///chemin/vers/index.html
https://ostefnn.github.io/cockpit-steffpoint/
```

Utilisez l’export et l’import pour passer de l’une à l’autre.

---

## Partager un bloc plutôt que tout le cockpit

Pour transmettre quelques liens à un collègue, inutile d’envoyer un export complet : utilisez **Partager…** dans le menu ⋯ d’un bloc. Voir [[Partage et abonnements]].

Les blocs abonnés sont inclus dans l’export avec leur adresse source. Après un import, ils continuent de suivre leur source.

---

## Précautions

Effectuez un export avant :

- de vider les données du navigateur ;
- de changer de navigateur ou d’ordinateur ;
- de réinitialiser le profil ;
- de passer entre la version locale et la version en ligne.

À l’import, les liens dont l’adresse n’est pas en `http`, `https`, `file`, `mailto` ou `ftp` (par exemple `javascript:`) sont écartés.

Ne publiez jamais un export personnel dans un dépôt public.

---

## Navigation

- [[Accueil|Home]]
- [[Prise en main]]
- [[Partage et abonnements]]
- [[Données et confidentialité]]
- [[FAQ]]
