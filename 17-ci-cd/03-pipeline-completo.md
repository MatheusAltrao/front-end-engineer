# Montar um pipeline

## Em uma frase

O pipeline instala de forma idêntica, verifica, compila e só então publica.

> **Mudou:**
> - **Create React App** foi descontinuado em 2025. Use Vite: `npm create vite@latest meu-app -- --template react-ts`.
> - Node 18 está sem suporte desde abril de 2025. Use a versão LTS atual.

```yaml
name: CI/CD
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  verificar:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npx tsc --noEmit
      - run: npm test -- --run
      - run: npm run build

  publicar:
    needs: verificar
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    timeout-minutes: 15
    env:
      VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
      VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
      VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
    steps:
      - uses: actions/checkout@v6
      - run: npm i -g vercel
      - run: vercel pull --yes --environment=production --token="$VERCEL_TOKEN"
      - run: vercel build --prod --token="$VERCEL_TOKEN"
      - run: vercel deploy --prebuilt --prod --token="$VERCEL_TOKEN"
```

## Pontos importantes

- **`npm ci`**, não `npm install`: respeita o `package-lock.json` e falha se estiver diferente.
- `needs` define a ordem. Sem ele, os jobs rodam **ao mesmo tempo**.
- Cada job é uma máquina nova: os arquivos não passam de um para outro sem *artifact*.
- `concurrency` cancela a verificação antiga quando há novo envio no PR, mas não interrompe um deploy.
- Desligue o deploy automático da Vercel se usar este fluxo.
- `--run` é do Vitest, para não ficar em modo de observação.

## Se falhar

1. Abra o **primeiro** erro; os outros costumam ser consequência.
2. Repita o comando localmente após `npm ci`.
3. Diferença comum: maiúsculas no nome do arquivo. O Linux do CI diferencia; Windows e macOS, em geral, não.

## Para revisar

1. Por que `npm ci`?
2. O que acontece sem `needs`?
3. Por que um import funciona no Windows e falha no CI?

## Para aprofundar

- [Build e teste de Node.js](https://docs.github.com/en/actions/tutorials/build-and-test-code/nodejs)
- [Playwright em CI](https://playwright.dev/docs/ci-intro)
- [Cache de dependências](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching)

---

← [Primeiros workflows](02-primeiros-workflows.md) · [Índice](../README.md) · [Branches e ambientes](04-branches-e-ambientes.md) →
