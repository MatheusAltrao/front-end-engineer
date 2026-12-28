# Aula 2 - Fundamentos de CI/CD e Integração com GitHub Actions

> Fase 5 · Integração Contínua e Entrega Contínua (CI/CD) para Front-end · Prof. Douglas · 4 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=682320&c=17780)

## Em uma frase

A melhor ferramenta de CI costuma ser a que já vem com o seu repositório.

| Ferramenta | Destaque | Atenção |
|---|---|---|
| GitHub Actions | Integrado ao GitHub, muitas ações prontas | Minutos limitados em repositório privado |
| GitLab CI | Completo e integrado ao GitLab | |
| CircleCI | Bom desempenho | Recursos pagos |
| Bitbucket Pipelines | Integra com Jira | Limites do plano gratuito |
| Jenkins | Controle total | Você instala, atualiza e protege |

> **Atualização:** o texto indica o Travis CI para código aberto. O plano gratuito amplo acabou, e a maioria dos projetos migrou.

## Primeiro workflow

`.github/workflows/lint.yml`

```yaml
name: Lint
on:
  pull_request:
  workflow_dispatch:
permissions:
  contents: read
jobs:
  lint:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run lint
```

- `workflow_dispatch` cria um botão para rodar à mão.
- `permissions` limita o que o token automático pode fazer.
- `timeout-minutes` evita gastar horas em um processo travado (o padrão é 6 horas).

No vídeo, o Stylelint reprova o CSS com sete erros. É a ideia: regra de estilo quem cobra é a máquina, não a pessoa na revisão.

## Publicar na Vercel

| Forma | Quando |
|---|---|
| Integração com o GitHub | Padrão: cada PR ganha um endereço de teste, sem configurar |
| CLI no Actions | Precisa controlar a ordem ou a aprovação |

Escolha **uma**. As duas juntas publicam em dobro.

## Para revisar

1. Para que serve `workflow_dispatch`?
2. Por que limitar `permissions`?
3. Quando usar a CLI da Vercel no pipeline?
