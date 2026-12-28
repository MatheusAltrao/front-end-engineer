# Otimizações de renderização

## Em uma frase

Meça primeiro; otimizar sem um problema visível só adiciona custo e complexidade.

## Encontrar o problema

1. **Profiler do React DevTools:** quem renderizou, quanto demorou e por quê.
2. **Lighthouse e Web Vitals:** carregamento e resposta na visão do usuário.
3. **Aba de rede:** tamanho e ordem dos arquivos.

## Qual recurso usar

| Problema | Recurso |
|---|---|
| Código grande e pouco usado no carregamento inicial | `lazy` + `Suspense` |
| Componente **caro** renderiza com as mesmas props | `memo` |
| Cálculo caro se repete | `useMemo` |
| Função nova a cada render quebra o `memo` do filho | `useCallback` |

```tsx
import { lazy, memo, Suspense, useCallback, useMemo, useState } from 'react'

const Item = memo(function Item({ nome, onRemover }: { nome: string; onRemover: (n: string) => void }) {
  return <li>{nome} <button onClick={() => onRemover(nome)}>Remover</button></li>
})

export function Lista({ inicial }: { inicial: string[] }) {
  const [itens, setItens] = useState(inicial)
  const [busca, setBusca] = useState('')

  const visiveis = useMemo(() => itens.filter((i) => i.includes(busca)), [itens, busca])
  const remover = useCallback((n: string) => setItens((a) => a.filter((i) => i !== n)), [])

  return (
    <>
      <input value={busca} onChange={(e) => setBusca(e.target.value)} aria-label="Buscar" />
      <ul>{visiveis.map((i) => <Item key={i} nome={i} onRemover={remover} />)}</ul>
    </>
  )
}

const Grafico = lazy(async () => ({ default: () => <p>Gráfico pesado</p> }))

export const Painel = () => (
  <Suspense fallback={<p>Carregando...</p>}>
    <Grafico />
  </Suspense>
)
```

Em um projeto real, use `lazy(() => import('./Grafico'))`. Declare o `lazy` fora do componente.

## Cuidados

- `memo` compara as props por referência. Objeto ou função criados na hora anulam o efeito.
- `useCallback` sozinho não evita render: só ajuda junto de `memo` ou como dependência de efeito.
- Antes de memorizar, tente **descer o estado** para perto de quem o usa.
- `Suspense` espera componentes `lazy` e bibliotecas compatíveis. Um `fetch` dentro de `useEffect` não o ativa.
- Não use `lazy` no que aparece logo no topo da página.

> **Vale saber:** O **React Compiler** (estável desde outubro de 2025) memoriza automaticamente. Com ele ativo, `memo`, `useMemo` e `useCallback` manuais passam a ser exceção.

> **Métricas:** as Core Web Vitals atuais são **LCP** (carregamento), **INP** (resposta) e **CLS** (estabilidade). FCP e TTI aparecem em guias mais antigos.

## Para revisar

1. Por que `useCallback` sem `memo` costuma ser inútil?
2. Que componente merece `lazy`?
3. Como provar que uma otimização funcionou?

## Para aprofundar

- [memo](https://react.dev/reference/react/memo)
- [React Compiler](https://react.dev/learn/react-compiler/introduction)
- [Talvez você não precise de um efeito](https://react.dev/learn/you-might-not-need-an-effect)
- [INP](https://web.dev/articles/inp)

---

← [Estado atômico: de Recoil a Jotai](02-estado-atomico.md) · [Índice](../README.md) · [TypeScript com React](04-typescript-com-react.md) →
