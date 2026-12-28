# Metadados e SEO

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

> **Atenção:** Com JSX, a extensão desse arquivo precisa ser **`.tsx`**.

## O que mais conta

- Um `h1` por página, HTML semântico e texto alternativo.
- Conteúdo no HTML do servidor.
- Core Web Vitals bons e links internos.

Metadado ajuda a apresentar a página; não compensa conteúdo fraco.

## Como conferir

Abra no navegador: `/sitemap.xml`, `/robots.txt` e a rota da imagem de compartilhamento. O Next gera todos a partir de arquivos `.ts`.

Erro na imagem? `ImageResponse` aceita só **parte do CSS**. Use flexbox e estilos simples; `display: grid` não funciona, e todo elemento com mais de um filho precisa de `display: flex`.

## Projeto prático

Mural de vagas: login, publicar e editar vagas, busca por URL, estados de erro e carregamento, e imagem de compartilhamento gerada para cada vaga. Só o autor edita a própria vaga, e a checagem fica no servidor.

## Para revisar

1. Por que usar `cache` aqui?
2. Para que serve `metadataBase`?
3. O que acontece ao compartilhar uma página sem `opengraph-image`?

## Para aprofundar

- [Metadados e imagens OG](https://nextjs.org/docs/app/getting-started/metadata-and-og-images)
- [JSON-LD](https://nextjs.org/docs/app/guides/json-ld)
- [Sitemap](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap)
- [O que é SEO (Moz)](https://moz.com/learn/seo/what-is-seo)

---

← [Erros, carregamento e vazios](12-erros-e-estados.md) · [Índice](../README.md) · [Deploy](14-deploy.md) →
