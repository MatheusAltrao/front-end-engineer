# Testes automatizados com Playwright

## Em uma frase

Teste o que é crítico, isole o que é externo e deixe cada teste começar limpo.

## Unitário: um detalhe que engana

```ts
// moeda.test.ts
import { expect, it } from 'vitest'

const formatar = (valor: number) =>
  new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(valor)

it('formata em reais', () => {
  expect(formatar(236.59)).not.toBe('R$ 236,59')
  expect(formatar(236.59)).toBe('R$\u00a0236,59')
})
```

O `Intl` põe um espaço **que não quebra linha** depois de `R$`. Na mensagem de erro, os dois textos parecem iguais.

## Mock, spy e limpeza

| Recurso | Serve para |
|---|---|
| `vi.fn()` | Função falsa |
| `vi.spyOn(obj, 'metodo')` | Observar (ou trocar) um método real |
| `vi.mock('./api')` | Trocar um módulo |
| `vi.useFakeTimers()` | Controlar o tempo |

```ts
// carrinho.test.ts
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest'

type Item = { id: string; precoCentavos: number; quantidade: number }
const ler = (): Item[] => JSON.parse(localStorage.getItem('carrinho') ?? '[]')

function adicionar(novo: Omit<Item, 'quantidade'>) {
  const itens = ler()
  const atual = itens.find((i) => i.id === novo.id)
  if (atual) atual.quantidade++
  else itens.push({ ...novo, quantidade: 1 })
  localStorage.setItem('carrinho', JSON.stringify(itens))
}
const total = () => ler().reduce((s, i) => s + i.precoCentavos * i.quantidade, 0)

describe('carrinho', () => {
  beforeEach(() => localStorage.clear())
  afterEach(() => vi.restoreAllMocks())

  it('soma a quantidade do mesmo produto', () => {
    adicionar({ id: '1', precoCentavos: 49999 })
    adicionar({ id: '1', precoCentavos: 49999 })
    expect(ler()).toHaveLength(1)
    expect(total()).toBe(99998)
  })

  it('começa vazio, sem sobra do teste anterior', () => {
    expect(total()).toBe(0)
  })

  it('grava uma vez por inclusão', () => {
    const gravar = vi.spyOn(Storage.prototype, 'setItem')
    adicionar({ id: '2', precoCentavos: 100 })
    expect(gravar).toHaveBeenCalledOnce()
  })
})
```

Exagerar no mock faz o teste passar com o sistema quebrado. Troque só o que é externo: rede, relógio, pagamento. Para rede, o **MSW** simula a API sem mudar o código.

## Qual teste para cada parte

| Parte | Teste |
|---|---|
| Formatação e cálculo | Unitário |
| Produto + carrinho | Integração |
| Banner fixo da home | Visual (imagem) |
| Login, compra | E2E |

## E2E

```ts
// e2e/login.spec.ts
import { expect, test } from '@playwright/test'

test('entra e vê os pedidos', async ({ page }) => {
  await page.goto('/')
  await page.getByRole('button', { name: 'Minha Conta' }).click()
  await page.getByLabel('E-mail').fill(process.env.E2E_EMAIL!)
  await page.getByLabel('Senha').fill(process.env.E2E_SENHA!)
  await page.getByRole('button', { name: 'Entrar' }).click()
  await expect(page.getByRole('heading', { name: 'Meus pedidos' })).toBeVisible()
})

test('página do produto não mudou', async ({ page }) => {
  await page.goto('/produtos/mochila-azul')
  await expect(page.getByRole('heading', { level: 1 })).toBeVisible()
  await expect(page).toHaveScreenshot({ maxDiffPixelRatio: 0.01 })
})
```

> **Erro comum:** Usar `waitForTimeout(1000)` antes da captura. Tempo fixo deixa o teste lento e instável. Espere algo **visível**; o Playwright já aguarda e tenta de novo. Um limite de 5% de diferença também é alto: um botão pode sumir sem o teste perceber.

- Imagens variam entre sistemas. Gere a referência no **mesmo ambiente** do CI.
- Use conta e banco de teste, nunca os de produção.
- Teste que falha às vezes deve ser corrigido ou removido: ele ensina o time a ignorar falhas.

## A compra completa

O E2E percorre produto → tamanho e cor → carrinho → quantidade 2 → login → endereço → pagamento → "Pedido confirmado". Outro teste entra na conta e confere se há pedidos.

- **Pick locator:** botão do `--ui` que sugere o melhor seletor ao clicar no elemento.
- `data-testid` só onde há elementos parecidos, como vários preços na mesma tela.
- `toHaveText` e `toContainText` leem o elemento. `toBe` compara valores e **não** serve para um locator.
- Para "pelo menos um": `await expect(page.getByTestId('pedido')).not.toHaveCount(0)`.

> **Atenção:** Teste de cadastro costuma passar uma vez e depois falhar, porque o e-mail já existe. Crie dados únicos ou limpe o banco:
>
> ```ts
> const email = `teste+${crypto.randomUUID()}@exemplo.com`
> ```

> **Erro comum:** Comparar o total com um valor que vem do banco real, como `R$ 1.699`. Se o preço mudar, o teste quebra. Use um banco de teste com dados fixos.

Também dá para entrar uma vez, salvar a sessão com `storageState` e reaproveitar nos outros testes.

## Para revisar

1. Por que o teste de moeda pode falhar com textos aparentemente iguais?
2. O que trocar por mock e o que manter real?
3. O que usar no lugar de `waitForTimeout`?

## Para aprofundar

- [Locators](https://playwright.dev/docs/locators)
- [Comparação visual](https://playwright.dev/docs/test-snapshots)
- [Autenticação nos testes](https://playwright.dev/docs/auth)

---

← [Ferramentas](03-ferramentas.md) · [Índice](../README.md) · [Bugs e feedback](05-bugs-e-feedback.md) →
