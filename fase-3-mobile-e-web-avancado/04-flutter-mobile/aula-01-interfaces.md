# Aula 1 - Interfaces de Usuário para Mobile com Flutter

> Fase 3 · Aplicações Mobile com Flutter · Prof. Filipe · 6 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622415&c=16751) · [Código](https://github.com/fiap-pos-flutter/desenvolvimento-aplicacoes-mobile-flutter)

O projeto da disciplina é uma **galeria de imagens**, que cresce a cada aula.

> Os exemplos de Flutter desta disciplina não foram executados.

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

## Mais componentes

| Widget | Uso |
|---|---|
| `Card` + `ListTile` | Item com ícone, título, subtítulo e seta |
| `DropdownButton` | Escolher uma opção |
| `Switch`, `Checkbox` | Ligar e marcar |
| `Expanded` | Dividir o espaço em `Row` ou `Column` |
| `SizedBox` | Espaço ou tamanho fixo |
| `SingleChildScrollView` | Rolar conteúdo maior que a tela |

**Faixa amarela e preta** significa que o conteúdo passou do espaço. Permita rolagem ou use `Expanded`.

**Lista dentro de coluna rolável:** o vídeo usa `shrinkWrap: true` e `NeverScrollableScrollPhysics`. Serve para poucos itens, mas cria **todos** de uma vez. Em lista grande, use `CustomScrollView` com `SliverList`.

Atalho: `Ctrl` + `.` sobre um widget → *Wrap with...*

## Stateless x Stateful

| | Stateless | Stateful |
|---|---|---|
| Guarda valor que muda | Não | Sim |
| `setState` | Não | Sim |
| Exemplo | Texto, ícone | Contador, formulário |

```dart
class Contador extends StatefulWidget {
  const Contador({super.key});
  @override
  State<Contador> createState() => _ContadorState();
}

class _ContadorState extends State<Contador> {
  int _total = 0;

  @override
  Widget build(BuildContext context) => FilledButton(
        onPressed: () => setState(() => _total++),
        child: Text('Total: $_total'),
      );
}
```

Mudar a variável sem `setState` não atualiza a tela. Comece com Stateless e converta quando precisar.

> **Correção:** o vídeo diz que só o Stateful é redesenhado. O `setState` refaz o `build` dele **e dos filhos**, inclusive Stateless; só escapam os `const`. Por isso o estado deve ficar no menor pedaço possível.

São duas classes porque o widget é recriado o tempo todo e o `State` permanece, guardando o valor.

## Para revisar

1. Por que `builder` em vez de uma lista pronta?
2. O que `cacheWidth` economiza?
3. Onde declarar as imagens?
