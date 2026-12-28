# Aula 4 - Tratamento de Erros e Estados

> Fase 2 · Next.js Avançado · Prof. Gustavo Lima · 1 vídeo
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613086&c=16562) · [Código](https://github.com/GustavoLima93/demo-nextjs-with-app-router)

## Em uma frase

Erro esperado é **valor de retorno**; erro inesperado vai para o `error.tsx`.

| Situação | Tratamento |
|---|---|
| Validação falhou | Devolver mensagem da ação |
| Recurso não existe | `notFound()` + `not-found.tsx` |
| Falha ao renderizar | `error.tsx` do segmento |
| Falha no layout raiz | `global-error.tsx`, com `<html>` e `<body>` |
| Falha em `onClick` | `try/catch` e estado |
| Carregando | `loading.tsx` ou `<Suspense>` |

```ts
// acoes.ts
'use server'

export type Estado = { mensagem: string | null }

export async function criarPost(_: Estado, dados: FormData): Promise<Estado> {
  const res = await fetch('https://api.exemplo.com/posts', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ titulo: dados.get('titulo') }),
  }).catch(() => null)

  return { mensagem: res?.ok ? null : 'Não foi possível criar o post.' }
}
```

```tsx
// Formulario.tsx
'use client'
import { useActionState } from 'react'
import { criarPost } from './acoes'

export function Formulario() {
  const [estado, acao, enviando] = useActionState(criarPost, { mensagem: null })
  return (
    <form action={acao}>
      <input name="titulo" required aria-label="Título" />
      {estado.mensagem && <p role="alert">{estado.mensagem}</p>}
      <button disabled={enviando}>{enviando ? 'Criando...' : 'Criar post'}</button>
    </form>
  )
}
```

```tsx
// error.tsx
'use client'
import { useEffect } from 'react'

export default function Erro({ error, reset }: { error: Error & { digest?: string }; reset: () => void }) {
  useEffect(() => { console.error(error) }, [error])
  return (
    <div role="alert">
      <h2>Algo deu errado</h2>
      <button onClick={reset}>Tentar novamente</button>
      {error.digest && <small>Código: {error.digest}</small>}
    </div>
  )
}
```

## Pontos de atenção

- O `error.tsx` **não** captura erro do `layout.tsx` da mesma pasta, só do que está abaixo.
- Em produção, a mensagem de erro do servidor é ocultada. O `digest` liga a tela ao log.
- `redirect()` e `notFound()` funcionam lançando um erro. **Não** os coloque dentro de `try/catch`.
- Troque `console.error` por uma ferramenta de monitoramento em produção.

> **Correção:** em um exemplo, o texto chama `res.json()` antes de conferir `res.ok`. Se a API responder HTML de erro, a conversão falha e o tratamento nunca roda. Confira primeiro.

> **Atualização:** `params` é uma `Promise`: use `const { slug } = await params`.

No vídeo, cadastrar um e-mail repetido derrubava a página; a ação passa a devolver uma mensagem.

## Para revisar

1. Validação de formulário deve lançar erro?
2. Quem captura uma falha no layout raiz?
3. Por que `redirect()` dentro de `try` não funciona?
