# Route Handlers

## Em uma frase

`route.ts` cria um endpoint HTTP público. Rotas de **página** aparecem no fim da nota.

## Route handler

```ts
// app/api/contato/route.ts
import { z } from 'zod'

const Contato = z.object({ email: z.email(), mensagem: z.string().trim().min(1).max(2000) })

export async function POST(request: Request) {
  const corpo = await request.json().catch(() => null)
  const dados = Contato.safeParse(corpo)
  if (!dados.success) return Response.json({ erro: 'Dados inválidos' }, { status: 400 })

  try {
    // enviar o e-mail
    return Response.json({ ok: true }, { status: 201 })
  } catch (erro) {
    console.error(erro)
    return Response.json({ erro: 'Não foi possível enviar' }, { status: 500 })
  }
}
```

- `json()`, `formData()` e `text()` leem o corpo **uma vez só**. Para ler de novo, use `request.clone()` antes.
- `GET` não tem corpo: leia de `new URL(request.url).searchParams`.

> **Erro comum:** Devolver `reason.message` ao cliente. Isso pode vazar detalhes internos. Registre no servidor e responda algo fixo.

## Handler ou Server Action?

| Use | Quando |
|---|---|
| Server Action | Formulário da própria aplicação |
| Route handler | Webhook, aplicativo móvel, terceiros, arquivo |
| Nenhum | Página que só lê: busque no Server Component |

## Intermediário (BFF)

Uma rota pode esconder um serviço externo e a chave dele. O risco é repassar **qualquer caminho e todos os cabeçalhos**.

> **Segurança:** isso envia os cookies do usuário ao terceiro e abre rotas indesejadas. Use uma lista de caminhos permitidos e monte os cabeçalhos do zero.

```ts
// app/api/legado/[recurso]/route.ts
const PERMITIDOS = new Set(['clientes', 'pedidos'])

export async function GET(_: Request, { params }: { params: Promise<{ recurso: string }> }) {
  const { recurso } = await params
  if (!PERMITIDOS.has(recurso)) return new Response(null, { status: 404 })

  const res = await fetch(`https://api.legado.com/${recurso}`, {
    headers: { Authorization: `Bearer ${process.env.LEGADO_TOKEN}` },
  })
  return new Response(res.body, { status: res.status, headers: { 'Content-Type': 'application/json' } })
}
```

## Rotas de página

| Pasta | Efeito |
|---|---|
| `(grupo)` | Organiza sem aparecer na URL |
| `[id]` | Um segmento dinâmico |
| `[...slug]` | Vários segmentos |
| `[[...slug]]` | Vários, ou nenhum |
| `@slot` | Área paralela, recebida pelo layout |
| `(.)foto` | Intercepta uma rota do mesmo nível |

**Rota interceptada + slot** permite abrir a notícia em um modal ao clicar, e a página completa ao acessar o link direto. Crie `default.tsx` em cada slot: no Next 16 ele é obrigatório.

## Para revisar

1. Quando uma Server Action não serve?
2. Por que não repassar todos os cabeçalhos?
3. O que aparece ao recarregar uma rota interceptada?

## Para aprofundar

- [Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers)
- [Backend for Frontend](https://nextjs.org/docs/app/guides/backend-for-frontend)
- [SSRF](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)

---

← [Mutação de dados com Server Actions](09-mutacao-de-dados.md) · [Índice](../README.md) · [Autenticação e autorização](11-autenticacao.md) →
