# Estado e streams

## Em uma frase

Use `setState` para o que é só de um widget; suba o estado quando mais de uma tela precisar dele.

## setState

```dart
void _adicionar(String caminho) => setState(() => _imagens.add(caminho));
```

- Chama `build` de novo **naquele** widget e nos filhos não constantes.
- Deixe-o o mais baixo possível na árvore. Separe em um widget menor a parte que muda, para não reconstruir a tela toda.
- Faça o trabalho demorado antes; dentro do `setState`, só a troca do valor.

## Opções

| Opção | Quando |
|---|---|
| `setState` | Local: campo, aba, expandir |
| `ValueNotifier` + `ValueListenableBuilder` | Um valor, sem pacote |
| `Provider` | Compartilhar em app pequeno ou médio |
| `Riverpod` | Compartilhar com dependências e testes mais simples |
| `BLoC` | Fluxos com muitos eventos e regras |

## Stream na tela

```dart
class ListaAoVivo extends StatelessWidget {
  const ListaAoVivo({super.key, required this.fotos});

  final Stream<List<String>> fotos;

  @override
  Widget build(BuildContext context) => StreamBuilder<List<String>>(
        stream: fotos,
        builder: (context, snap) {
          if (snap.hasError) return const Text('Não foi possível carregar');
          final lista = snap.data;
          if (lista == null) return const CircularProgressIndicator();
          if (lista.isEmpty) return const Text('Nenhuma foto');
          return ListView(children: [for (final f in lista) ListTile(title: Text(f))]);
        },
      );
}
```

> **Atenção:** Não **crie** a Stream ou o Future dentro do `build`. Cada reconstrução abriria outra conexão. Crie no `initState` ou em um serviço.

> **Atenção:** `$ {items.length}`, com espaço, não interpola. O correto é `${items.length}`.

Escolha **uma** solução de estado por projeto. Consistência vale mais que a biblioteca.

## Para revisar

1. Como evitar reconstruir a tela inteira?
2. Por que não criar um Future no `build`?
3. Quando `Provider` passa a valer a pena?

## Para aprofundar

- [Gerenciamento de estado](https://docs.flutter.dev/data-and-backend/state-mgmt/intro)
- [Usar streams](https://dart.dev/libraries/async/using-streams)

---

← [Navegação](02-navegacao.md) · [Índice](../README.md) · [Câmera, armazenamento e sensores](04-camera-armazenamento-sensores.md) →
