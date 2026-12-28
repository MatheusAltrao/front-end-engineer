# Navegação

## Em uma frase

O `Navigator` é uma pilha: `push` abre uma tela, `pop` volta e pode devolver um valor.

```dart
Future<void> abrirFoto(BuildContext context, String url) async {
  final excluir = await Navigator.of(context).push<bool>(
    MaterialPageRoute(builder: (_) => VerFoto(url: url)),
  );
  if (excluir == true && context.mounted) {
    ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('Foto excluída')));
  }
}

class VerFoto extends StatelessWidget {
  const VerFoto({super.key, required this.url});
  final String url;

  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: AppBar(actions: [
          IconButton(
            tooltip: 'Excluir',
            icon: const Icon(Icons.delete),
            onPressed: () => Navigator.of(context).pop(true),
          ),
        ]),
        body: Center(child: Image.network(url)),
      );
}
```

Depois de um `await`, confira `context.mounted`: a tela pode ter sido fechada.

| Método | Efeito |
|---|---|
| `push` | Empilha |
| `pop` | Volta, com resultado opcional |
| `pushReplacement` | Troca a atual: após o login |
| `pushAndRemoveUntil` | Limpa a pilha: ao sair da conta |

> **Atenção:** A documentação do Flutter desaconselha **rotas nomeadas** na maioria dos casos: elas são limitadas para deep link e web. Em app maior, use **go_router**.

```dart
final router = GoRouter(
  redirect: (context, state) {
    final logado = sessao.logado;
    final noLogin = state.matchedLocation == '/login';
    if (!logado) return noLogin ? null : '/login';
    return noLogin ? '/' : null;
  },
  refreshListenable: sessao,
  routes: [
    GoRoute(path: '/', builder: (_, __) => const PaginaGaleria()),
    GoRoute(path: '/login', builder: (_, __) => const PaginaLogin()),
    GoRoute(path: '/foto/:id', builder: (_, s) => PaginaFoto(id: s.pathParameters['id']!)),
  ],
);
```

Com o construtor tipado, o compilador confere o que você passa. Com `arguments`, o erro só aparece na execução.

Animação própria: `PageRouteBuilder` com `FadeTransition`. Use pouco; a transição padrão já segue cada sistema.

## Para revisar

1. Como receber um valor da tela aberta?
2. Por que conferir `context.mounted`?
3. O que limitam as rotas nomeadas?

## Para aprofundar

- [go_router](https://pub.dev/packages/go_router)
- [Deep linking](https://docs.flutter.dev/ui/navigation/deep-linking)
- [Navegação no Flutter](https://docs.flutter.dev/ui/navigation)

---

← [Interfaces](01-interfaces.md) · [Índice](../README.md) · [Estado e streams](03-estado-e-streams.md) →
