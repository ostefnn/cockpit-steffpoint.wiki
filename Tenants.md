# Tenants

La gestion des tenants permet d’utiliser un même favori avec plusieurs organisations ou contextes.

Les adresses peuvent contenir des variables automatiquement remplacées selon le tenant sélectionné.

---

## Variables disponibles

Deux variables peuvent être utilisées dans les adresses :

| Variable | Utilisation |
|---|---|
| `{tenant}` | Nom ou identifiant du tenant |
| `{domain}` | Domaine associé au tenant |

---

## Exemple avec `{tenant}`

Adresse configurée :

```text
https://{tenant}.example.com