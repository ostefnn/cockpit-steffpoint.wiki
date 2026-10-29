# Développement

Cette page s’adresse aux personnes qui modifient le code de Cockpit SteffPoint.

---

## Principes

- Aucune dépendance ni framework dans la page : HTML, CSS et JavaScript natifs.
- Aucun serveur applicatif : la page est servie telle quelle par GitHub Pages.
- Les données de l’utilisateur restent dans son navigateur.
- Accessibilité visée : WCAG 2.2 niveau AA.

---

## Structure du dépôt

| Chemin | Rôle |
|---|---|
| `index.html` | Structure de la page : accueil, recherche, panneaux, tiroirs, palette, assistant |
| `css/base.css` | Couleurs (clair et sombre), page, accueil, blocs, boutons, espaces et contexte |
| `css/ui.css` | Réglages, menu, tiroirs, notifications, palette, tiroir de partage et de ménage |
| `css/layouts.css` | Dispositions Accueil, Cockpit et Lanceur |
| `css/onboarding.css` | Assistant de démarrage |
| `js/i18n-strings.js` | Traductions : texte français → anglais et néerlandais |
| `js/app.js` | Application |
| `aide.html` | Aide intégrée, en français, anglais et néerlandais |
| `tests/` | Tests de non-régression |

Le découpage de `js/app.js` en modules par fonctionnalité se fait progressivement, sans changer le comportement.

---

## Traductions

Le français est la langue source. Chaque nouveau texte affiché passe par `tr("…")` et reçoit son entrée dans `js/i18n-strings.js` :

```js
"Texte en français": ["English text", "Nederlandse tekst"],
```

Les textes écrits directement dans `index.html` sont traduits automatiquement s’ils figurent dans ce dictionnaire.

---

## Mise en ligne et cache

GitHub Pages autorise les navigateurs à garder les fichiers en cache pendant quelques minutes. Pour éviter qu’un navigateur combine une nouvelle page avec un ancien fichier, chaque fichier est appelé avec un numéro de version :

```html
<link rel="stylesheet" href="css/base.css?v=1">
<script src="js/app.js?v=1"></script>
```

**Augmentez ce numéro dans `index.html` à chaque modification d’un fichier CSS ou JS mise en ligne.**

---

## Tests

Les tests utilisent Google Chrome en mode headless et `python3`.

```bash
cd tests
npm install
npm test            # tout
npm test compare    # comparaison avec la version de référence
npm test features   # fonctions et accessibilité
```

- **Comparaison** : chaque scénario (dispositions en clair et sombre, mobile, réglages, édition, tiroirs, recherche, palette, assistant, imports…) est joué sur la copie de travail et sur le tag git `pre-modularisation`, ou sur un autre avec `BASE_REF=…`. Les captures d’écran, le DOM et les données enregistrées doivent être identiques.
- **Fonctions** : données existantes intactes, favicons, palette, partage, abonnements, ménage, heures de travail, et contrôle d’accessibilité avec axe-core.

En cas d’échec, les captures et les différences sont enregistrées dans `tests/out/`.

---

## Bonnes pratiques

- Une modification par commit, tests au vert avant chaque mise en ligne.
- Ne jamais commiter d’export JSON ni d’adresse interne : le dépôt est public.
- Après une mise en ligne, vérifiez la page dans Safari avec `Commande + Option + R`.

---

## Navigation

- [[Accueil|Home]]
- [[Installation]]
- [[Données et confidentialité]]
