# Lab 4 Git : Maîtriser l'Intégration Continue avec GitHub Actions

Dépôt : `https://github.com/lahsainiyassine/lab4-git`

Application Node.js (`index.js` + `index.test.js`) automatisée avec **GitHub Actions** (`.github/workflows/ci.yml` : déclencheurs `push`, `pull_request`, `workflow_dispatch`, `actions/checkout@v4`, `actions/setup-node@v4`, `npm test`).

## Commandes principales

```bash
npm test
# GitHub Actions exécute automatiquement .github/workflows/ci.yml sur chaque push
```

## Captures d'écran d'exécution

<img width="983" height="399" alt="03-verification-environnement-node" src="https://github.com/user-attachments/assets/c4b1b12d-0719-4ec7-8a92-cbcc30ea4ac3" />
<img width="983" height="399" alt="02-workflow-github-actions-ci" src="https://github.com/user-attachments/assets/dd3a20ad-bb09-4867-b071-fe19631093b3" />
<img width="983" height="399" alt="01-tests-nodejs-local" src="https://github.com/user-attachments/assets/0123755d-75ab-4978-946e-407811ce5d87" />

