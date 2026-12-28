# Monitoramento e resposta rápida

## Em uma frase

Feedback bom é rápido, chega a quem pode agir e aponta o problema.

## SonarQube

Análise estática: bugs, vulnerabilidades, duplicação, complexidade e cobertura. O **quality gate** reprova o PR quando o **código novo** fica abaixo do mínimo.

> **Nota:** o SonarCloud hoje se chama **SonarQube Cloud**.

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

> **Atenção:** `./mvnw sonar:sonar` é comando de projetos **Java** com Maven. Em front-end, use a ação acima.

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

> **Erro comum:** Esquecer a condição de falha; sem ela, o aviso sai sempre. O correto é `if: failure()`.

## Pipeline rápido

- Lint e tipos antes; E2E por último.
- Cache de dependências e jobs paralelos.
- E2E dividido: `playwright test --shard=1/4`.
- Meta prática: até 10 minutos no PR.

## Medir

As métricas **DORA**: frequência de deploy, tempo até produção, taxa de falha e tempo de recuperação. Servem para melhorar o processo, não para comparar pessoas.

## Projeto prático

Crie um pipeline que barre o merge com teste quebrado, publique uma prévia por pull request e só vá para produção com aprovação. Depois, quebre algo de propósito e meça quanto tempo leva para perceber e voltar atrás.

## Para revisar

1. Por que o quality gate olha o código novo?
2. Para que serve `fetch-depth: 0`?
3. Como evitar que o time ignore os avisos?

## Para aprofundar

- [Monitorar workflows](https://docs.github.com/en/actions/how-tos/monitor-workflows)
- [Web Vitals](https://web.dev/articles/vitals)

---

← [Segurança no pipeline](05-seguranca.md) · [Índice](../README.md) · [GitHub Actions a fundo](07-github-actions.md) →
