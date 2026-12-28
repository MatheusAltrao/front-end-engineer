# Medir e otimizar

## Em uma frase

Meça em um aparelho real e na versão de produção; o modo de desenvolvimento é sempre mais lento.

## O que medir

- **Inicialização a frio:** do toque no ícone até a primeira tela. **Quente:** o app já estava aberto em segundo plano.
- **Fluidez:** a 60 quadros por segundo, cada quadro tem cerca de 16 ms.
- **Memória:** deve estabilizar, não crescer sem parar.

## Ferramentas

| Ferramenta | Uso |
|---|---|
| React Native DevTools | Console, rede, componentes e profiler |
| Android Studio Profiler / Xcode Instruments | CPU e memória nativas |
| Sentry, Crashlytics | Erros e tempo em produção |

> **Mudou:** O **Flipper** foi retirado do projeto padrão do React Native na versão 0.74. Use o React Native DevTools (tecla `j` no terminal do Metro).

**Hermes** é o motor JavaScript padrão. Ele compila o código antes, o que reduz memória e tempo de abertura.

## Otimizações

- Lista longa ou de tamanho desconhecido: `FlatList`, com `keyExtractor` estável. `ScrollView` renderiza tudo de uma vez.
- Requisições independentes: `Promise.all`, em vez de um `await` após o outro.
- Cancele o que não interessa mais ao sair da tela.
- Remova ouvintes e timers no retorno do `useEffect`.
- Carregue imagens no tamanho exibido e com cache (`expo-image`).

```tsx
import { useEffect, useState } from 'react'
import { FlatList, Text } from 'react-native'

type Item = { id: string; nome: string }

export function Lista({ url }: { url: string }) {
  const [itens, setItens] = useState<Item[]>([])

  useEffect(() => {
    const controle = new AbortController()
    fetch(url, { signal: controle.signal })
      .then((r) => (r.ok ? r.json() : Promise.reject(new Error(String(r.status)))))
      .then(setItens)
      .catch((e: Error) => { if (e.name !== 'AbortError') console.error(e) })
    return () => controle.abort()
  }, [url])

  return <FlatList data={itens} keyExtractor={(i) => i.id} renderItem={({ item }) => <Text>{item.nome}</Text>} />
}
```

## Offline

`AsyncStorage` serve para preferências pequenas e **não é criptografado**. Para muitos dados, use SQLite. Token vai em armazenamento seguro ([Segurança, biometria e Firebase](05-seguranca-e-firebase.md)).

> **Vale saber:** Antes de adotar `react-native-fast-image`, `react-native-threads` ou Realm, confira a manutenção e o suporte à Nova Arquitetura.

## Para revisar

1. Por que não medir em modo de desenvolvimento?
2. O que `ScrollView` faz com mil itens?
3. Onde não guardar um token?

## Para aprofundar

- [Visão geral de performance](https://reactnative.dev/docs/performance)
- [Otimizar a FlatList](https://reactnative.dev/docs/optimizing-flatlist-configuration)
- [DevTools](https://reactnative.dev/docs/react-native-devtools)
- [FlatList](https://reactnative.dev/docs/flatlist) · [Hermes](https://reactnative.dev/docs/hermes)

---

← [Single SPA: parcels e utilitários](../09-microfrontends/09-single-spa-utilitarios.md) · [Índice](../README.md) · [Animações](02-animacoes.md) →
