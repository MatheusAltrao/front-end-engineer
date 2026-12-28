# Aula 3 - Programação Assíncrona com Dart

> Fase 3 · Fundamentos de Dart e Introdução ao Flutter · Prof. Filipe · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622404&c=16751)

## Em uma frase

`Future` entrega **um** valor depois; `Stream` entrega **vários** ao longo do tempo.

| Dart | Parecido em JavaScript |
|---|---|
| `Future` | `Promise` |
| `Stream` | Gerador assíncrono ou evento |

```dart
import 'dart:async';

Future<String> buscarNome() async {
  await Future<void>.delayed(const Duration(seconds: 1));
  return 'Ana';
}

Stream<int> contar(int ate) async* {
  for (var i = 1; i <= ate; i++) {
    await Future<void>.delayed(const Duration(milliseconds: 300));
    yield i;
  }
}

Future<void> main() async {
  try {
    print(await buscarNome().timeout(const Duration(seconds: 3)));
  } on TimeoutException {
    print('Demorou demais');
  }

  final (a, b) = await (buscarNome(), buscarNome()).wait; // em paralelo
  print('$a e $b');

  await for (final n in contar(3)) {
    print(n);
  }
}
```

- Sem `await`, o erro de um `Future` pode escapar do `try`. Use `unawaited()` quando for de propósito, como em um registro de análise.
- `await for` espera a Stream terminar. Para uma que não termina, use `listen` e guarde a inscrição.
- Cancele com `subscription.cancel()` ao sair da tela.
- Uma Stream comum aceita **um** ouvinte. Para vários, use `.broadcast()`.

> **Correção:** o texto recomenda `async` para trabalho intenso de CPU. Não ajuda: `async` só evita esperar por entrada e saída. Para cálculo pesado, use `Isolate.run`.

> **Correção:** o texto edita `lib/main.dart` e roda `dart run`. Em projeto de console, o arquivo executado fica em `bin/`.

## Para revisar

1. Quando usar Stream em vez de Future?
2. Por que `async` não resolve um cálculo pesado?
3. O que acontece se você não cancelar uma inscrição?
