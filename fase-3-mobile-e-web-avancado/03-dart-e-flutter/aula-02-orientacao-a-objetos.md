# Aula 2 - Programação Orientada a Objetos com Dart

> Fase 3 · Fundamentos de Dart e Introdução ao Flutter · Prof. Filipe · 5 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622403&c=16751)

*Parte final das transcrições não consultada.*

## Em uma frase

Classes juntam dados e regras; prefira composição e interfaces a árvores profundas de herança.

```dart
abstract interface class ItemLoja {
  String get resumo;
}

class Produto implements ItemLoja {
  Produto(this.nome, this.preco, int estoque) : _estoque = estoque {
    if (preco < 0 || estoque < 0) throw ArgumentError('Valor negativo');
  }

  final String nome;
  final double preco;
  int _estoque;

  int get estoque => _estoque;

  void vender(int quantidade) {
    if (quantidade <= 0 || quantidade > _estoque) throw StateError('Quantidade inválida');
    _estoque -= quantidade;
  }

  @override
  String get resumo => '$nome: R\$ ${preco.toStringAsFixed(2)}';
}

class Eletronico extends Produto {
  Eletronico(super.nome, super.preco, super.estoque, {required this.garantiaMeses});

  final int garantiaMeses;

  @override
  String get resumo => '${super.resumo} ($garantiaMeses meses de garantia)';
}

void main() {
  final List<ItemLoja> itens = [
    Produto('Livro', 30, 100),
    Eletronico('Celular', 1000, 50, garantiaMeses: 24),
  ];
  for (final item in itens) {
    print(item.resumo);
  }
}
```

| Conceito | No exemplo |
|---|---|
| Encapsulamento | `_estoque` só muda por `vender` |
| Herança | `Eletronico extends Produto` |
| Interface | `ItemLoja` define o que oferecer |
| Polimorfismo | A lista trata todos como `ItemLoja` |

- `extends` herda o código; `implements` só o contrato; `with` mistura um *mixin*.
- `_` torna privado **ao arquivo (biblioteca)**, não à classe.

> **Correções:**
> - O texto cria getter e setter que só repassam o valor. Isso não protege nada e o próprio guia do Dart desaconselha. Use o campo direto e crie método quando houver **regra**.
> - `print('Preço: R$ $preco')` dá problema: `$` inicia interpolação. Escreva `R\$`.

## Para revisar

1. Quando `implements` é melhor que `extends`?
2. A que `_` torna o campo privado?
3. Por que `vender` é melhor que um setter de estoque?
