# Aula 4 - Desempenho e Otimização em Mobile

> Fase 4 · Aplicações Mobile com Arquiteturas Modernas · Prof. Dan Vitoriano · 4 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=648000&c=17474) · [Código](https://github.com/FIAP/flutter_clean_architecture_application)

*Parte final das transcrições não consultada.*

## Em uma frase

Meça em aparelho real no modo *profile* e reduza o que é reconstruído e desenhado a cada quadro.

```bash
flutter run --profile
flutter build apk --analyze-size --target-platform android-arm64
```

O modo de depuração é lento por natureza: não tire conclusões dele.

## Tempo e espaço

| Tipo | Sintoma | Causa comum |
|---|---|---|
| Tempo | Travadas, abertura lenta | Reconstrução demais, cálculo no `build` |
| Espaço | App fecha, aparelho esquenta | Imagem grande, inscrição não cancelada |

A 60 Hz, cada quadro tem 16 ms; a 120 Hz, 8 ms.

## Flutter DevTools

- **Performance:** quadros lentos.
- **Inspector:** contagem de reconstruções.
- **Memory:** o que não foi liberado.
- **Network** e **CPU Profiler**.

No VS Code: `Dart: Open DevTools`.

## O que fazer

- `const` sempre que possível.
- Divida widgets grandes; deixe o estado perto de quem muda.
- **Classe de widget** em vez de função que devolve widget: o Flutter consegue pular a reconstrução.
- `ListView.builder` e `itemExtent` quando a altura é fixa.
- `cacheWidth` nas imagens.
- Evite `Opacity` em animação: use `FadeTransition` ou cor com transparência. No vídeo, uma camada translúcida sobre conteúdo que muda é o exemplo de tela cara.
- Evite recorte com suavização sem necessidade.
- Trabalho pesado em `Isolate.run`, como JSON grande.
- `dispose()` em controladores e inscrições.

> **Atenção:** não sobrescreva `operator ==` em widgets para ganhar desempenho. A comparação pode custar mais que reconstruir e gerar tela desatualizada.

## React Native

As mesmas ideias: `FlatList`, `memo` com critério e Reanimated. Veja [Performance em React Native](../../fase-3-mobile-e-web-avancado/02-react-native/aula-01-performance.md).

## Leitura indicada (não resumida)

- [Flutter DevTools](https://docs.flutter.dev/tools/devtools)

## Para revisar

1. Por que não medir em modo de depuração?
2. Por que `Opacity` animada é cara?
3. Quando usar um Isolate?
