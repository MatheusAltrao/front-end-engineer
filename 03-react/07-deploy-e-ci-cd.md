# Deploy e CI/CD com React

## Em uma frase

Todo deploy de React passa pelo `npm run build`; o resto é onde colocar a pasta `dist` e como automatizar.

## Três caminhos

| Caminho | Bom para |
|---|---|
| Docker + Nginx | Infraestrutura própria ou containers |
| Vercel | Publicar rápido, com prévia por pull request |
| GitHub Actions | Automatizar teste, build e envio para qualquer destino |

### Docker

Compile em uma etapa com Node e copie `dist` para uma imagem Nginx. O exemplo está na [Boas práticas](../15-docker/04-boas-praticas.md).

> **Vale saber:** Em uma SPA, o Nginx precisa de `try_files $uri /index.html;`. Sem isso, atualizar a página em `/extrato` dá 404.

### Vercel

Importe o repositório e ela publica a cada push. O plano Hobby é para uso **pessoal e não comercial**. Lembre que a API também precisa estar publicada: `localhost` não existe para quem acessa o site.

### CI/CD

- **CI:** cada push é compilado e testado.
- **Entrega contínua:** o código fica sempre pronto para publicar.
- **Deploy contínuo:** publica sozinho quando tudo passa.

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
jobs:
  verificar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build
```

> **Erro comum:** Publicar em produção também em **pull requests** e usar `npm install`. Limite o deploy à `main` e use `npm ci`, que respeita o `package-lock.json`.

> **Vale saber:** Se a Vercel já está ligada ao repositório, não faça o deploy também pela Action, ou ele acontecerá duas vezes. Para ações de terceiros, fixe a versão pelo hash do commit.

## Projeto prático

Adicione login ao app desta trilha:

1. Autentique por REST ou GraphQL e guarde só o necessário no estado global.
2. Proteja uma rota e volte para ela depois do login.
3. Trate sessão expirada: avise, limpe o estado e peça login de novo.

## Para revisar

1. Qual a diferença entre entrega e deploy contínuos?
2. Por que `npm ci` no pipeline?
3. O que falta no Nginx quando `/extrato` dá 404?

## Para aprofundar

- [Build e teste de Node.js](https://docs.github.com/en/actions/tutorials/build-and-test-code/nodejs)
- [Caminhos de uma SPA no Vite](https://vite.dev/guide/static-deploy)
- [GitHub Actions](https://docs.github.com/en/actions) · [Vercel](https://vercel.com/docs)

---

← [Consumindo GraphQL](06-graphql.md) · [Índice](../README.md) · [Next.js: o que ele resolve](../04-nextjs/01-introducao.md) →
