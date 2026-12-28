# Aula 5 - Metadados e SEO

> Fase 2 · Next.js Avançado · Prof. Gustavo Lima · 2 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613087&c=16562) · [Código](https://github.com/GustavoLima93/demo-nextjs-with-app-router)

## Em uma frase

Exporte `metadata` para valores fixos e `generateMetadata` para os que dependem do conteúdo.

```tsx
// app/blog/[slug]/page.tsx
import type { Metadata } from 'next'
import { cache } from 'react'
import { notFound } from 'next/navigation'

type Post = { titulo: string; resumo: string; conteudo: string }
type Props = { params: Promise<{ slug: string }> }

const buscarPost = cache(async (slug: string): Promise<Post | null> => {
  const res = await fetch(`https://api.exemplo.com/posts/${encodeURIComponent(slug)}`)
  return res.ok ? res.json() : null
})

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { slug } = await params
  const post = await buscarPost(slug)
  if (!post) return { title: 'Post não encontrado' }
  return {
    title: post.titulo,
    description: post.resumo,
    alternates: { canonical: `/blog/${slug}` },
  }
}

export default async function Page({ params }: Props) {
  const post = await buscarPost((await params).slug)
  if (!post) notFound()
  return <article><h1>{post.titulo}</h1><p>{post.conteudo}</p></article>
}
```

`cache` evita buscar o post duas vezes na mesma visita.

No layout raiz, defina `metadataBase` e o modelo de título:

```ts
import type { Metadata } from 'next'

export const metadata: Metadata = {
  metadataBase: new URL('https://meusite.com'),
  title: { default: 'Meu site', template: '%s | Meu site' },
  description: 'Artigos sobre front-end',
}
```

## Arquivos com nome especial

| Arquivo | Resultado |
|---|---|
| `favicon.ico`, `icon.png` | Ícone |
| `opengraph-image.png` ou `.tsx` | Imagem ao compartilhar |
| `opengraph-image.alt.txt` | Texto alternativo |
| `sitemap.ts` | Mapa do site |
| `robots.ts` | Regras para robôs |

```tsx
// app/blog/[slug]/opengraph-image.tsx
import { ImageResponse } from 'next/og'

export const size = { width: 1200, height: 630 }
export const contentType = 'image/png'
export const alt = 'Capa do artigo'

export default async function Image({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params
  return new ImageResponse(
    <div style={{ width: '100%', height: '100%', display: 'flex', alignItems: 'center', justifyContent: 'center', background: '#fff', fontSize: 64 }}>
      {slug}
    </div>,
    size,
  )
}
```

> **Correção:** o texto nomeia esse arquivo `.ts`. Com JSX, precisa ser **`.tsx`**.

## O que mais conta

- Um `h1` por página, HTML semântico e texto alternativo.
- Conteúdo no HTML do servidor.
- Core Web Vitals bons e links internos.

Metadado ajuda a apresentar a página; não compensa conteúdo fraco.

## No fim dos vídeos: conferir

Abra no navegador: `/sitemap.xml`, `/robots.txt` e a rota da imagem de compartilhamento. O Next gera todos a partir de arquivos `.ts`.

O professor teve erro na imagem: `ImageResponse` aceita só **parte do CSS**. Use flexbox e estilos simples; `display: grid` não funciona, e todo elemento com mais de um filho precisa de `display: flex`.

## Desafio do módulo (não vale nota)

Aplicação completa com login, banco, CRUD, validação nos dois lados, estados de erro e carregamento, e deploy. Ideias: tarefas, rede social, catálogo, diário de estudos ou painel para freelancers.

## Leitura indicada (não resumida)

- [O que é SEO (Moz)](https://moz.com/learn/seo/what-is-seo)

## Para revisar

1. Por que usar `cache` aqui?
2. Para que serve `metadataBase`?
3. O que acontece ao compartilhar uma página sem `opengraph-image`?
