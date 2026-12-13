# Chocolatine — Infinite Calc

## L'essentiel

- Calculateur d'expressions sur des entiers de taille arbitraire, écrit deux fois : une version ligne de commande en C, une version web en TypeScript.
- `infinite-calc/README.md` décrit le fonctionnement et les commandes de chaque version.
- Ce dépôt est privé, il porte le pipeline d'intégration continue.
- Si les contrôles passent, le code est répliqué automatiquement dans `TheTateo/chocolatine-mirror`, qui ne contient donc que du code validé.

## Le pipeline

Déclenché à chaque `push`. Trois jobs, et le troisième ne part que si les deux premiers réussissent.

```
push  ──►  chocolatine  ──►  ┌ gui : npm ci · test · build · lint ┐
          (privé, travail)   ├ cli : make · tests_run · lint      ┤  ──►  chocolatine-mirror
                             └ les deux doivent réussir ──────────┘       (privé, validé)
```

| Job | Version | Commandes |
| --- | --- | --- |
| `gui` | Web | `npm ci`, `npm test`, `npm run build`, `npm run lint` |
| `cli` | Ligne de commande | `make`, `make tests_run`, `make lint` |
| `mirror` | — | `yesolutions/mirror-action`, après succès des deux autres |

## Le secret

Le job `mirror` écrit dans un second dépôt. Il lui faut une clé SSH, dont la
partie privée vit dans un secret de ce dépôt : **`GIT_SSH_PRIVATE_KEY`**.

La clé publique correspondante est enregistrée en *deploy key* avec droit
d'écriture sur `chocolatine-mirror`. Le nom du secret fait partie du contrat : un
secret nommé autrement est invisible, la clé arrive vide et le job bascule en mode
mot de passe sans message clair.

## Actions autorisées

Le sujet n'autorise que `actions/checkout` et `yesolutions/mirror-action`
(`actions/cache` étant toléré). Toute autre action du marketplace est interdite.
