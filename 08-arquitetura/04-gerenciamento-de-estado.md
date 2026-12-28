# Padrões de estado

## Em uma frase

Estado previsível responde a duas perguntas: o que está acontecendo e por que mudou.

## Primeiro, classifique

| Tipo | Onde guardar |
|---|---|
| Só de um componente | Estado local |
| Filtro, aba, página | URL |
| Vem do servidor | TanStack Query ou equivalente |
| Formulário | Biblioteca de formulário ou local |
| Compartilhado no cliente | Store |

A maior parte do que se chama "estado global" é, na verdade, **cache do servidor**.

## Por framework

| | Local | Compartilhado |
|---|---|---|
| React | `useState`, `useReducer` | Context, Zustand, Redux Toolkit, Jotai |
| Angular | `signal`, `computed` | Serviço com signals, NgRx |
| Vue / Nuxt | `ref`, `reactive`, `computed` | Pinia; `useState` no Nuxt |

> **Atualização:** O Recoil foi descontinuado. No Vue, o Pinia substituiu o Vuex.

## Exemplo com Pinia

```ts
import { computed, ref } from 'vue'
import { defineStore } from 'pinia'

type Item = { id: string; preco: number }

export const useCarrinho = defineStore('carrinho', () => {
  const itens = ref<Item[]>([])
  const total = computed(() => itens.value.reduce((t, i) => t + i.preco, 0))
  const adicionar = (item: Item) => itens.value.push(item)
  return { itens, total, adicionar }
})
```

Ao desestruturar, use `storeToRefs` ou a reatividade se perde.

## Signals e RxJS

- **Signal:** um valor atual e o que deriva dele.
- **RxJS:** eventos no tempo, como busca com espera, cancelamento e WebSocket.

> **Erros comuns em uma busca com Observables:**
> - Usar `document.getElementById` no construtor, antes de o elemento existir: retorna `null` e falha. Use formulário reativo ou um signal ligado ao campo.
> - Sem `encodeURIComponent`, um `&` na busca quebra o endereço.
> - As inscrições de `interval` e `fromEvent` nunca terminam. Use `takeUntilDestroyed()`.

## Regras

- Não guarde o que dá para **calcular**.
- Um dado, um dono.
- Mude sem mutar, ou use uma ferramenta que cuide disso.

## Para revisar

1. Seu estado global é mesmo do cliente?
2. Onde guardar um filtro de lista?
3. Por que não salvar o total do carrinho?

## Para aprofundar

- [Compartilhar estado](https://react.dev/learn/sharing-state-between-components)
- [O estado do servidor é outro](https://tanstack.com/query/latest/docs/framework/react/guides/does-this-replace-client-state)
- [takeUntilDestroyed](https://angular.dev/ecosystem/rxjs-interop/take-until-destroyed)

---

← [Componentização e módulos](03-modulos.md) · [Índice](../README.md) · [Arquiteturas CSS](05-arquiteturas-css.md) →
