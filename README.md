# Lab 6 Git : Automatisation des tests dans un pipeline CI avec GitHub Actions

Dépôt : `https://github.com/lahsainiyassine/lab6-git`

Calculatrice Node.js (`add`, `subtract`, `multiply`) testée via **Jest**, génération de rapport **JUnit** (`reports/junit.xml`), seuils de couverture stricts (80% minimum) et upload d'artefacts dans `.github/workflows/ci.yml`.

## Commandes principales

```bash
npm install
npm test
npm run test:coverage
```

## Captures d'écran d'exécution

### 1. Exécution Jest verbose (`3 passed`) et seuils de couverture
![Exécution Jest verbose (`3 passed`) et seuils de couverture](screenshots/01-tests-jest-verbose.png)

### 2. Rapport de couverture HTML (`coverage/lcov-report/index.html`)
![Rapport de couverture HTML (`coverage/lcov-report/index.html`)](screenshots/02-rapport-couverture-html.png)

### 3. Rapport `reports/junit.xml` et pipeline CI GitHub Actions
![Rapport `reports/junit.xml` et pipeline CI GitHub Actions](screenshots/03-rapport-junit-et-ci.png)
