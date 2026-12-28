# Aula 4 - Desempenho e Otimização em Mobile

> Fase 4 · Aplicações Mobile com Arquiteturas Modernas · Prof. Dan Vitoriano · 4 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=648000&c=17474) · [Código](https://github.com/FIAP/flutter_clean_architecture_application)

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

## Listas e chaves

- `ListView.builder` cria só o que aparece. O exemplo é uma busca com 773 livros.
- `Key` identifica o item quando a lista muda. É obrigatória no `Dismissible` (arrastar para remover).
- `const` diz que aquele trecho não muda; o editor sugere onde colocar.

> **Correção:** `ListView.builder` evita **desenhar** tudo, mas a resposta da API já veio inteira. Para muitos itens, pagine também no servidor.

## Como o Flutter desenha

Toque → animação → **build** → **layout** → **paint** → composição → GPU. O `build` barato e a pintura pequena são o que está no seu controle.

## Tamanho do app

`--analyze-size` gera um JSON para abrir em *DevTools → App size*. A aba **Diff** compara duas versões e mostra o que cresceu.

## Nova arquitetura do React Native

| Peça | Papel |
|---|---|
| JSI | JavaScript chama o nativo direto, sem mandar JSON pela *bridge* |
| Fabric | Desenha a interface |
| TurboModules | Módulos nativos carregados quando usados |
| Codegen | Gera a ligação tipada **durante o build** |

> **Atualização:** o vídeo trata como novidade opcional. Ela é padrão desde a versão 0.76 (2024), e as versões recentes não permitem mais desligá-la. Confira bibliotecas antigas no [React Native Directory](https://reactnative.directory/).

> **Correção:** a versão 0.x não significa que o React Native seja experimental. É usado em produção por grandes empresas há anos.

## Outras opções

| Tipo | Exemplos | Como funciona |
|---|---|---|
| Multiplataforma | Flutter, React Native | Interface própria ou nativa |
| Kotlin Multiplatform | Android + iOS | Compartilha lógica; com Compose, também a tela |
| Híbrido | Ionic + Capacitor | Site dentro de uma WebView |
| PWA | Site instalável | Navegador, sem loja |

**Flock** é um *fork* do Flutter criado pela comunidade em 2024.

> **Correção:** o Capacitor não é específico para PWA. Ele empacota o site como app nativo e dá acesso ao aparelho, no lugar do Cordova.

## Leitura indicada (não resumida)

- [Flutter DevTools](https://docs.flutter.dev/tools/devtools)

## Para revisar

1. Por que não medir em modo de depuração?
2. Por que `Opacity` animada é cara?
3. Quando usar um Isolate?
