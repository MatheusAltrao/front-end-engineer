# Consumindo APIs REST

## Em uma frase

Concentre as chamadas HTTP em um cliente e deixe o interceptor cuidar do token.

## Ambiente

`docker compose up` no back-end sobe a API e o MongoDB. A documentação interativa fica no **Swagger**: o cadeado indica rotas que exigem login, e *Try it out* testa sem código.

## REST em resumo

| Ação | Método e URL |
|---|---|
| Listar | `GET /tasks` |
| Criar | `POST /tasks` |
| Substituir | `PUT /tasks/123` |
| Alterar parte | `PATCH /tasks/123` |
| Remover | `DELETE /tasks/123` |

A URL nomeia o **recurso**; o método diz a **ação**. Evite `/getAllUsers` ou `/users/delete/123`.

## Cliente com Axios

```ts
// http.ts
import axios from 'axios'

export const http = axios.create({ baseURL: 'http://localhost:3000' })

http.interceptors.request.use((config) => {
  const token = sessionStorage.getItem('token')
  if (token) config.headers.set('Authorization', `Bearer ${token}`)
  return config
})

http.interceptors.response.use(
  (res) => res,
  (erro) => {
    if (axios.isAxiosError(erro) && erro.response?.status === 401) {
      sessionStorage.removeItem('token')
    }
    return Promise.reject(erro)
  },
)
```

```ts
// api.ts
import { http } from './http'

export interface Transacao { id: string; type: string; value: number; date: string }

export async function entrar(email: string, password: string) {
  const { data } = await http.post<{ access_token: string }>('/auth/login', { email, password })
  sessionStorage.setItem('token', data.access_token)
}

export const listar = () => http.get<Transacao[]>('/transactions').then((r) => r.data)
export const criar = (nova: Pick<Transacao, 'type' | 'value'>) => http.post('/transactions', nova)
```

Confira no Swagger os caminhos exatos da API.

Cuidados:

- `sessionStorage` só guarda **texto**. Salvar o objeto inteiro grava `[object Object]`.
- Sem interceptor, cada chamada precisa lembrar do token. Uma hora alguém esquece.
- Depois de criar uma transação, busque de novo o extrato e o saldo.
- Um `401` significa não autenticado; `403`, autenticado mas sem permissão.

## Onde guardar o token

`sessionStorage` vale por aba e some ao fechá-la.

> **Erro comum:** Achar que HTTPS basta para proteger o token. HTTPS protege o **tráfego**, mas qualquer script malicioso na página (XSS) lê o `sessionStorage`. Em produção, prefira cookie `HttpOnly`, `Secure` e `SameSite`, com proteção contra CSRF.

> **Vale saber:** No projeto real, troque `useEffect` + `useState` por TanStack Query. Ele cuida de carregamento, erro, cache e nova busca.

## Quando a API surpreende

Dois erros frequentes:

1. **400:** enviou um objeto onde a função esperava `tipo` e `valor`. A aba *Network* mostrou o que saiu.
2. **Tela branca:** a API devolve `_id` e `createdAt`, mas o componente esperava `id` e `date`.

Converta na **entrada**, em um só lugar:

```ts
type TransacaoApi = { _id: string; type: string; value: number; createdAt: string }

export const paraTransacao = (t: TransacaoApi) => ({
  id: t._id,
  tipo: t.type,
  valor: t.value,
  data: new Date(t.createdAt),
})
```

- Tela branca é erro na renderização: olhe o **console** e use um *Error Boundary*.
- A documentação dizia que o saldo era um número; veio `{ balance }`. Confira a resposta real e valide com Zod.
- Depois de gravar, busque extrato e saldo de novo: a fonte da verdade é o servidor. O **TanStack Query** faz isso com `invalidateQueries`.

## Para revisar

1. Que problema o interceptor resolve?
2. Por que `/users/delete/1` não é RESTful?
3. O que um XSS consegue com um token no `sessionStorage`?

## Para aprofundar

- [TanStack Query: queries](https://tanstack.com/query/latest/docs/framework/react/guides/queries)
- [Invalidação após mutações](https://tanstack.com/query/latest/docs/framework/react/guides/invalidations-from-mutations)
- [Usando Fetch](https://developer.mozilla.org/pt-BR/docs/Web/API/Fetch_API/Using_Fetch)
- [Axios](https://axios-http.com/docs/intro) · [JWT](https://jwt.io/introduction) · [sessionStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage)

---

← [TypeScript com React](04-typescript-com-react.md) · [Índice](../README.md) · [Consumindo GraphQL](06-graphql.md) →
