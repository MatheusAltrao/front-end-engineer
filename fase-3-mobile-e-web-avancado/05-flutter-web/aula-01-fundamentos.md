# Aula 1 - Fundamentos do Desenvolvimento Web com Flutter

> Fase 3 · Aplicações Web com Flutter · Prof. Filipe · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622428&c=16751) · [Código](https://github.com/fiap-pos-flutter/desenvolvimento-aplicacoes-web-flutter)

> Os exemplos de Flutter desta disciplina não foram executados.

## Em uma frase

O mesmo código roda no navegador, mas o Flutter **desenha** a tela em vez de criar HTML comum.

```bash
flutter create galeria_web
cd galeria_web
flutter run -d chrome
```

## Quando faz sentido

| Bom | Ruim |
|---|---|
| Painel e ferramenta com login | Blog, loja, página de conteúdo |
| Versão web de um app Flutter | Site que depende de busca no Google |
| Telas muito interativas | Primeiro acesso precisa ser muito leve |

> **Complemento:** como o conteúdo é desenhado em um *canvas*, SEO é fraco e o pacote inicial é maior. Para site público, prefira HTML (Next.js, por exemplo).

## Imagem da internet

```dart
Image.network(
  url,
  fit: BoxFit.cover,
  loadingBuilder: (_, child, p) => p == null ? child : const Center(child: CircularProgressIndicator()),
  errorBuilder: (_, __, ___) => const Icon(Icons.broken_image),
)
```

> **Atenção:** na web, a imagem de outro site só carrega se ele liberar **CORS**. No celular isso não acontece. O texto não avisa, e é uma causa comum de imagem quebrada.

## Diferenças para o celular

- Mouse e teclado: estados de foco e *hover*, atalhos.
- Janela muda de tamanho a qualquer momento.
- Endereço, botão voltar e recarregar precisam funcionar.
- `dart:io` não existe no navegador. Confira no pub.dev se o plugin aceita web.
- Acessibilidade depende de `Semantics`: teste com leitor de tela.

> **Correção:** `flutter config --enable-web` não é mais necessário: web vem habilitada.

## Para revisar

1. Por que Flutter não é ideal para um blog?
2. Por que uma imagem abre no celular e não no navegador?
3. O que `dart:io` tem a ver com a web?
