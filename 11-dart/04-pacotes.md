# Pacotes

## Em uma frase

Pacote é código Dart; plugin é um pacote que também conversa com o sistema nativo.

## Usar

```bash
dart pub add intl
dart pub outdated
```

```dart
import 'package:intl/date_symbol_data_local.dart';
import 'package:intl/intl.dart';

Future<void> main() async {
  await initializeDateFormatting('pt_BR');
  final agora = DateTime.now();
  print(DateFormat('dd/MM/yyyy HH:mm').format(agora));
  print(DateFormat.yMMMMd('pt_BR').format(agora));
  print(NumberFormat.simpleCurrency(locale: 'pt_BR').format(1234.5));
}
```

> **Atenção:** Para `pt_BR` é preciso chamar `initializeDateFormatting` antes. Sem isso, a formatação falha.

## Versões

`^1.2.3` aceita da 1.2.3 até antes da 2.0.0. Em versões `0.x`, vai só até a próxima menor (`^0.17.0` fica abaixo de `0.18.0`).

- Envie o `pubspec.lock` ao Git em **aplicações**.
- Não copie versões de tutoriais. Use `pub add` para pegar a atual.

## Avaliar no pub.dev

- Publicador verificado, pontuação e data da última versão.
- Plataformas aceitas: um plugin pode não ter web.
- Licença e quantidade de dependências.

## Criar o seu

```bash
dart create -t package saudacoes
dart pub publish --dry-run
```

O que fica em `lib/` é público; `lib/src/` é interno. Para publicar, precisa de README, CHANGELOG e licença.

> **Atenção:** Uma versão publicada não pode ser apagada livremente. Confira se não há segredo nos arquivos.

Dentro de um repositório, use dependência por caminho (`path: ../saudacoes`) sem publicar.

## Para revisar

1. O que diferencia pacote de plugin?
2. O que `^1.2.3` permite?
3. O que conferir antes de adotar um pacote?

## Para aprofundar

- [Usar pacotes](https://dart.dev/tools/pub/packages)
- [Versionamento](https://dart.dev/tools/pub/versioning)

---

← [Assincronia, streams e isolates](03-assincronia.md) · [Índice](../README.md) · [Requisições HTTP](05-requisicoes-http.md) →
