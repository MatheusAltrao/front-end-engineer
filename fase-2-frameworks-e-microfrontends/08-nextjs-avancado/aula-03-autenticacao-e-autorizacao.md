# Aula 3 - Autenticação e Autorização

> Fase 2 · Next.js Avançado · Prof. Gustavo Lima · 2 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613085&c=16562) · [Código](https://github.com/GustavoLima93/demo-nextjs-with-app-router)

## Em uma frase

Identifique com um cookie seguro e confira a permissão **perto do dado**, em cada acesso.

- **Autenticação:** quem é. **Autorização:** o que pode.

## Cadastro

1. Validar no servidor com Zod.
2. Guardar só o **hash** da senha (bcrypt ou Argon2).
3. Criar a sessão e redirecionar.

O formulário usa `useActionState` para mostrar os erros sem perder a página.

> **Correções:**
> - Não aplique `.trim()` na senha: o usuário pode ter usado espaços.
> - Exigir símbolo e número ajuda pouco. Peça no mínimo 8 caracteres (melhor 12 ou mais) e recuse senhas vazadas.
> - Responda igual para "e-mail não existe" e "senha errada", e limite as tentativas.

## Sessão

| | No cookie (JWT) | No banco |
|---|---|---|
| Consulta por acesso | Não | Sim |
| Encerrar na hora | Difícil | Fácil |
| Bom para | Sessões curtas | Dados sensíveis, sair de todos os aparelhos |

```ts
// sessao.ts
import 'server-only'
import { cache } from 'react'
import { cookies } from 'next/headers'
import { redirect } from 'next/navigation'
import { jwtVerify, SignJWT } from 'jose'

const chave = new TextEncoder().encode(process.env.SESSION_SECRET)
const DURACAO = 60 * 60 * 24 * 7

export async function criarSessao(userId: string) {
  const token = await new SignJWT({ userId })
    .setProtectedHeader({ alg: 'HS256' })
    .setIssuedAt()
    .setExpirationTime('7d')
    .sign(chave)

  ;(await cookies()).set('session', token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    path: '/',
    maxAge: DURACAO,
  })
}

export const exigirSessao = cache(async () => {
  const token = (await cookies()).get('session')?.value
  if (!token) redirect('/login')
  try {
    const { payload } = await jwtVerify<{ userId: string }>(token, chave, { algorithms: ['HS256'] })
    return { userId: payload.userId }
  } catch {
    redirect('/login')
  }
})
```

> **Correções:**
> - O texto fala em **criptografar** com `SignJWT`. Ele só **assina**: qualquer pessoa com o token lê o conteúdo. Não coloque dados sensíveis.
> - O primeiro exemplo de cookie não tem `Secure` nem `SameSite`.
> - Se o papel (`admin`) fica no token, quem perdeu o acesso continua com ele até expirar. Busque o papel no banco em operações sensíveis.
> - O exemplo de sessão em banco repete o código da sessão em cookie; falta a consulta à tabela.

## Onde verificar

1. **Camada de dados:** a proteção de verdade.
2. **Server Action e route handler:** sempre, no começo.
3. **`proxy.ts`** (antigo `middleware.ts`): só um redirecionamento rápido. Não confie apenas nele.
4. **Interface:** esconder botão é conforto, não segurança.

Evite checar só no `layout`: ele não executa de novo a cada navegação entre páginas.

## Biblioteca

Os vídeos usam **Better Auth**; o texto cita NextAuth.js (Auth.js). Em produção, prefira uma biblioteca mantida a escrever tudo do zero.

## No fim dos vídeos: formulário e Better Auth

- `useActionState` devolve o estado (com os erros por campo) e a ação para o `<form>`.
- `formData.get('name')` depende do atributo `name` do campo.
- `useRouter` vem de `next/navigation`. O de `next/router` é do Pages Router e causou o erro do vídeo.
- Na página, a sessão é lida no servidor; sem ela, `redirect('/login')`.

**Dois erros úteis:**

1. O Zod aceitava 6 caracteres e o Better Auth exige 8 por padrão. A biblioteca lançou erro e derrubou a tela. Use a **mesma regra** e trate a exceção.
2. `name` foi declarado como campo adicional, mas já existe no modelo de usuário. O cadastro falhava dizendo que ele era obrigatório.

> **Complemento:** o vídeo redireciona com `useEffect` depois do sucesso. É mais simples chamar `redirect('/')` na própria action, **fora** do `try/catch`, porque ele funciona lançando uma exceção.

## Para revisar

1. Qual a diferença entre assinar e criptografar?
2. Por que o `proxy.ts` não basta?
3. Quando guardar a sessão no banco?
