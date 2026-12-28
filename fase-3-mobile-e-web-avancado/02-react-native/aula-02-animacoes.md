# Aula 2 - Animações com Animated e Reanimated

> Fase 3 · React Native · Prof. Vinicios Neves · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622388&c=16751) · [Código](https://github.com/FIAP/react-native-animated)

## Em uma frase

`Animated` resolve efeitos simples; `Reanimated` roda na thread de interface e é melhor para gestos e animações complexas.

## Comparação

| Ideia | Animated | Reanimated |
|---|---|---|
| Valor | `useRef(new Animated.Value(0))` | `useSharedValue(0)` |
| Duração fixa | `Animated.timing` | `withTiming` |
| Mola | `Animated.spring` | `withSpring` |
| Em sequência | `Animated.sequence` | `withSequence` |
| Ao mesmo tempo | `Animated.parallel` | Atribuir a vários valores |
| Com atraso | `Animated.stagger` | `withDelay` |
| Repetir | `Animated.loop` | `withRepeat(anim, -1, true)` |

> **Correção:** o texto cita `withParallel` no Reanimated. Essa função não existe: basta iniciar as animações juntas.

## Animated

```tsx
import { useEffect, useRef } from 'react'
import { Animated } from 'react-native'

export function Pulsar() {
  const opacidade = useRef(new Animated.Value(0)).current

  useEffect(() => {
    const animacao = Animated.loop(
      Animated.sequence([
        Animated.timing(opacidade, { toValue: 1, duration: 800, useNativeDriver: true }),
        Animated.timing(opacidade, { toValue: 0, duration: 800, useNativeDriver: true }),
      ]),
    )
    animacao.start()
    return () => animacao.stop()
  }, [opacidade])

  return <Animated.View style={{ width: 80, height: 80, backgroundColor: 'teal', opacity: opacidade }} />
}
```

`useNativeDriver: true` tira o trabalho da thread JavaScript, mas só aceita `transform` e `opacity`, não `width` ou `height`.

## Reanimated

```tsx
import { Pressable } from 'react-native'
import Animated, { useAnimatedStyle, useSharedValue, withSpring, withTiming } from 'react-native-reanimated'

export function Caixa() {
  const y = useSharedValue(0)
  const escala = useSharedValue(1)
  const estilo = useAnimatedStyle(() => ({ transform: [{ translateY: y.value }, { scale: escala.value }] }))

  function mover() {
    y.value = withTiming(100, { duration: 500 })
    escala.value = withSpring(1.5)
  }

  return (
    <Pressable onPress={mover} accessibilityLabel="Mover caixa">
      <Animated.View style={[{ width: 80, height: 80, backgroundColor: 'teal' }, estilo]} />
    </Pressable>
  )
}
```

Instale com `npx expo install react-native-reanimated`, que escolhe a versão compatível.

> **Atenção:** o `Animated` do Reanimated e o do React Native têm o mesmo nome. Importar do lugar errado foi o tropeço do vídeo.

## Boas práticas

- Interação de toque: entre 150 e 300 ms.
- Respeite quem reduz movimento no sistema (`useReducedMotion`).
- Pare animações contínuas ao sair da tela.

## Leitura indicada (não resumida)

- [Animated](https://reactnative.dev/docs/animated) · [Reanimated](https://docs.swmansion.com/react-native-reanimated)

## Para revisar

1. O que o driver nativo não anima?
2. Como fazer duas animações juntas no Reanimated?
3. Quando preferir mola a duração fixa?
