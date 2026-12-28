# Estado atômico: de Recoil a Jotai

> **Atenção:** O Recoil foi **descontinuado**: o repositório foi arquivado em janeiro de 2025 e a biblioteca não funciona com React 19. Estude o conceito e use **Jotai** em projetos novos.

## Em uma frase

O estado é dividido em **átomos** independentes, e cada componente só renderiza quando os átomos que usa mudam.

## Redux x estado atômico

| | Redux | Recoil / Jotai |
|---|---|---|
| Estrutura | Uma store com fatias | Muitos átomos |
| Mudança | Por ações | Direto no átomo |
| Código inicial | Mais | Menos |
| Rastreio | Forte (DevTools) | Mais solto |
| Bom para | Regras centralizadas | Estados pequenos e independentes |

## Conceitos do Recoil

| Recurso | Para quê |
|---|---|
| `RecoilRoot` | Envolve a aplicação |
| `atom` | Pedaço do estado, com `key` **única** |
| `selector` | Valor derivado de átomos |
| `useRecoilValue` | Só ler |
| `useSetRecoilState` | Só escrever, sem renderizar ao mudar |
| `atomFamily` | Um átomo por parâmetro, como por ID |

## O mesmo com Jotai

```ts
// transacoes.ts
import { atom, useSetAtom } from 'jotai'

type Transacao = { id: string; tipo: 'Depósito' | 'Saque'; valor: number }

export const transacoesAtom = atom<Transacao[]>([])

export const saldoAtom = atom((get) =>
  get(transacoesAtom).reduce((t, x) => t + (x.tipo === 'Depósito' ? x.valor : -x.valor), 0),
)

export function useAdicionarTransacao() {
  const setLista = useSetAtom(transacoesAtom)
  return (nova: Omit<Transacao, 'id'>) =>
    setLista((lista) => [...lista, { ...nova, id: crypto.randomUUID() }])
}
```

```tsx
// Saldo.tsx
import { useAtomValue } from 'jotai'
import { saldoAtom, useAdicionarTransacao } from './transacoes'

export function Saldo() {
  const saldo = useAtomValue(saldoAtom)
  const adicionar = useAdicionarTransacao()
  return (
    <button onClick={() => adicionar({ tipo: 'Depósito', valor: 50 })}>Saldo: {saldo}</button>
  )
}
```

## Esconda a escrita em um hook

Esquecer um `parseFloat` faz o valor ser salvo como texto. Se cada componente escrever direto no átomo, esse erro se repete em vários lugares. Um hook como `useAdicionarTransacao` concentra a regra.

> **Erro comum:** Chamar `.filter` em uma tarefa única, que é um objeto, dentro do `selectorFamily`. O filtro precisa receber uma **lista**.

> **Vale saber:** Gerar ID com `lista.length + 1` repete valores depois de uma exclusão. Use `crypto.randomUUID()` ou o ID do servidor.

## Para revisar

1. O que diferencia um átomo de um seletor?
2. Por que criar um hook para escrever no estado?
3. Por que não iniciar um projeto novo com Recoil?

## Para aprofundar

- [Estrutura do estado](https://react.dev/learn/choosing-the-state-structure)
- [Hooks próprios](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [Tutorial do Recoil](https://recoiljs.org/docs/basic-tutorial/intro)
- [Jotai](https://jotai.org/)

---

← [Estado global com Redux Toolkit](01-redux.md) · [Índice](../README.md) · [Otimizações de renderização](03-otimizacoes.md) →
