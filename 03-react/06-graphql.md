# Consumindo GraphQL

## Em uma frase

No GraphQL, o cliente pede exatamente os campos de que precisa, em um único endereço.

## REST x GraphQL

| | REST | GraphQL |
|---|---|---|
| Endereços | Um por recurso | Um só |
| Formato da resposta | Definido pelo servidor | Escolhido pelo cliente |
| Cache HTTP | Simples | Exige trabalho no cliente |
| Contrato | OpenAPI (opcional) | Schema tipado obrigatório |
| Bom para | CRUD simples, API pública | Telas que juntam muitos dados |

- **Query** busca; **mutation** altera; **subscription** recebe em tempo real.
- No projeto, uma query `account` traz saldo e transações juntos, em vez de duas chamadas.

## Fluxo

Escreva e teste a operação no **playground** (`/graphql`), com variáveis e token. Só depois leve para o React. Assim você separa erro de query de erro de interface.

## Apollo Client

```ts
// cliente.ts
import { ApolloClient, HttpLink, InMemoryCache } from '@apollo/client'
import { SetContextLink } from '@apollo/client/link/context'

const auth = new SetContextLink(({ headers }) => {
  const token = sessionStorage.getItem('token')
  return { headers: { ...headers, ...(token && { authorization: `Bearer ${token}` }) } }
})

export const cliente = new ApolloClient({
  link: auth.concat(new HttpLink({ uri: 'http://localhost:3000/graphql' })),
  cache: new InMemoryCache(),
})
```

```tsx
// Conta.tsx
import { gql, type TypedDocumentNode } from '@apollo/client'
import { ApolloProvider, useMutation, useQuery } from '@apollo/client/react'
import { cliente } from './cliente'

type Conta = { account: { balance: number } }

const CONTA: TypedDocumentNode<Conta> = gql`
  query GetAccount { account { balance } }
`
const ADICIONAR: TypedDocumentNode<unknown, { input: { type: string; value: number } }> = gql`
  mutation AddTransaction($input: CreateTransactionDto!) {
    addTransaction(input: $input) { id }
  }
`

function Conta() {
  const { data, loading, error } = useQuery(CONTA)
  const [adicionar, { loading: salvando }] = useMutation(ADICIONAR, { refetchQueries: [CONTA] })

  if (loading) return <p>Carregando...</p>
  if (error) return <p role="alert">Não foi possível carregar a conta.</p>
  return (
    <button
      disabled={salvando}
      onClick={() => adicionar({ variables: { input: { type: 'deposit', value: 50 } } }).catch(console.error)}
    >
      Saldo: {data?.account.balance ?? 0}
    </button>
  )
}

export const App = () => (
  <ApolloProvider client={cliente}>
    <Conta />
  </ApolloProvider>
)
```

Os nomes de campos são ilustrativos: confira no schema do projeto.

> **Atualização:** No **Apollo Client 4**, os hooks vêm de `@apollo/client/react`. Na versão 3, tudo vinha de `@apollo/client`.

## Erros

- Um GraphQL pode responder **200 e conter erros**. Verifique `error`, não só o status.
- `refetchQueries` ou a atualização do cache evita saldo desatualizado após a mutation.
- O exemplo da documentação lê o token do `localStorage`. Se o seu projeto usa `sessionStorage`, o login falha. Copiou da documentação? Confira a origem dos dados.

> **Segurança:** em produção, desative o playground e limite a profundidade das consultas. Autorize por campo no servidor.

## Detalhes que evitam bugs

- Antes da resposta, `data` é `undefined`: use `data?.transactions ?? []` ou mostre "carregando".
- Converta `_id` e `createdAt` ao receber, como na [Consumindo APIs REST](05-apis-rest.md).
- Em `refetchQueries`, passe o **documento** importado, e não o nome em texto. Se a consulta for renomeada, o erro aparece na hora.

> **Vale saber:** No GraphQL o verbo comum é POST, mas consultas também podem usar GET, o que permite cache na CDN.

## Para revisar

1. O que é buscar dados demais e de menos (*overfetching* e *underfetching*)?
2. Por que testar no playground antes?
3. Por que status 200 não garante sucesso?

## Para aprofundar

- [Aprenda GraphQL](https://graphql.org/learn/)
- [GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html)
- [Apollo Client](https://www.apollographql.com/docs/react/) · [Autenticação no Apollo](https://www.apollographql.com/docs/react/networking/authentication/) · [GraphQL](https://graphql.org/)

---

← [Consumindo APIs REST](05-apis-rest.md) · [Índice](../README.md) · [Deploy e CI/CD com React](07-deploy-e-ci-cd.md) →
