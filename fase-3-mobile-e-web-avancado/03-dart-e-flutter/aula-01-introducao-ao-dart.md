# Aula 1 - Introdução ao Dart

> Fase 3 · Fundamentos de Dart e Introdução ao Flutter · Prof. Filipe · 7 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622402&c=16751)

> Os exemplos de Dart e Flutter destas notas **não foram executados**: o SDK não estava disponível ao escrevê-las. Teste no [DartPad](https://dartpad.dev/).

*Parte final das transcrições não consultada.*

## Em uma frase

Dart é uma linguagem tipada do Google, usada no Flutter, que compila para celular, desktop e web.

## Dois modos de compilação

| Modo | Quando | Ganho |
|---|---|---|
| **JIT** | Desenvolvimento | *Hot reload*: a mudança aparece em segundos |
| **AOT** | Produção | Código de máquina, abertura rápida |

Na web, vira JavaScript ou WebAssembly.

## Instalar

Instale o **Flutter SDK**: ele já traz o Dart. Adicione `flutter/bin` ao `PATH` e confira com `flutter doctor`.

```bash
dart create introducao_dart
cd introducao_dart
dart run
dart test
```

| Pasta | Conteúdo |
|---|---|
| `bin/` | Ponto de entrada |
| `lib/` | Código reutilizável |
| `test/` | Testes |
| `pubspec.yaml` | Nome, versão e dependências |

## Linguagem

```dart
void main() {
  final cidade = 'Campinas';        // não muda; definido na execução
  const maximo = 10;                // constante na compilação
  String? apelido;                  // pode ser nulo
  final notas = [8.5, 9.0, 7.0];

  final media = notas.reduce((a, b) => a + b) / notas.length;
  print('$cidade: ${media.toStringAsFixed(1)} de $maximo');
  print(apelido?.toUpperCase() ?? 'sem apelido');

  final (soma, itens) = resumo(notas);
  print('$soma em $itens notas');
}

(double, int) resumo(List<double> n) => (n.fold(0.0, (a, b) => a + b), n.length);

double desconto(double valor, {required double porcento}) => valor * (1 - porcento / 100);
```

- `List`, `Map` e `Set` são as coleções principais.
- Parâmetros entre `{}` são nomeados; `required` os torna obrigatórios.
- Desde o Dart 3, a proteção contra nulo é **obrigatória**.

> **Correção:** o texto fala em "tipagem estática opcional". Hoje o Dart é estaticamente tipado: omitir o tipo só faz o compilador **deduzi-lo**. `dynamic` desliga a checagem e deve ser evitado.

## Leitura indicada (não resumida)

- [Documentação do Dart](https://dart.dev/guides) · [Pacotes](https://pub.dev/)

## Para revisar

1. Qual a diferença entre `final` e `const`?
2. O que o AOT melhora?
3. Quando usar `??`?
