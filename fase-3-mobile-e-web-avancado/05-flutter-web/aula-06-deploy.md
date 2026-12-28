# Aula 6 - Deploy e Melhores Práticas

> Fase 3 · Aplicações Web com Flutter · Prof. Filipe · 1 vídeo
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622433&c=16751) · [Código](https://github.com/fiap-pos-flutter/desenvolvimento-aplicacoes-web-flutter)

## Em uma frase

`flutter build web` gera arquivos estáticos: qualquer hospedagem com HTTPS serve.

```bash
flutter build web --release
npm install -g firebase-tools
firebase login
firebase init hosting     # pasta pública: build/web · SPA: sim
firebase deploy --only hosting
```

> **Atenção:** no `firebase init`, **não** deixe substituir o `index.html` gerado. E responda "sim" para SPA, ou recarregar uma página interna dá 404.

| Ajuste | Para quê |
|---|---|
| `--wasm` | WebAssembly: pode ser mais rápido; exige pacotes compatíveis |
| `--base-href /app/` | Publicar em uma subpasta, como no GitHub Pages |
| `usePathUrlStrategy()` | Tira o `#` do endereço |

> **Correção:** `build web` já é `release` por padrão. O texto apresenta a opção como otimização extra.

## Desempenho

- Carregue partes grandes depois, com `import ... deferred as`.
- Comprima as imagens e reduza fontes.
- Mostre algo em `web/index.html` enquanto o Flutter carrega.
- Cache curto para `index.html` e arquivos de entrada, ou o usuário fica na versão antiga.

## Segurança

- HTTPS e regras do Firebase.
- Valide no servidor. O Flutter não interpreta texto como HTML, o que reduz XSS, mas cuidado ao usar `HtmlElementView` com conteúdo de terceiros.
- O que está no pacote é público.

> **Correção:** o texto sugere Crashlytics para monitorar. O suporte dele à web não acompanha o de celular; confira antes. **Sentry** é a opção direta.

## Desafio do módulo (não vale nota)

Blog com Flutter Web: login por e-mail, criar, ver, editar e excluir posts, só o autor altera os seus, tema claro e escuro. Lembre de garantir a regra "só o autor" **no Firestore**, não apenas escondendo o botão.

## Leitura indicada (não resumida)

- [Firebase Hosting](https://firebase.google.com/docs/hosting) · [Publicar Flutter Web](https://docs.flutter.dev/deployment/web)

## Para revisar

1. Por que recarregar uma rota interna dá 404?
2. Quando usar `--base-href`?
3. Que arquivo não deve ter cache longo?
