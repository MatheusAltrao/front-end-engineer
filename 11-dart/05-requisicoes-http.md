# Requisições HTTP

## Em uma frase

Converta o JSON em uma classe logo na chegada e trate falha de rede e status de erro.

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

class Post {
  const Post({required this.id, required this.titulo});

  factory Post.fromJson(Map<String, dynamic> json) => switch (json) {
        {'id': final int id, 'title': final String titulo} => Post(id: id, titulo: titulo),
        _ => throw const FormatException('Post inválido'),
      };

  final int id;
  final String titulo;
}

class PostApi {
  PostApi(this._client);

  final http.Client _client;
  static const _base = 'https://jsonplaceholder.typicode.com';
  static const _json = {'Content-Type': 'application/json; charset=UTF-8'};

  Future<Post> buscar(int id) async {
    final res = await _client.get(Uri.parse('$_base/posts/$id')).timeout(const Duration(seconds: 10));
    if (res.statusCode != 200) throw http.ClientException('Erro ${res.statusCode}');
    return Post.fromJson(jsonDecode(res.body) as Map<String, dynamic>);
  }

  Future<void> atualizar(Post p) async {
    final res = await _client.put(
      Uri.parse('$_base/posts/${p.id}'),
      headers: _json,
      body: jsonEncode({'id': p.id, 'title': p.titulo}),
    );
    if (res.statusCode != 200) throw http.ClientException('Erro ${res.statusCode}');
  }
}

Future<void> main() async {
  final client = http.Client();
  try {
    print((await PostApi(client).buscar(1)).titulo);
  } finally {
    client.close();
  }
}
```

| Operação | Método | Sucesso comum |
|---|---|---|
| Ler | `GET` | 200 |
| Criar | `POST` | 201 |
| Atualizar | `PUT` / `PATCH` | 200 ou 204 |
| Remover | `DELETE` | 200 ou 204 |

> **Erro comum:** Aceitar só 200 no `DELETE`. Muitas APIs respondem **204**, sem corpo; nesse caso não chame `jsonDecode`.

- API de teste que guarda dados na memória perde tudo ao reiniciar.
- **Interceptor:** registra ou acrescenta cabeçalho em toda chamada. O pacote `dio` já traz esse recurso. Não registre token nem dados pessoais.
- Receber o `Client` pelo construtor facilita o teste com `MockClient`.
- No emulador Android, a sua máquina é `10.0.2.2`, não `localhost`.

## Para revisar

1. Por que converter o JSON em classe?
2. O que fazer com uma resposta 204?
3. Por que receber o `Client` por parâmetro?

## Para aprofundar

- [JSON em Dart](https://dart.dev/libraries/serialization/json)
- [Buscar dados](https://docs.flutter.dev/cookbook/networking/fetch-data)

---

← [Pacotes](04-pacotes.md) · [Índice](../README.md) · [Do Dart ao Flutter](06-do-dart-ao-flutter.md) →
