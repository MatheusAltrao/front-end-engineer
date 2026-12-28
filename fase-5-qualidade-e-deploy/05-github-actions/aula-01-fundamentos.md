# Aula 1 - Introdução e Fundamentos

> Fase 5 · GitHub Actions · Prof. Gustavo Scarpim · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=682341&c=17780)

## Em uma frase

Um evento dispara um workflow; ele tem jobs, que rodam em máquinas e executam passos.

| Termo | O que é |
|---|---|
| Workflow | Arquivo YAML em `.github/workflows` |
| Evento | O que dispara: `push`, `pull_request`, `schedule`, `workflow_dispatch` |
| Job | Conjunto de passos na mesma máquina |
| Step | Um comando (`run`) ou uma ação (`uses`) |
| Action | Passo pronto e reutilizável |
| Runner | A máquina que executa |

Jobs rodam **em paralelo**, salvo com `needs`. Steps rodam em ordem.

```yaml
name: Testes
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
jobs:
  testar:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        node: [22, 24]
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: ${{ matrix.node }}
          cache: npm
      - run: npm ci
      - run: npm test
      - name: Guardar relatório
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: relatorio-${{ matrix.node }}
          path: coverage/
          if-no-files-found: ignore
```

- `matrix` repete o job para cada versão. Teste só as que você **suporta**.
- `if: always()` roda mesmo após falha.
- `${{ }}` lê valores do contexto, segredos e variáveis.

> **Atualização:** os exemplos do texto usam `actions/checkout@v2`, muito antiga. Confira a versão atual na página de cada ação.

> **Atenção:** `schedule` usa horário UTC, pode atrasar e só roda no ramo padrão. Em repositório público sem atividade por 60 dias, é desativado.

## Reaproveitar

- **Composite action:** junta passos repetidos.
- **Reusable workflow** (`workflow_call`): compartilha um fluxo inteiro entre repositórios.

Para validar o arquivo antes de enviar, use o [actionlint](https://github.com/rhysd/actionlint).

## Para revisar

1. Qual a diferença entre job e step?
2. Por que um arquivo criado em um job não aparece em outro?
3. Quando `matrix` é desperdício?
