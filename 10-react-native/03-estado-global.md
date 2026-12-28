# Context e estado global

## Em uma frase

Context distribui um valor pela árvore; o hook personalizado esconde os detalhes de quem usa.

```tsx
// sessao.tsx
import { createContext, use, useMemo, useState, type ReactNode } from 'react'

type Usuario = { id: string; email: string }
type Sessao = { usuario: Usuario | null; entrar: (u: Usuario) => void; sair: () => void }

const SessaoContext = createContext<Sessao | null>(null)

export function SessaoProvider({ children }: { children: ReactNode }) {
  const [usuario, setUsuario] = useState<Usuario | null>(null)
  const valor = useMemo(() => ({ usuario, entrar: setUsuario, sair: () => setUsuario(null) }), [usuario])
  return <SessaoContext value={valor}>{children}</SessaoContext>
}

export function useSessao() {
  const sessao = use(SessaoContext)
  if (!sessao) throw new Error('useSessao precisa do SessaoProvider')
  return sessao
}
```

- O `useMemo` evita renderizar todos os consumidores quando só o pai muda.
- O erro no hook avisa logo que faltou o provider.
- Quando o valor muda, **todos** os consumidores renderizam. Separe contextos por assunto.

## Proteger telas com Expo Router

Dá para redirecionar no layout protegido, mas hoje há um recurso próprio:

```tsx
import { Stack } from 'expo-router'
import { useSessao } from './sessao'

export default function Layout() {
  const { usuario } = useSessao()
  return (
    <Stack>
      <Stack.Protected guard={!!usuario}><Stack.Screen name="(app)" /></Stack.Protected>
      <Stack.Protected guard={!usuario}><Stack.Screen name="login" /></Stack.Protected>
    </Stack>
  )
}
```

> **Atenção:** Isso organiza a navegação. A proteção dos dados é feita **no servidor**.

## Context ou Redux?

| Context | Redux ou Zustand |
|---|---|
| Sessão, tema, idioma | Estado que muda muito ou tem muitas regras |

> **Atualização:** `createStore` é desaconselhado. Use o [Redux Toolkit](../03-react/01-redux.md).

Vale separar login, carregamento e erro em um hook próprio (`useAuthLogic`). Lembre-se de limpar o erro antes de cada tentativa.

## Para revisar

1. Quem renderiza quando o contexto muda?
2. Por que o hook lança erro sem provider?
3. Que estado não cabe bem no Context?

## Para aprofundar

- [useContext](https://react.dev/reference/react/useContext)
- [Autenticação no Expo](https://docs.expo.dev/develop/authentication/)

---

← [Animações](02-animacoes.md) · [Índice](../README.md) · [Navegação e deep linking](04-navegacao.md) →
