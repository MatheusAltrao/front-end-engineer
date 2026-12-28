# Aula 1 - Mutação e Manipulação de Dados

> Fase 2 · Next.js Avançado · Prof. Gustavo Lima · 5 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613083&c=16562) · [Código](https://github.com/GustavoLima93/demo-nextjs-with-app-router)

> Exemplos verificados no **Next.js 16**.

## Em uma frase

A Server Action recebe o formulário, **confere quem é e o que enviou**, grava e atualiza o cache.

## Fluxo

1. Verificar a sessão e a permissão.
2. Validar os dados.
3. Gravar.
4. Invalidar o cache da rota ou da tag.

```ts
// acoes.ts
'use server'
import { revalidatePath } from 'next/cache'
import { z } from 'zod'
import { exigirUsuario, salvarComentario } from './dados'

const Comentario = z.object({
  postId: z.string().min(1),
  texto: z.string().trim().min(1, 'Escreva algo').max(500),
})

export async function comentar(formData: FormData) {
  const usuario = await exigirUsuario()
  const dados = Comentario.safeParse(Object.fromEntries(formData))
  if (!dados.success) return { erro: dados.error.issues[0]?.message ?? 'Dados inválidos' }

  await salvarComentario({ ...dados.data, autorId: usuario.id })
  revalidatePath(`/posts/${dados.data.postId}`)
  return { erro: null }
}
```

```ts
// dados.ts
import 'server-only'

export async function exigirUsuario(): Promise<{ id: string; papel: 'admin' | 'leitor' }> {
  throw new Error('Leia a sessão do cookie aqui')
}
export async function salvarComentario(c: { postId: string; texto: string; autorId: string }) {
  void c
}
```

O autor vem da **sessão**, nunca do formulário.

## Atualização otimista

Mostra o resultado antes da resposta e volta atrás se falhar.

```tsx
// Comentarios.tsx
'use client'
import { useOptimistic, useState } from 'react'
import { comentar } from './acoes'

type Item = { id: string; texto: string; pendente?: boolean }

export function Comentarios({ postId, itens }: { postId: string; itens: Item[] }) {
  const [erro, setErro] = useState<string | null>(null)
  const [lista, adicionar] = useOptimistic(itens, (atual: Item[], texto: string) => [
    ...atual,
    { id: 'temporario', texto, pendente: true },
  ])

  async function enviar(formData: FormData) {
    adicionar(String(formData.get('texto')))
    const { erro } = await comentar(formData)
    setErro(erro)
  }

  return (
    <>
      <ul>
        {lista.map((c) => <li key={c.id} style={{ opacity: c.pendente ? 0.5 : 1 }}>{c.texto}</li>)}
      </ul>
      <form action={enviar}>
        <input type="hidden" name="postId" value={postId} />
        <textarea name="texto" required aria-label="Comentário" />
        <button>Postar</button>
      </form>
      {erro && <p role="alert">{erro}</p>}
    </>
  )
}
```

O `useOptimistic` desfaz sozinho quando a ação termina. Bom para curtidas e comentários; evite em pagamentos.

> **Correções no texto:**
> - O primeiro exemplo nunca mostra "Enviando...", pois não usa `startTransition`. Em formulário, `useFormStatus` ou `useActionState` resolvem.
> - `fetch` não lança erro em respostas 4xx e 5xx. Sem conferir `res.ok`, o comentário recusado fica na tela.

## Segurança

- Toda Server Action é um **endpoint público**. Esconder o botão não protege.
- Nunca decida permissão por `searchParams`, campo oculto ou cookie não assinado.
- `forbidden()` responde 403, mas ainda depende de `experimental.authInterrupts`.
- `cookies()`, `params` e `searchParams` são **assíncronos**; o texto os usa sem `await`.

## Nos vídeos

O professor monta uma rede social com tema shadcn/ui e Server Actions de post, comentário e curtida. A parte interativa fica em um componente cliente pequeno, como o botão de curtir, e a página continua no servidor.

## Nos vídeos: do dado fixo ao SQLite

Os últimos vídeos trocam os dados fixos por um banco SQLite com `better-sqlite3`.

| Arquivo | Papel |
|---|---|
| `lib/database/db.ts` | Abre o banco e cria as tabelas |
| `lib/database/posts.ts` | Consultas |
| `actions/posts` | Valida com Zod e chama as consultas |

```ts
// posts-db.ts
import 'server-only'
import Database from 'better-sqlite3'
import path from 'node:path'

const db = new Database(path.join(process.cwd(), 'forum.db'))
db.pragma('foreign_keys = ON')
db.exec(`CREATE TABLE IF NOT EXISTS posts (
  id TEXT PRIMARY KEY, autor TEXT NOT NULL, texto TEXT NOT NULL,
  likes INTEGER NOT NULL DEFAULT 0, created_at TEXT NOT NULL
)`)

type Linha = { id: string; autor: string; texto: string; likes: number; created_at: string }

export const listar = () =>
  db.prepare<[], Linha>('SELECT * FROM posts ORDER BY created_at DESC').all()

export function criar(autor: string, texto: string) {
  db.prepare('INSERT INTO posts (id, autor, texto, created_at) VALUES (?, ?, ?, ?)')
    .run(crypto.randomUUID(), autor, texto, new Date().toISOString())
}
```

- O `?` separa comando de dado e evita SQL injection. Nunca monte a consulta com o texto recebido.
- Converta a linha do banco (`created_at`) para o formato da tela (`createdAt`).
- Índice em `comments(post_id)` acelera a busca de comentários.
- Erro do vídeo: `__dirname` aponta para a pasta compilada. `process.cwd()` resolveu.

> **Correção:** a action recebe o autor fixo ("User Demo"). Com login, o autor vem da **sessão**, nunca do formulário.

> **Atenção:** SQLite em arquivo **não funciona na Vercel**: o disco é temporário e não é compartilhado. Lá, use Postgres, Turso ou similar. E `forum.db` vai no `.gitignore`.

## Para revisar

1. Por que verificar a sessão dentro da ação?
2. Quando a atualização otimista é má ideia?
3. O que muda se faltar o `revalidatePath`?
