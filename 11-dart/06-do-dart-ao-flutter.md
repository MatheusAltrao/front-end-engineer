# Do Dart ao Flutter

## Em uma frase

No Flutter, tudo é **widget**: a tela é uma árvore de peças pequenas combinadas.

```bash
flutter create meu_app
cd meu_app
flutter run -d chrome
```

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MeuApp());

class MeuApp extends StatelessWidget {
  const MeuApp({super.key});

  @override
  Widget build(BuildContext context) => MaterialApp(
        title: 'Meu app',
        theme: ThemeData(colorScheme: ColorScheme.fromSeed(seedColor: Colors.teal)),
        home: const Contador(),
      );
}

class Contador extends StatefulWidget {
  const Contador({super.key});

  @override
  State<Contador> createState() => _ContadorState();
}

class _ContadorState extends State<Contador> {
  int _total = 0;

  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: AppBar(title: const Text('Contador')),
        body: Center(child: Text('$_total', style: Theme.of(context).textTheme.displayMedium)),
        floatingActionButton: FloatingActionButton(
          onPressed: () => setState(() => _total++),
          tooltip: 'Somar',
          child: const Icon(Icons.add),
        ),
      );
}
```

## Widgets básicos

| Quero | Widget |
|---|---|
| Estrutura da tela | `Scaffold` |
| Empilhar na vertical ou horizontal | `Column`, `Row` |
| Ocupar o espaço que sobra | `Expanded` |
| Espaço | `Padding`, `SizedBox` |
| Cor, borda, fundo | `Container` |
| Lista rolável | `ListView.builder` |
| Botão | `FilledButton`, `ElevatedButton`, `TextButton`, `IconButton` |

- **Stateless:** só depende do que recebe. **Stateful:** guarda algo que muda.
- `ListView` dentro de `Column` precisa de `Expanded`; sem isso, a altura fica sem limite e dá erro.
- `const` evita reconstruir partes fixas.

> **Mudou:** `FlatButton` foi removido. Use `TextButton`.

## Hot reload x hot restart

- **Reload** (`r`): aplica a mudança e **mantém** o estado e a tela atual.
- **Restart** (`R`): reinicia o app e perde o estado. Necessário ao mudar `main()` ou valores iniciais.

## Projeto prático

App de **console** em Dart que recebe um valor em reais e mostra a conversão para três moedas, usando uma API pública de câmbio.

> **Atenção:** Use `https`, leia a chave (se houver) de uma variável de ambiente e não a envie ao Git. Trate também a falta de internet.

## Para revisar

1. Quando um widget precisa ser Stateful?
2. Por que o `Expanded` ao redor da lista?
3. Quando o hot reload não basta?

## Para aprofundar

- [Widgets](https://docs.flutter.dev/ui)
- [Interfaces de linha de comando](https://dart.dev/libraries/dart-io)

---

← [Requisições HTTP](05-requisicoes-http.md) · [Índice](../README.md) · [Interfaces](../12-flutter/01-interfaces.md) →
