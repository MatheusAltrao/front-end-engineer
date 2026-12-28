# Módulos nativos

## Em uma frase

Use uma biblioteca mantida; escreva código nativo só quando não houver opção.

## Escolher uma biblioteca

- Tem atualização recente e problemas respondidos?
- Funciona com a sua versão e com a **Nova Arquitetura**?
- Cobre Android e iOS?
- Dá para trocar depois? Isole o uso em um arquivo seu.

## Expo e código nativo

> **Mudou:** **ejetar** do Expo para usar código nativo ficou no passado. Hoje há *development builds*, *config plugins* e `npx expo prebuild`, e a documentação do React Native recomenda usar um framework como o Expo.

Um módulo do Expo é criado assim:

```bash
npx create-expo-module@latest --local
```

> **Mudou:** A ponte antiga (`ReactContextBaseJavaModule`) é legada. Os caminhos atuais são **Expo Modules** e **Turbo Modules**.

## Evitar vazamento de memória

| Lado | Cuidado |
|---|---|
| JavaScript | Remover inscrição no retorno do `useEffect` |
| Android | Cancelar sensores; não guardar `Activity` |
| iOS | Usar `weak` em delegates e closures |

```ts
import { useEffect, useState } from 'react'
import { AppState } from 'react-native'

export function useEstadoDoApp() {
  const [estado, setEstado] = useState<string>(AppState.currentState ?? 'unknown')
  useEffect(() => {
    const inscricao = AppState.addEventListener('change', setEstado)
    return () => inscricao.remove()
  }, [])
  return estado
}
```

## Permissões

Peça na hora em que o recurso for usado, explique o motivo e trate a recusa com uma alternativa.

## Navegação em apps grandes

- Layout global e um por grupo de rotas.
- Lógica de navegação separada da interface.
- Links, histórico e telas protegidas decididos em um só lugar.

## Projeto prático

Diário de caminhadas em React Native: registre um passeio com foto e localização, liste os anteriores e funcione sem internet, sincronizando depois. Inclua testes e meça a fluidez da lista.

## Para revisar

1. O que verificar antes de instalar uma biblioteca nativa?
2. O que substituiu o "ejetar"?
3. Quando pedir permissão da câmera?

## Para aprofundar

- [Expo Modules](https://docs.expo.dev/modules/overview/)
- [Development builds](https://docs.expo.dev/develop/development-builds/introduction/)
- [Nova Arquitetura](https://docs.expo.dev/guides/new-architecture/)

---

← [Testes](06-testes.md) · [Índice](../README.md) · [Primeiros passos em Dart](../11-dart/01-introducao.md) →
