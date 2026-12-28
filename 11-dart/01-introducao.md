# Primeiros passos em Dart

> Os exemplos de Dart e Flutter destas notas **não foram executados**: o SDK não estava disponível ao escrevê-las. Teste no [DartPad](https://dartpad.dev/).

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

> **Vale saber:** A tipagem do Dart não é opcional. Omitir o tipo só faz o compilador **deduzi-lo**. `dynamic` desliga a checagem e deve ser evitado.

## Tipos na prática

```dart
void main() {
  // Lista: ordem e repetição
  final pares = <int>[4, 6, 6];
  // Conjunto: sem repetição
  final unicos = {...pares};
  // Mapa: chave e valor, parecido com JSON
  final pessoa = <String, dynamic>{
    'nome': 'Felipe',
    'conjuge': {'nome': 'Ana'},
  };

  print('$pares $unicos ${pessoa['conjuge']['nome']}'); // [4, 6, 6] {4, 6} Ana

  final (texto, numero) = paridade(10);
  print('$texto: $numero'); // par: 10
}

// Record: devolve dois valores sem criar uma classe
(String, int) paridade(int n) => (n.isEven ? 'par' : 'ímpar', n);
```

- Interpolação (`'$nome'`) dispensa `toString()` e o `+`.
- `final` recebe valor uma vez. Para lista que não muda, use `const` ou `List.unmodifiable`.
- `if (ativo)` basta; `if (ativo == true)` é repetição.
- `dynamic` desliga a verificação de tipos. Converta o JSON em **classe** logo na entrada.

> **Erro comum:** Achar que conjuntos são desordenados. O `Set` padrão do Dart **mantém a ordem de inclusão**; o que ele não faz é repetir. E records servem também para dar nome aos campos: `({String nome, int idade})`.

## Para revisar

1. Qual a diferença entre `final` e `const`?
2. O que o AOT melhora?
3. Quando usar `??`?

## Para aprofundar

- [Tour da linguagem](https://dart.dev/language)
- [Records](https://dart.dev/language/records)
- [Null safety](https://dart.dev/null-safety)
- [Documentação do Dart](https://dart.dev/guides) · [Pacotes](https://pub.dev/)

---

← [Módulos nativos](../10-react-native/07-modulos-nativos.md) · [Índice](../README.md) · [Orientação a objetos](02-orientacao-a-objetos.md) →
