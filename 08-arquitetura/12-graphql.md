# GraphQL no servidor

## Em uma frase

O schema é o contrato; os resolvers buscam os dados; a complexidade sai do cliente e vai para o servidor.

A comparação com REST e o uso no cliente estão em [GraphQL no React](../03-react/06-graphql.md). Aqui, o lado do servidor.

## Schema

```graphql
type Query {
  usuario(id: ID!): Usuario
  usuarios(primeiros: Int! = 20, depoisDe: String): [Usuario!]!
}

type Mutation {
  criarUsuario(input: CriarUsuarioInput!): Usuario!
}

input CriarUsuarioInput {
  nome: String!
  email: String!
}

type Usuario {
  id: ID!
  nome: String!
  compras: [Compra!]!
}

type Compra {
  id: ID!
  total: Int!
}
```

`!` indica que nunca vem nulo. Use `input` para agrupar argumentos de mutation.

## Resolvers

```js
import DataLoader from 'dataloader'

export const criarContexto = (db, usuario) => ({
  db,
  usuario,
  comprasPorUsuario: new DataLoader(async (ids) => {
    const compras = await db.compras.porUsuarios(ids)
    return ids.map((id) => compras.filter((c) => c.usuarioId === id))
  }),
})

export const resolvers = {
  Query: {
    usuario: (_, { id }, ctx) => ctx.db.usuarios.porId(id),
  },
  Mutation: {
    criarUsuario: (_, { input }, ctx) => {
      if (!ctx.usuario) throw new Error('Não autenticado')
      return ctx.db.usuarios.criar(input)
    },
  },
  Usuario: {
    compras: (usuario, _, ctx) => ctx.comprasPorUsuario.load(usuario.id),
  },
}
```

- Se as compras vierem vazias, provavelmente falta o **resolver do campo** `compras`.
- **Problema N+1:** listar 20 usuários com compras faria 21 consultas. O **DataLoader** junta em duas. Crie um por requisição, para não misturar dados de usuários.

> **Confira sempre:**
> - O nome do campo na query é o mesmo do schema (`user` não é `users`).
> - A variável criada no resolver é a que você salva e devolve.

## Produção

- Autorize por objeto e campo, não só no login.
- Limite profundidade, custo e paginação: uma consulta aninhada pode derrubar o banco.
- Desligar a introspecção ajuda pouco sozinho; prefira aceitar só consultas conhecidas quando a API for interna.
- Não exponha o erro interno na resposta.
- Evolua com `@deprecated`, sem remover campo em uso.

## Projeto prático

API GraphQL de uma biblioteca (livros, autores e empréstimos) com Clean Architecture, autorização por campo e DataLoader para evitar N+1. Escreva testes dos casos de uso sem subir o servidor.

> **Dica:** Resolver é **adaptador**: chama o caso de uso e devolve o resultado. A regra não fica nele.

## Para revisar

1. O que é o problema N+1?
2. Por que um DataLoader por requisição?
3. Em que camada fica o resolver?

## Para aprofundar

- [Aprenda GraphQL](https://graphql.org/learn/)
- [DataLoader](https://github.com/graphql/dataloader)
- [GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html)
- [Como desenhar um schema](https://www.howtographql.com/) · [Especificação](https://spec.graphql.org/)

---

← [Arquitetura com cloud](11-cloud.md) · [Índice](../README.md) · [Arquitetura de microfrontends](../09-microfrontends/01-arquitetura.md) →
