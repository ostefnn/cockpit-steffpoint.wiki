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