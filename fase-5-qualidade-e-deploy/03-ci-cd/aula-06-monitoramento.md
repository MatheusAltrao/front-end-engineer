# Aula 6 - Monitoramento e Feedback Rápido

> Fase 5 · Integração Contínua e Entrega Contínua (CI/CD) para Front-end · Prof. Douglas · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=682324&c=17780)

## Em uma frase

Feedback bom é rápido, chega a quem pode agir e aponta o problema.

## SonarQube

Análise estática: bugs, vulnerabilidades, duplicação, complexidade e cobertura. O **quality gate** reprova o PR quando o **código novo** fica abaixo do mínimo.

> **Nota:** o SonarCloud, usado na aula, hoje se chama **SonarQube Cloud**.

```yaml
name: Qualidade
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  sonar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v6
        with: { node-version: 24, cache: npm }
      - run: npm ci
      - run: npx vitest run --coverage --coverage.reporter=lcov
      - uses: SonarSource/sonarqube-scan-action@v6
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

`sonar-project.properties`:

```properties
sonar.organization=minha-org
sonar.projectKey=minha-org_meu-app
sonar.sources=src
sonar.exclusions=**/*.test.*
sonar.tests=src
sonar.test.inclusions=**/*.test.*
sonar.javascript.lcov.reportPaths=coverage/lcov.info
```

`fetch-depth: 0` traz o histórico, necessário para saber o que é código novo. A cobertura exige `@vitest/coverage-v8`.

> **Correção:** o texto usa `./mvnw sonar:sonar`, comando de projetos **Java** com Maven. Em front-end, use a ação acima.

Se a análise automática do SonarQube Cloud estiver ligada, desligue-a: as duas juntas dão erro.

## Avisar no Slack

```yaml
      - if: failure()
        uses: slackapi/slack-github-action@v2
        with:
          webhook: ${{ secrets.SLACK_WEBHOOK_URL }}
          webhook-type: incoming-webhook
          payload: |
            text: "Falhou: ${{ github.workflow }} em ${{ github.ref_name }}"
```

> **Correção:** no exemplo do texto falta a condição de falha: ele avisaria sempre. O correto é `if: failure()`.

## Pipeline rápido

- Lint e tipos antes; E2E por último.
- Cache de dependências e jobs paralelos.
- E2E dividido: `playwright test --shard=1/4`.
- Meta prática: até 10 minutos no PR.

## Medir

As métricas **DORA**: frequência de deploy, tempo até produção, taxa de falha e tempo de recuperação. Servem para melhorar o processo, não para comparar pessoas.

## Desafio do módulo (não vale nota)

Pipeline completo de um projeto React ou Vue: testar, analisar no SonarQube e publicar em `develop`, `staging` e `production`, com aprovação. Junte as aulas 3, 4 e 6.

## Para revisar

1. Por que o quality gate olha o código novo?
2. Para que serve `fetch-depth: 0`?
3. Como evitar que o time ignore os avisos?
