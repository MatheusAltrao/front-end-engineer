# Clean Architecture em apps

## Em uma frase

Domínio puro no centro; API e banco local são detalhes que o repositório esconde.

O exemplo é um pequeno **e-commerce** com a [Fake Store API](https://fakestoreapi.com/) e favoritos salvos no aparelho com Floor (SQLite).

## Origem das ideias

| Ano | Ideia | Contribuição |
|---|---|---|
| 2003 | DDD (Eric Evans) | Código com a linguagem do negócio |
| 2005 | Hexagonal (Alistair Cockburn) | Portas (contratos) e adaptadores |
| 2012 | Clean Architecture (Robert C. Martin) | Dependência sempre para dentro |

**DDD em três termos:** *linguagem ubíqua* (todos usam as mesmas palavras), *contexto delimitado* (cada área tem seu modelo; "produto" no catálogo não é "produto" no estoque) e *mapa de contextos* (como as áreas se relacionam).

## Estrutura

```
lib/
  features/catalogo/
    domain/        produto.dart, produto_repository.dart
    data/          produto_api.dart, produto_dao.dart, produto_repository_impl.dart
    presentation/  catalogo_page.dart, catalogo_controller.dart
```

```dart
// domain: sem import de Flutter, Dio ou Floor
class Produto {
  const Produto({required this.id, required this.nome, required this.precoCentavos});
  final int id;
  final String nome;
  final int precoCentavos;
}

abstract interface class ProdutoRepository {
  Future<List<Produto>> porCategoria(String categoria);
}

// data
class ProdutoRepositoryImpl implements ProdutoRepository {
  ProdutoRepositoryImpl(this._api, this._local);
  final ProdutoApi _api;
  final ProdutoLocal _local;

  @override
  Future<List<Produto>> porCategoria(String categoria) async {
    try {
      final produtos = await _api.listar(categoria);
      await _local.salvar(categoria, produtos);
      return produtos;
    } on DioException {
      final salvos = await _local.listar(categoria);
      if (salvos.isEmpty) rethrow;
      return salvos;
    }
  }
}
```

A tela não sabe se o dado veio da rede ou do aparelho.

- Separe o **modelo do banco** (com anotações do Floor) da **entidade**. Se a entidade tem `@entity`, o domínio passou a depender da biblioteca.
- Caso de uso que só repassa a chamada é opcional. Crie quando houver regra.

> **Atenção:** Não fixe versões antigas de `sqflite` e `http` copiadas de tutoriais; em projeto novo, use as atuais.

## O que a arquitetura facilita

A API escolhida saiu do ar no meio do projeto e foi trocada pela Fake Store. Mudaram o endereço, o modelo e a conversão. As **telas quase não mudaram**: esse é o ganho.

**Fluxo:** categorias (grade) → produtos (`FutureBuilder` + lista) → detalhe → favoritar → lista de favoritos (arrastar para remover).

- Resultados e favoritos usam o mesmo `EntryCard`, com `isSaved` mudando o comportamento.
- Mudou a entidade do Floor? Gere de novo: `dart run build_runner build`.
- Cresceu? Separe por **domínio** (loja, usuário), cada um com suas regras e modelos.

> **Atenção:**
> - Mudar a tabela de um app **já publicado** exige aumentar a versão do banco e escrever uma migração. Só gerar o código derruba quem já tem o app.
> - Evite que controladores **herdem** as classes de caso de uso. Prefira **receber** o repositório no construtor: fica mais fácil testar.
> - As categorias fixas dependem do nome exato vindo da API, inclusive o apóstrofo de `men's clothing`. Guarde a chave da API separada do texto mostrado.

## Para revisar

1. Por que a entidade não deve ter anotação do banco?
2. Quem decide entre rede e dado local?
3. Dê um exemplo de contexto delimitado no seu trabalho.

## Para aprofundar

- [Recomendações de arquitetura](https://docs.flutter.dev/app-architecture/recommendations)
- [Offline first](https://docs.flutter.dev/app-architecture/design-patterns/offline-first)

---

← [Arquitetura em camadas](01-camadas.md) · [Índice](../README.md) · [Padrões e UX mobile](03-padroes-e-ux.md) →
