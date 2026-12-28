# Aula 6 - Arquiteturas Baseadas em GraphQL

> Fase 4 · Arquiteturas Avançadas e Clean Architecture para Web · Prof. Matheus Pérez · 2 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=647989&c=17474)

## Em uma frase

O schema é o contrato; os resolvers buscam os dados; a complexidade sai do cliente e vai para o servidor.

A comparação com REST e o uso no cliente estão em [React, aula 6](../../fase-2-frameworks-e-microfrontends/04-react-avancado/aula-06-graphql.md). Aqui, o lado do servidor.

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

- No vídeo, as compras vêm vazias porque falta o **resolver do campo** `compras`. É o que a última parte resolve.
- **Problema N+1:** listar 20 usuários com compras faria 21 consultas. O **DataLoader** junta em duas. Crie um por requisição, para não misturar dados de usuários.

> **Correções no texto:**
> - A query que "retorna todos os usuários" usa `user`; o campo é `users`.
> - O resolver cria `newUser`, mas salva `user`, que não existe.

## Produção

- Autorize por objeto e campo, não só no login.
- Limite profundidade, custo e paginação: uma consulta aninhada pode derrubar o banco.
- Desligar a introspecção ajuda pouco sozinho; prefira aceitar só consultas conhecidas quando a API for interna.
- Não exponha o erro interno na resposta.
- Evolua com `@deprecated`, sem remover campo em uso.

## Desafio do módulo (não vale nota)

Gerenciador de tarefas com Clean Architecture, GraphQL, autenticação, bom desempenho e testes.

> **Dica:** resolver é **adaptador**: chama o caso de uso e devolve o resultado. A regra não fica nele.

## Leitura indicada (não resumida)

- [Como desenhar um schema](https://www.howtographql.com/) · [Especificação](https://spec.graphql.org/)

## Para revisar

1. O que é o problema N+1?
2. Por que um DataLoader por requisição?
3. Em que camada fica o resolver?
