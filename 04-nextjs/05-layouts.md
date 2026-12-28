# Layouts

## Em uma frase

O layout não remonta ao navegar entre suas páginas, então menu aberto, input e player continuam como estavam.

É como o player de um app de música: ela segue tocando enquanto você explora.

## Aninhamento

`app/layout.tsx` → `app/blog/layout.tsx` → `app/blog/[slug]/page.tsx`

- **Raiz:** obrigatório e o único com `<html>` e `<body>`.
- **Internos:** só a moldura da seção.

```tsx
import Link from 'next/link';

export default function BlogLayout({ children }: { children: React.ReactNode }) {
  return (
    <section>
      <nav aria-label="Blog"><Link href="/blog">Todos os posts</Link></nav>
      {children}
    </section>
  );
}
```

> **Atenção:** Se copiar o layout raiz para uma seção, remova `<html>` e `<body>`.

## Boas práticas

- Mantenha o layout como Server Component e isole o que é interativo.
- Não concentre buscas pesadas nele: atrasam todas as páginas abaixo.
- `loading`, `error` e `not-found` por seção.

> **Atenção:** Não valide a sessão só no layout. Como ele **não roda de novo** a cada navegação interna, isso não garante proteção. Verifique junto da leitura dos dados.

## `<Link>`

Navega sem recarregar e pré-busca a rota quando o link aparece na tela (em produção). Para navegar depois de uma ação, `useRouter()`.

```tsx
import Link from 'next/link';

export function ListaPosts({ posts }: { posts: { slug: string; title: string }[] }) {
  return (
    <ul>
      {posts.map((post) => (
        <li key={post.slug}><Link href={`/blog/${post.slug}`}>{post.title}</Link></li>
      ))}
    </ul>
  );
}
```

> **Erros comuns:** montar o `href` com `${post.slug}` entre aspas simples (precisa de crase) e ler `params.slug` sem `await`, forma antiga de antes do Next.js 15.

## Para revisar

1. Qual layout leva `<html>`?
2. Por que o layout é um lugar ruim para checar autenticação?
3. Quando o `<Link>` pré-busca?

## Para aprofundar

- [Layouts e páginas](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
- [Autenticação: layouts e checagens](https://nextjs.org/docs/app/guides/authentication)

---

← [Server e Client Components](04-renderizacao.md) · [Índice](../README.md) · [Estilização](06-estilizacao.md) →
