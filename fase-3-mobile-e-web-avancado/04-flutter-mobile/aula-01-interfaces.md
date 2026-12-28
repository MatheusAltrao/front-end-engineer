# Aula 1 - Interfaces de Usuário para Mobile com Flutter

> Fase 3 · Aplicações Mobile com Flutter · Prof. Filipe · 6 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622415&c=16751) · [Código](https://github.com/fiap-pos-flutter/desenvolvimento-aplicacoes-mobile-flutter)

O projeto da disciplina é uma **galeria de imagens**, que cresce a cada aula.

> Os exemplos de Flutter desta disciplina não foram executados.

*Parte final das transcrições não consultada.*

## Em uma frase

Monte a tela com widgets do Material, carregue só o que aparece e deixe cores e textos no tema.

## Ambiente

1. Flutter SDK no `PATH`.
2. Android Studio (SDK e emulador); Xcode para iOS, só no macOS.
3. Extensão Flutter no VS Code.
4. `flutter doctor` até não restar pendência.

## Galeria

```yaml
flutter:
  assets:
    - assets/images/
```

```dart
import 'package:flutter/material.dart';

class Galeria extends StatelessWidget {
  const Galeria({super.key, required this.imagens});

  final List<String> imagens;

  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: AppBar(title: const Text('Galeria')),
        body: GridView.builder(
          padding: const EdgeInsets.all(8),
          gridDelegate: const SliverGridDelegateWithMaxCrossAxisExtent(
            maxCrossAxisExtent: 220,
            crossAxisSpacing: 8,
            mainAxisSpacing: 8,
          ),
          itemCount: imagens.length,
          itemBuilder: (context, i) => ClipRRect(
            borderRadius: BorderRadius.circular(12),
            child: Image.asset(
              imagens[i],
              fit: BoxFit.cover,
              cacheWidth: 440,
              semanticLabel: 'Foto ${i + 1}',
            ),
          ),
        ),
      );
}
```

- `GridView.builder` cria só os itens visíveis.
- `maxCrossAxisExtent` adapta o número de colunas à largura. O texto fixa 2.
- `cacheWidth` reduz a memória gasta por fotos grandes.

> **Atualização:** o texto usa `primarySwatch`. No Material 3, padrão atual, prefira `ColorScheme.fromSeed(seedColor: ...)`.

## Escolha de componente

- Consulte o catálogo do Material antes de criar do zero.
- Campo com `labelText`: o rótulo sobe ao receber foco e continua visível.
- `BottomSheet` para opções rápidas; `AlertDialog` para decisões importantes.

## Para revisar

1. Por que `builder` em vez de uma lista pronta?
2. O que `cacheWidth` economiza?
3. Onde declarar as imagens?
