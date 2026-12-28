# Aula 3 - Gerenciamento de Estado e Streams

> Fase 3 · Aplicações Mobile com Flutter · Prof. Filipe · 4 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622417&c=16751) · [Código](https://github.com/fiap-pos-flutter/desenvolvimento-aplicacoes-mobile-flutter)

## Em uma frase

Use `setState` para o que é só de um widget; suba o estado quando mais de uma tela precisar dele.

## setState

```dart
void _adicionar(String caminho) => setState(() => _imagens.add(caminho));
```

- Chama `build` de novo **naquele** widget e nos filhos não constantes.
- Deixe-o o mais baixo possível na árvore. No vídeo, a melhoria foi separar em um widget menor a parte que muda, para não reconstruir a tela toda.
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

> **Atenção:** não **crie** a Stream ou o Future dentro do `build`. Cada reconstrução abriria outra conexão. Crie no `initState` ou em um serviço.

> **Correção:** um exemplo do texto traz `$ {items.length}` com espaço. O correto é `${items.length}`, ou o valor não é interpolado.

Escolha **uma** solução de estado por projeto. Consistência vale mais que a biblioteca.

## Para revisar

1. Como evitar reconstruir a tela inteira?
2. Por que não criar um Future no `build`?
3. Quando `Provider` passa a valer a pena?
