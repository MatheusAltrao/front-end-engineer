# Tipos de teste

## Em uma frase

Escolha o tipo de teste pelo risco: função isolada, componentes juntos, estrutura da tela ou fluxo completo.

Os exemplos usam um catálogo de filmes.

| Tipo | Pergunta | Ferramenta |
|---|---|---|
| Unitário | Esta função ou componente se comporta bem? | Vitest |
| Integração | As partes funcionam juntas? | Vitest + Testing Library |
| Snapshot | A estrutura mudou sem querer? | Vitest |
| E2E | A pessoa consegue concluir a tarefa? | Playwright |

## Estrutura

```tsx
// busca.test.tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { useState } from 'react'
import { describe, expect, it, vi } from 'vitest'

function Busca({ aoBuscar }: { aoBuscar: (termo: string) => void }) {
  const [termo, setTermo] = useState('')
  return (
    <form role="search" onSubmit={(e) => { e.preventDefault(); aoBuscar(termo.trim()) }}>
      <label>Filme <input value={termo} onChange={(e) => setTermo(e.target.value)} /></label>
      <button disabled={!termo.trim()}>Buscar</button>
    </form>
  )
}

describe('Busca', () => {
  it('envia o termo sem espaços nas pontas', async () => {
    const aoBuscar = vi.fn()
    render(<Busca aoBuscar={aoBuscar} />)
    await userEvent.type(screen.getByLabelText('Filme'), ' Matrix ')
    await userEvent.click(screen.getByRole('button', { name: 'Buscar' }))
    expect(aoBuscar).toHaveBeenCalledExactlyOnceWith('Matrix')
  })

  it('não permite buscar vazio', () => {
    render(<Busca aoBuscar={vi.fn()} />)
    expect(screen.getByRole('button', { name: 'Buscar' })).toBeDisabled()
  })
})
```

Três partes: **preparar**, **agir** e **verificar**. `describe` agrupa, `it` é um caso, `vi.fn()` registra chamadas.

## Como encontrar elementos

Prefira, nesta ordem: `getByRole`, `getByLabelText`, `getByText` e, por último, `getByTestId`. Se não dá para achar pela função do elemento, talvez a tela tenha problema de acessibilidade.

- `getBy`: deve existir agora.
- `queryBy`: para verificar que **não** existe.
- `findBy`: vai aparecer depois.

## Dicas

- A importação automática do editor pode trazer `describe` de `node:test`, e o teste falha. Confira que vem de `vitest`.
- Só verificar que o componente aparece protege pouco. Teste o que ele **faz**.
- Snapshot grande ninguém lê: vira "atualizar e seguir". Use em trechos pequenos.

## Snapshot e E2E

**Snapshot:** quando falha, veja se a mudança foi de propósito. Só então atualize (tecla `u`). Se foi erro, corrija o componente.

**E2E:** o exemplo busca um filme e o adiciona aos favoritos.

```ts
// e2e/filme.spec.ts
import { expect, test } from '@playwright/test'

test('adiciona um filme aos favoritos', async ({ page }) => {
  await page.goto('/')
  await page.getByLabel('Filme').fill('Matrix')
  await page.getByRole('button', { name: 'Buscar' }).click()
  await page.getByRole('link', { name: 'Matrix', exact: true }).click()
  await expect(page).toHaveURL(/\/filmes\//)
  await page.getByRole('button', { name: 'Favoritar' }).click()
  await expect(page.getByText('Adicionado aos favoritos')).toBeVisible()
})
```

- Arquivos `.spec.ts` separam o E2E dos `.test.tsx`.
- `{ exact: true }` evita achar "Resultados para Matrix".
- `--ui` mostra cada passo; sem ele, roda no terminal e em paralelo.
- Cada teste começa do zero: abra a página de novo.

> **Teste instável:** se ele falha às vezes, reabrir a ferramenta ou aumentar a espera só esconde o problema. Passar 7 em cada 10 vezes não é aceitável: o time deixa de confiar. Troque a espera fixa por `expect(...)`, que tenta de novo sozinho.

## Para revisar

1. Quando usar `queryBy` em vez de `getBy`?
2. Por que preferir `getByRole`?
3. O que um snapshot não garante?

## Para aprofundar

- [Prioridade das queries](https://testing-library.com/docs/queries/about)
- [Snapshots no Vitest](https://vitest.dev/guide/learn/snapshots.html)
- [Boas práticas do Playwright](https://playwright.dev/docs/best-practices)

---

← [Por que testar, e o que testar](01-conceitos.md) · [Índice](../README.md) · [Ferramentas](03-ferramentas.md) →
