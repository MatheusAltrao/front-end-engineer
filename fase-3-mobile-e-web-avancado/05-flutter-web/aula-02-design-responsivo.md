# Aula 2 - Design Responsivo e Layouts para Web

> Fase 3 · Aplicações Web com Flutter · Prof. Filipe · 2 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622429&c=16751) · [Código](https://github.com/fiap-pos-flutter/desenvolvimento-aplicacoes-web-flutter)

## Em uma frase

Decida o layout pelo **espaço disponível**, não pelo tipo de aparelho.

```dart
class PaginaGaleria extends StatelessWidget {
  const PaginaGaleria({super.key, required this.urls});

  final List<String> urls;

  @override
  Widget build(BuildContext context) => LayoutBuilder(
        builder: (context, c) => GridView.builder(
          padding: EdgeInsets.symmetric(horizontal: c.maxWidth > 1200 ? (c.maxWidth - 1200) / 2 : 16),
          gridDelegate: const SliverGridDelegateWithMaxCrossAxisExtent(
            maxCrossAxisExtent: 320,
            crossAxisSpacing: 16,
            mainAxisSpacing: 16,
          ),
          itemCount: urls.length,
          itemBuilder: (_, i) => Image.network(urls[i], fit: BoxFit.cover),
        ),
      );
}
```

A grade ajusta as colunas sozinha: não precisa de uma condição para cada tamanho.

| Recurso | Uso |
|---|---|
| `LayoutBuilder` | Espaço que **este widget** recebeu |
| `MediaQuery.sizeOf(context)` | Tamanho da janela |
| `Expanded` | Ocupa todo o espaço que sobra |
| `Flexible` | Ocupa até o espaço que sobra |
| `Wrap` | Quebra linha quando não cabe |
| `AspectRatio` | Mantém a proporção |

> **Complemento:** `MediaQuery.sizeOf` reconstrói só quando o tamanho muda; `MediaQuery.of(context).size`, do texto, reage a qualquer mudança, como o teclado abrir.

## Boas práticas

- Limite a largura do texto em telas grandes.
- Pontos de quebra comuns: 600 e 840. Centralize em constantes.
- Navegação: barra inferior no celular, `NavigationRail` no tablet e no desktop.
- Teste arrastando a janela e com a fonte do sistema aumentada.

## Desafio da aula

Galeria que muda o número de colunas com a largura. O exemplo acima resolve sem `if`.

## Leitura indicada (não resumida)

- [Layout adaptativo no Flutter](https://docs.flutter.dev/ui/adaptive-responsive)

## Para revisar

1. Quando `LayoutBuilder` é melhor que `MediaQuery`?
2. Qual a diferença entre `Expanded` e `Flexible`?
3. Por que limitar a largura do texto?
