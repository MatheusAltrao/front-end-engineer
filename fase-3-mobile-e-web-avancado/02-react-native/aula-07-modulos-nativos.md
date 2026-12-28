# Aula 7 - Módulos Nativos e Navegação em Apps Complexos

> Fase 3 · React Native · Prof. Vinicios Neves · 1 vídeo
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622393&c=16751)

## Em uma frase

Use uma biblioteca mantida; escreva código nativo só quando não houver opção.

## Escolher uma biblioteca

- Tem atualização recente e problemas respondidos?
- Funciona com a sua versão e com a **Nova Arquitetura**?
- Cobre Android e iOS?
- Dá para trocar depois? Isole o uso em um arquivo seu.

## Expo e código nativo

> **Correção (mudou):** o texto fala em **ejetar** do Expo para usar código nativo. Isso ficou no passado. Hoje há *development builds*, *config plugins* e `npx expo prebuild`, e a documentação do React Native recomenda usar um framework como o Expo.

Um módulo do Expo é criado assim:

```bash
npx create-expo-module@latest --local
```

> **Correção:** o exemplo Java e Swift do texto usa a ponte antiga (`ReactContextBaseJavaModule`), hoje legada. Os caminhos atuais são **Expo Modules** e **Turbo Modules**. O código Java também não importa `Toast`, e o `keyWindow` do iOS está obsoleto.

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

## Desafio do módulo (não vale nota)

Construir o Bytebank em React Native seguindo o [Figma](https://www.figma.com/design/ns5TC3X5Xr8V7I3LYKg9KA/Projeto-Financeiro), com navegação, recursos nativos, boa experiência, desempenho e testes.

## Para revisar

1. O que verificar antes de instalar uma biblioteca nativa?
2. O que substituiu o "ejetar"?
3. Quando pedir permissão da câmera?
