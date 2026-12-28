# Aula 6 - Integração com GraphQL

> Fase 2 · React Avançado · Prof. Vinicios Neves · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?c=16562&id=613040) · [Código](https://github.com/viniciosneves/fiap-react-avancado-graphql)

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

## Fluxo do professor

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

> **Atualização:** no **Apollo Client 4**, os hooks vêm de `@apollo/client/react`. A aula usa a versão 3, que importava tudo de `@apollo/client`.

## Erros

- Um GraphQL pode responder **200 e conter erros**. Verifique `error`, não só o status.
- `refetchQueries` ou a atualização do cache evita saldo desatualizado após a mutation.
- No vídeo, o login falha porque o exemplo da documentação lia `localStorage` e o projeto usava `sessionStorage`. Copiou da documentação? Confira a origem dos dados.

> **Complemento de segurança:** em produção, desative o playground e limite a profundidade das consultas. Autorize por campo no servidor.

## No fim dos vídeos

- Antes da resposta, `data` é `undefined`: use `data?.transactions ?? []` ou mostre "carregando".
- Converta `_id` e `createdAt` ao receber, como na [aula 5](aula-05-apis-rest.md).
- Em `refetchQueries`, passe o **documento** importado, e não o nome em texto. Se a consulta for renomeada, o erro aparece na hora.

> **Correção:** o vídeo diz que no GraphQL o verbo é sempre POST. É o comum, mas consultas também podem usar GET, o que permite cache na CDN.

## Leitura indicada (não resumida)

- [Apollo Client](https://www.apollographql.com/docs/react/) · [Autenticação no Apollo](https://www.apollographql.com/docs/react/networking/authentication/) · [GraphQL](https://graphql.org/)

## Para revisar

1. O que é buscar dados demais e de menos (*overfetching* e *underfetching*)?
2. Por que testar no playground antes?
3. Por que status 200 não garante sucesso?
