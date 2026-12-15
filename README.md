# Max Retail Démo — Windows : mises à jour

Dépôt public de distribution, sans code source ni clé.

| Fichier | Rôle |
|---|---|
| `version.json` | version publiée + empreinte SHA-256 de `update.zip` |
| `version.json.sig2` (et `.sig` pour la transition) | signature de `version.json` (vérifiée par la borne) |
| `update.zip` | nouvelle version de l'application et du service |
| `update.json` + signatures | copie identique pour les bornes 1.0.13 et antérieures |

Les bornes lisent ces fichiers quand on appuie sur **Administration → Mises à jour → Mettre à jour**. Les cinq fichiers sont toujours publiés ensemble.

Clé de signature changée le 5/12/2026 (l'ancienne a été exposée quelques minutes) : depuis la version 1.0.22, les bornes ne vérifient que `.sig2` (nouvelle clé). Les fichiers `.sig` (ancienne clé) ne servent qu'à faire passer les anciennes bornes à cette version.
