# Aula 8 - Data Fetching no Next.js

> Fase 1 · Fundamentos Essenciais do Next.js · Prof. Gustavo · 2 vídeos (14:13 e 17:30)
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596109&c=16369)

## Em uma frase

Leia dados no Server Component com `await` e altere com Server Actions; API própria só quando alguém de fora precisa.

O vídeo cobre a leitura; o texto, as Server Actions.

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

- **Streaming:** o que está pronto aparece e o resto chega depois. O professor compara com assistir à Netflix enquanto o vídeo baixa.
- **Paralelo:** buscas independentes com `Promise.all`, não um `await` após o outro.
- **No cliente:** SWR ou TanStack Query, que juntam requisições iguais e cuidam do cache.

> **Complemento:** desde o Next.js 15, `fetch` não guarda em cache por padrão; peça com `revalidate` ou `cache: 'force-cache'`.

### API própria

No vídeo, o portal passa a consumir as notícias de `/api/noticias`. Vale quando há **outros** consumidores. Se só a sua página usa, chame a função direto no Server Component e evite uma requisição do servidor para ele mesmo.

> **Atenção:** na demonstração, o `catch` devolve dados falsos para não quebrar a tela. Serve para a aula; em produção, esconde a falha. Prefira `error.tsx`.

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

> **Correção:** o primeiro exemplo do material define a função com `'use server'` **dentro** de um arquivo `'use client'` e chama `router.refresh()` nela. Não funciona: a ação precisa vir de um arquivo separado ou de um Server Component, e o router não existe no servidor.

> **Segurança:** uma Server Action é um endpoint público. IDs cifrados e checagem de origem ajudam, mas não substituem validar entrada e permissão **dentro** dela, o que os exemplos do material não fazem.

## Desafio do módulo (não vale nota)

Landing page de um serviço com: descrição, diferenciais e depoimentos vindos de API simulada; formulário de contato validado; ao menos uma rota dinâmica; layout compartilhado; `<Image>`; responsiva e acessível; publicada na Vercel ou Netlify.

## Para revisar

1. Quando criar um Route Handler em vez de buscar direto?
2. O que validar dentro de uma Server Action?
3. Por que `redirect` não deve ficar no `try`?
