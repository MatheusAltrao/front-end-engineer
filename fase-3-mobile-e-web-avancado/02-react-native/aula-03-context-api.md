# Aula 3 - Context API e Estado Global

> Fase 3 · React Native · Prof. Vinicios Neves · 2 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622389&c=16751) · [Código](https://github.com/FIAP/react-native-context-api)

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

O vídeo redireciona no layout protegido. Hoje há um recurso próprio:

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

> **Atenção:** isso organiza a navegação. A proteção dos dados é feita **no servidor**.

## Context ou Redux?

| Context | Redux ou Zustand |
|---|---|
| Sessão, tema, idioma | Estado que muda muito ou tem muitas regras |

> **Correção:** o exemplo de Redux do texto usa `createStore`, desaconselhado. Use o [Redux Toolkit](../../fase-2-frameworks-e-microfrontends/04-react-avancado/aula-01-redux.md).

O texto também separa login, carregamento e erro em um hook próprio (`useAuthLogic`). Lembre-se de limpar o erro antes de cada tentativa.

## Para revisar

1. Quem renderiza quando o contexto muda?
2. Por que o hook lança erro sem provider?
3. Que estado não cabe bem no Context?
