# Aula 5 - Trabalhando com Layouts

> Fase 1 · Fundamentos Essenciais do Next.js · Prof. Gustavo · 2 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596106&c=16369)

## Em uma frase

O layout não remonta ao navegar entre suas páginas, então menu aberto, input e player continuam como estavam.

A analogia do vídeo é o player do Spotify: a música segue tocando enquanto você explora.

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

> **Atenção:** na demonstração, o professor copia o layout raiz para a seção. Ao fazer isso, remova `<html>` e `<body>`.

## Boas práticas

- Mantenha o layout como Server Component e isole o que é interativo.
- Não concentre buscas pesadas nele: atrasam todas as páginas abaixo.
- `loading`, `error` e `not-found` por seção.

> **Atenção:** a aula sugere validar a sessão no layout. Como ele **não roda de novo** a cada navegação interna, isso não garante proteção. Verifique junto da leitura dos dados.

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

> **Correção:** dois exemplos do material não funcionam como estão. O `href` usa aspas simples em volta de `${post.slug}` (precisa de crase), e a página lê `params.slug` sem `await`, forma antiga de antes do Next.js 15.

## Para revisar

1. Qual layout leva `<html>`?
2. Por que o layout é um lugar ruim para checar autenticação?
3. Quando o `<Link>` pré-busca?
