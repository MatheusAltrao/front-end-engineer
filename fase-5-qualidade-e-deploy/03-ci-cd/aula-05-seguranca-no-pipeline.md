# Aula 5 - Segurança e Compliance em Pipelines

> Fase 5 · Integração Contínua e Entrega Contínua (CI/CD) para Front-end · Prof. Douglas · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=682323&c=17780)

## Em uma frase

O pipeline tem as chaves da produção: dê a ele o mínimo e desconfie de código de terceiros.

## Segredos

- Guarde em *Secrets*, por ambiente.
- Prefira **OIDC** para AWS, Azure e Google Cloud: credencial de minutos, sem chave guardada.
- Troque periodicamente e **na hora** se vazar.

> **Correção:** o texto diz que o segredo *nunca* aparece nos logs. O GitHub esconde o valor exato, mas um valor transformado (em Base64, por exemplo) ou parte dele pode aparecer. Não imprima segredos.

## Ações de terceiros

Uma *tag* pode ser trocada por quem controla a ação. Foi o que aconteceu com `tj-actions/changed-files` em março de 2025. Para terceiros, fixe o **commit**:

```yaml
- uses: dono/acao@0123456789abcdef0123456789abcdef01234567 # v2.1.0
```

O Dependabot atualiza esses números:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule: { interval: weekly }
  - package-ecosystem: npm
    directory: /
    schedule: { interval: weekly }
```

## Injeção no workflow

O título de um PR é escrito por qualquer pessoa. Não coloque direto no `run`:

```yaml
# errado: run: echo "${{ github.event.pull_request.title }}"
- run: echo "$TITULO"
  env:
    TITULO: ${{ github.event.pull_request.title }}
```

Cuidado com `pull_request_target`: ele roda com acesso a segredos. Nunca execute nele o código do PR.

## Verificar falhas

```yaml
name: Segurança
on: [pull_request]
permissions:
  contents: read
jobs:
  dependencias:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with: { node-version: 24, cache: npm }
      - run: npm ci --ignore-scripts
      - run: npx snyk test --severity-threshold=high
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

> **Correções:**
> - O exemplo do texto roda `snyk test` sem instalar e sem token: falha.
> - `snyk test` analisa **dependências** (SCA). A análise do código (SAST) é `snyk code test`.

PR vindo de *fork* não recebe segredos: essa etapa falhará nele, por segurança.

## Controle

- Pelo menos duas pessoas no caminho até a produção.
- Exigir ramo atualizado antes do merge, como mostra o vídeo, ou usar *merge queue*.
- `CODEOWNERS` para `.github/workflows/`: quem muda o pipeline muda a segurança.

## Para revisar

1. Por que fixar o commit de uma ação?
2. Que risco há no título de um PR?
3. O que OIDC elimina?
