# Aula 1 - Gestão de Estado com Redux

> Fase 2 · React Avançado · Prof. Vinicios Neves · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?c=16562&id=613035) · [Código](https://github.com/viniciosneves/fiap-react-avancado-redux)

O projeto do módulo é o **Bytebank**, um banco fictício com saldo, extrato e novas transações.

## Em uma frase

O Redux guarda o estado global em uma store, e só ações podem mudá-lo.

## As peças

| Peça | Papel |
|---|---|
| Store | Reúne todo o estado global |
| Slice | Uma fatia por assunto: estado inicial, reducers e ações |
| Action | Descreve o que aconteceu |
| Reducer | Calcula o próximo estado |
| Selector | Lê ou calcula algo do estado |

O Redux antigo exigia escrever ações, tipos e reducers à mão. O **Redux Toolkit** é o jeito recomendado hoje.

## Exemplo

```ts
// store.ts
import { configureStore, createSelector, createSlice, type PayloadAction } from '@reduxjs/toolkit'

export interface Transacao {
  id: string
  tipo: 'Depósito' | 'Saque' | 'Transferência'
  valor: number
  data: string // ISO
}

const transacoes = createSlice({
  name: 'transacoes',
  initialState: { lista: [] as Transacao[] },
  reducers: {
    adicionar(state, action: PayloadAction<Transacao>) {
      state.lista.push(action.payload)
    },
  },
})

export const { adicionar } = transacoes.actions
export const store = configureStore({ reducer: { transacoes: transacoes.reducer } })
export type RootState = ReturnType<typeof store.getState>

export const selecionarSaldo = createSelector(
  (s: RootState) => s.transacoes.lista,
  (lista) => lista.reduce((t, x) => t + (x.tipo === 'Depósito' ? x.valor : -x.valor), 0),
)
```

```tsx
// Saldo.tsx
import { Provider, useDispatch, useSelector } from 'react-redux'
import { adicionar, selecionarSaldo, store } from './store'

function Saldo() {
  const saldo = useSelector(selecionarSaldo)
  const dispatch = useDispatch()
  const depositar = () =>
    dispatch(adicionar({
      id: crypto.randomUUID(),
      tipo: 'Depósito',
      valor: 50,
      data: new Date().toISOString(),
    }))
  return <button onClick={depositar}>Saldo: {saldo}</button>
}

export const App = () => (
  <Provider store={store}>
    <Saldo />
  </Provider>
)
```

> **Complemento:** o `push` parece mutar o estado, mas o Toolkit usa Immer e gera um estado novo. Isso só vale **dentro** do `createSlice`.

## Dados serializáveis

Guardar um `Date` na store gera aviso no console. Salve com `toISOString()` e converta com `new Date()` na hora de exibir.

## Selector memorizado

`createSelector` só recalcula quando a entrada muda. Vale para filtros e somas. Se você apenas lê um campo, `useSelector` direto basta.

## Alternativas do próprio React

- **`useState`:** estado simples de um componente.
- **`useReducer`:** várias mudanças relacionadas, no mesmo componente.
- **`useContext`:** compartilhar valores que mudam pouco, como tema.
- **Redux:** estado global grande, com muitas mudanças e necessidade de rastreio.

> **Correção sobre o `use` do React 19:** o texto cria a promessa **dentro** do componente (`use(fetchUser(id))`). Isso gera uma nova promessa a cada renderização e trava o carregamento. Crie a promessa fora, em um componente de servidor, ou use uma biblioteca com cache, e envolva com `<Suspense>`.

> **Complemento:** para dados que vêm da API, prefira TanStack Query ou RTK Query. Redux não precisa guardar cópia do servidor.

## No fim dos vídeos: saldo

O saldo **não é estado**: é calculado das transações por um selector que usa outro selector. Um número a mais no store seria um número a mais para ficar errado.

O `reduce` do array não é o *reducer* do Redux: só o nome é parecido.

> **Atenção:** no vídeo, saque e transferência são guardados como valor **negativo** e somados. O exemplo desta nota guarda positivo e decide pelo tipo. Os dois funcionam; escolha **um** e não misture. Para dinheiro, prefira centavos inteiros.

## Leitura indicada (não resumida)

- [Primeiros passos com Redux](https://redux.js.org/introduction/getting-started)
- [useReducer](https://react.dev/reference/react/useReducer) e [useContext](https://react.dev/reference/react/useContext)

## Para revisar

1. Por que não colocar um `Date` na store?
2. Quando `createSelector` ajuda?
3. O que torna seguro o `push` dentro do slice?
