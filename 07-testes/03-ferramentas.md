# Ferramentas

## Em uma frase

Vitest com Testing Library para lógica e componentes; Playwright para o navegador de verdade.

Exemplo de cenário: uma loja virtual em React, com busca, carrinho e login.

| Ferramenta | Papel | Alternativa |
|---|---|---|
| Vitest | Executa testes; reaproveita a configuração do Vite | Jest |
| Testing Library | Interage com a tela como uma pessoa | |
| jsdom | Simula o navegador | Vitest Browser Mode |
| Playwright | Navegador real (Chromium, Firefox, WebKit) | Cypress |

Projeto que já usa Jest e funciona não precisa migrar.

## Configurar

```bash
npm i -D vitest jsdom @testing-library/react @testing-library/dom \
  @testing-library/user-event @testing-library/jest-dom
npm init playwright@latest
```

```js
// vitest.config.js
import react from '@vitejs/plugin-react'
import { configDefaults, defineConfig } from 'vitest/config'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./setup.js'],
    exclude: [...configDefaults.exclude, 'e2e/**'],
  },
})
```

```js
// setup.js
import '@testing-library/jest-dom/vitest'
```

- `globals: true` permite que a Testing Library limpe a tela entre os testes.
- Separe os testes E2E: o Vitest não sabe executar arquivos do Playwright.

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: './e2e',
  retries: process.env.CI ? 2 : 0,
  use: { baseURL: 'http://localhost:4173', trace: 'on-first-retry' },
  projects: [
    { name: 'desktop', use: { ...devices['Desktop Chrome'] } },
    { name: 'celular', use: { ...devices['Pixel 7'] } },
  ],
  webServer: {
    command: 'npm run build && npm run preview',
    url: 'http://localhost:4173',
    reuseExistingServer: !process.env.CI,
  },
})
```

> **Atenção:** WebKit no Playwright **não é** o Safari real, e `devices` simula tamanho e toque, não o aparelho. Para casos críticos, teste também em aparelho.

## Úteis no Playwright

- `npx playwright codegen`: grava cliques e gera código. Revise antes de usar.
- `npx playwright test --ui`: execução visual, passo a passo.
- `trace`: histórico completo da falha, ótimo no CI.

## Para revisar

1. Por que separar os testes E2E dos demais?
2. O que o `trace` mostra que o log não mostra?
3. Quando manter o Jest?

## Para aprofundar

- [Comparações do Vitest](https://vitest.dev/guide/comparisons.html)
- [Primeiros passos com Playwright](https://playwright.dev/docs/intro)

---

← [Tipos de teste](02-tipos-de-teste.md) · [Índice](../README.md) · [Testes automatizados com Playwright](04-testes-automatizados.md) →
