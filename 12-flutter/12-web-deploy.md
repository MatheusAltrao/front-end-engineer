# Deploy na web

## Em uma frase

`flutter build web` gera arquivos estáticos: qualquer hospedagem com HTTPS serve.

```bash
flutter build web --release
npm install -g firebase-tools
firebase login
firebase init hosting     # pasta pública: build/web · SPA: sim
firebase deploy --only hosting
```

> **Atenção:** No `firebase init`, **não** deixe substituir o `index.html` gerado. E responda "sim" para SPA, ou recarregar uma página interna dá 404.

| Ajuste | Para quê |
|---|---|
| `--wasm` | WebAssembly: pode ser mais rápido; exige pacotes compatíveis |
| `--base-href /app/` | Publicar em uma subpasta, como no GitHub Pages |
| `usePathUrlStrategy()` | Tira o `#` do endereço |

> **Vale saber:** `build web` já é `release` por padrão.

## Desempenho

- Carregue partes grandes depois, com `import ... deferred as`.
- Comprima as imagens e reduza fontes.
- Mostre algo em `web/index.html` enquanto o Flutter carrega.
- Cache curto para `index.html` e arquivos de entrada, ou o usuário fica na versão antiga.

## Segurança

- HTTPS e regras do Firebase.
- Valide no servidor. O Flutter não interpreta texto como HTML, o que reduz XSS, mas cuidado ao usar `HtmlElementView` com conteúdo de terceiros.
- O que está no pacote é público.

> **Atenção:** O suporte do Crashlytics à web não acompanha o de celular; confira antes. **Sentry** é a opção direta.

## Projeto prático

Livro de receitas em Flutter Web: login, criar e editar receitas, busca por ingrediente, dois idiomas e tema claro e escuro. Só o autor altera as suas, e essa regra fica **no Firestore**, não apenas em esconder o botão.

## Para revisar

1. Por que recarregar uma rota interna dá 404?
2. Quando usar `--base-href`?
3. Que arquivo não deve ter cache longo?

## Para aprofundar

- [Performance na web](https://docs.flutter.dev/perf/web-performance)
- [WebAssembly no Flutter](https://docs.flutter.dev/platform-integration/web/wasm)
- [Firebase Hosting](https://firebase.google.com/docs/hosting) · [Publicar Flutter Web](https://docs.flutter.dev/deployment/web)

---

← [Testes](11-web-testes.md) · [Índice](../README.md) · [Arquitetura em camadas](../13-arquitetura-mobile/01-camadas.md) →
