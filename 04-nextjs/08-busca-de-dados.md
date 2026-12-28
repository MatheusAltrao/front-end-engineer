# Busca de dados

## Em uma frase

Leia dados no Server Component com `await` e altere com Server Actions; API própria só quando alguém de fora precisa.

Duas partes: ler dados em Server Components e gravar com Server Actions.

## Leitura

```tsx
import { Suspense } from 'react';

async function Destaques() {
  const res = await fetch('https://api.exemplo.com/noticias', { next: { revalidate: 60 } });
  if (!res.ok) throw new Error('Falha ao buscar notícias');
  const noticias: { id: number; titulo: string }[] = await res.json();
  return <ul>{noticias.map((n) => <li key={n.id}>{n.titulo}</li>)}</ul>;
}

export default function Page() {
  return (
    <Suspense fallback={<p>Carregando…</p>}>
      <Destaques />
    </Suspense>
  );
}
```

- **Streaming:** o que está pronto aparece e o resto chega depois. É como assistir a um filme enquanto ele baixa.
- **Paralelo:** buscas independentes com `Promise.all`, não um `await` após o outro.
- **No cliente:** SWR ou TanStack Query, que juntam requisições iguais e cuidam do cache.

> **Vale saber:** Desde o Next.js 15, `fetch` não guarda em cache por padrão; peça com `revalidate` ou `cache: 'force-cache'`.

### API própria

Criar um endpoint próprio, como `/api/noticias`, vale quando há **outros** consumidores. Se só a sua página usa, chame a função direto no Server Component e evite uma requisição do servidor para ele mesmo.

> **Atenção:** Um `catch` que devolve dados falsos para não quebrar a tela esconde a falha. Prefira `error.tsx`.

## Server Actions

```ts
'use server';
import { revalidatePath } from 'next/cache';

declare function usuarioAtual(): Promise<{ id: string } | null>;
declare function salvarComentario(c: { autor: string; slug: string; texto: string }): Promise<void>;

export async function comentar(slug: string, dados: FormData) {
  const usuario = await usuarioAtual();
  if (!usuario) throw new Error('Não autenticado');

  const texto = String(dados.get('texto') ?? '').trim();
  if (!texto || texto.length > 500) throw new Error('Comentário inválido');

  await salvarComentario({ autor: usuario.id, slug, texto });
  revalidatePath(`/blog/${slug}`);
}
```

No formulário: `<form action={comentar.bind(null, slug)}>`. Funciona até antes de o JavaScript carregar.

| Depois da ação | Use |
|---|---|
| Atualizar uma rota | `revalidatePath` |
| Atualizar por etiqueta | `revalidateTag` |
| Ir para outra página | `redirect` (fora de `try/catch`, pois funciona lançando exceção) |
| Mostrar erro no formulário | `useActionState` |

> **Erro comum:** Definir a função com `'use server'` **dentro** de um arquivo `'use client'` e chamar `router.refresh()` nela. Não funciona: a ação precisa vir de um arquivo separado ou de um Server Component, e o router não existe no servidor.

> **Segurança:** uma Server Action é um endpoint público. IDs cifrados e checagem de origem ajudam, mas não substituem validar entrada e permissão **dentro** dela.

## Projeto prático

Site de um evento fictício: programação e palestrantes vindos de uma API simulada, uma página por palestrante (rota dinâmica) e inscrição por Server Action, com validação no servidor. Publique e meça no Lighthouse.

## Para revisar

1. Quando criar um Route Handler em vez de buscar direto?
2. O que validar dentro de uma Server Action?
3. Por que `redirect` não deve ficar no `try`?

## Para aprofundar

- [Buscar dados](https://nextjs.org/docs/app/getting-started/fetching-data)
- [Cache](https://nextjs.org/docs/app/getting-started/caching)
- [Streaming](https://nextjs.org/docs/app/guides/streaming)

---

← [Otimização de imagens](07-imagens.md) · [Índice](../README.md) · [Mutação de dados com Server Actions](09-mutacao-de-dados.md) →
