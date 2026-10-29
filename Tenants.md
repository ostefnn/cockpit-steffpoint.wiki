# Tenants

La gestion des tenants permet d’utiliser un même favori avec plusieurs organisations ou contextes.

Les adresses peuvent contenir des variables automatiquement remplacées selon le tenant sélectionné.

---

## Variables disponibles

Deux variables peuvent être utilisées dans les adresses :

| Variable | Utilisation |
|---|---|
| `{tenant}` | Nom ou identifiant du tenant |
| `{domain}` | Domaine associé au tenant (l’identifiant si le domaine est vide) |

---

## Exemple avec `{tenant}`

Adresse configurée :

```text
https://{tenant}.example.com
```

Avec le tenant `client-a`, l’adresse devient :

```text
https://client-a.example.com
```

---

## Exemple avec `{domain}`

Adresse configurée :

```text
https://mail.{domain}
```

Avec le domaine `client-a.com`, l’adresse devient :

```text
https://mail.client-a.com
```

---

## Gérer les tenants

Ouvrez **Réglages → Tenants** pour ajouter, modifier ou supprimer un tenant. Chaque tenant comporte :

- un nom affiché ;
- un identifiant, utilisé pour `{tenant}` ;
- un domaine facultatif, utilisé pour `{domain}` ;
- une couleur, qui entoure le sélecteur de tenant.

La rubrique **Tenants** n’apparaît que si un tenant existe ou si un lien utilise `{tenant}` ou `{domain}`.

---

## Changer de tenant

Sélectionnez le tenant dans le menu situé au-dessus des blocs, ou utilisez la touche `T` pour passer au suivant.

Le menu n’apparaît que dans les espaces qui contiennent un lien modèle. Le nom du tenant est ajouté au titre de l’onglet, par exemple `[CONTOSO]`.

### Ouvrir un lien pour un autre tenant

Dans la [[Palette de commandes]], `@nom` ouvre un lien pour un autre tenant **sans changer** le tenant de la page :

```text
sharepoint @fabrikam
```

---

## Administration Microsoft 365

Activez **Réglages → Administration Microsoft 365** pour ajouter un espace **Admin O365** avec un bloc par domaine d’administration.

Pour un autre tenant : **+ Nouveau bloc → Modèle Admin Microsoft 365**, puis indiquez le nom du tenant (`contoso`) et cochez les catégories souhaitées. Le tenant est créé s’il n’existe pas.

Seuls SharePoint, OneDrive et Azure suivent le tenant choisi. Les centres d’administration (Microsoft 365, Entra, Teams, Exchange…) ouvrent le tenant du compte connecté.

---

## Partager des liens modèles

Un bloc partagé ou publié par abonnement conserve ses variables : chaque personne ouvre les liens avec son propre tenant. Voir [[Partage et abonnements]].

---

## Bonnes pratiques

- Utilisez des valeurs courtes et cohérentes.
- Vérifiez les liens avec chaque tenant.
- Vérifiez le tenant actif avant une action sensible.
- Ne placez jamais d’identifiants ou de secrets dans une adresse.
- Ne publiez pas d’adresses confidentielles dans le dépôt public.

---

## Navigation

- [[Accueil|Home]]
- [[Favoris et blocs]]
- [[Espaces]]
- [[Environnements DEV, TEST et PROD|Environnements]]
- [[Palette de commandes]]
- [[Données et confidentialité]]
