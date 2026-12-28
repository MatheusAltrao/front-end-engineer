# Roteamento

## Em uma frase

O sistema de arquivos descreve não só páginas, mas também modais com URL, painéis independentes e APIs.

## Rotas dinâmicas

| Pasta | URL | `params` |
|---|---|---|
| `blog/[slug]` | `/blog/ola` | `{ slug: 'ola' }` |
| `loja/[...slug]` | `/loja/a/b` | `{ slug: ['a', 'b'] }` |
| `loja/[[...slug]]` | também `/loja` | `slug` pode ser `undefined` |

```tsx
type Props = {
  params: Promise<{ slug: string }>;
  searchParams: Promise<{ pagina?: string }>;
};

export async function generateStaticParams() {
  return [{ slug: 'ola' }]; // geradas no build
}

export default async function Post({ params, searchParams }: Props) {
  const { slug } = await params;
  const { pagina = '1' } = await searchParams;
  return <h1>{slug}, página {pagina}</h1>;
}
```

Desde o Next.js 15, `params` e `searchParams` são Promises.

**Dica:** Guarde paginação e filtros na URL, não em estado. Assim o F5 não perde a posição e o link pode ser compartilhado.

## Rotas paralelas

Pastas `@slot` chegam ao layout como props e são renderizadas lado a lado, cada uma com seu carregamento e erro. Não alteram a URL. Tenha um `default.tsx` em cada slot, ou o F5 pode resultar em 404.

## Rotas interceptadas

Mostram outra rota por cima da atual quando a navegação é interna. Caso clássico: foto em modal sobre o feed.

| Convenção | Intercepta |
|---|---|
| `(.)foto` | Mesmo nível |
| `(..)foto` | Um nível acima |
| `(...)foto` | A partir da raiz |

Clicando, abre o modal; acessando direto ou com F5, abre a página inteira.

> **Erro comum:** Achar que a URL continua em `/feed`. Ela **muda** para `/foto/123`; o que permanece é o feed ao fundo.

> **Vale saber:** Os níveis contam **segmentos de rota**, não pastas. Slots `@` não entram na conta.

## Route Handlers

```ts
export async function GET(request: Request) {
  const q = new URL(request.url).searchParams.get('q') ?? '';
  return Response.json({ q });
}
```

Sem cache por padrão. Use para webhooks, integrações e clientes externos.

## Middleware

Roda antes da rota: redirecionar, reescrever, ajustar cabeçalhos, checar se há cookie de sessão. Limite com `matcher` e mantenha leve.

> **Atenção:** Não faça dele a única barreira de autenticação. Verifique a permissão também onde os dados são lidos.

> **Vale saber:** No Next.js 16 o arquivo passou de `middleware.ts` para `proxy.ts`.

## Exemplo: portal de notícias

```
app/noticias/
  page.tsx                    /noticias
  loading.tsx                 enquanto carrega
  error.tsx                   erro só desta área ('use client')
  not-found.tsx               404 próprio
  [slug]/page.tsx             /noticias/minha-noticia
  categoria/[slug]/page.tsx   /noticias/categoria/esportes
app/arquivo/[...segmentos]/page.tsx    /arquivo/2025/03   (só /arquivo dá 404)
app/busca/[[...filtros]]/page.tsx      /busca e /busca/a/b
```

```tsx
import { notFound } from 'next/navigation'

type Noticia = { titulo: string; conteudo: string }
const noticias: Record<string, Noticia> = { teste: { titulo: 'Teste', conteudo: 'Texto' } }

export default async function Pagina({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params
  const noticia = noticias[slug]
  if (!noticia) notFound()
  return (
    <article>
      <h1>{noticia.titulo}</h1>
      <p>{noticia.conteudo}</p>
    </article>
  )
}
```

- `error.tsx` protege a **sua** parte: o erro em notícias não derruba a página inicial.
- Pasta fixa (`categoria`) tem prioridade sobre `[slug]`. Então nenhuma notícia pode ter o slug `categoria`.
- Relacionadas: mesma categoria, menos a atual, no máximo 3. Com banco, filtre na **consulta**.
- `group` e `group-hover:` do Tailwind mudam um filho quando o mouse passa no cartão.

No Lighthouse, contraste baixo no rodapé é um motivo comum para perder pontos em acessibilidade.

> **Atenção:** Meça com `next build && next start`. O modo de desenvolvimento não representa a produção.

## Para revisar

1. Por que paginação deve ficar na URL?
2. O que acontece ao dar F5 em um modal interceptado?
3. Por que o middleware não basta para proteger dados?

## Para aprofundar

- [Links e navegação](https://nextjs.org/docs/app/getting-started/linking-and-navigating)
- [Rotas dinâmicas](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes)
- [Proxy](https://nextjs.org/docs/app/getting-started/proxy)

[Dynamic Routes](https://nextjs.org/docs/app/building-your-application/routing/dynamic-routes) · [Parallel Routes](https://nextjs.org/docs/app/building-your-application/routing/parallel-routes) · [Intercepting Routes](https://nextjs.org/docs/app/building-your-application/routing/intercepting-routes)

---

← [Estrutura do projeto](02-estrutura-do-projeto.md) · [Índice](../README.md) · [Server e Client Components](04-renderizacao.md) →
