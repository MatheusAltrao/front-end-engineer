# Aula 7 - Estratégias de Deploy e CI/CD

> Fase 2 · React Avançado · Prof. Vinicios Neves · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?c=16562&id=613041) · [Código](https://github.com/viniciosneves/fiap-react-avancado-deploy)

## Em uma frase

Todo deploy de React passa pelo `npm run build`; o resto é onde colocar a pasta `dist` e como automatizar.

## Três caminhos

| Caminho | Bom para |
|---|---|
| Docker + Nginx | Infraestrutura própria ou containers |
| Vercel | Publicar rápido, com prévia por pull request |
| GitHub Actions | Automatizar teste, build e envio para qualquer destino |

### Docker

Compile em uma etapa com Node e copie `dist` para uma imagem Nginx. O exemplo está na [aula 4 de Docker](../02-docker/aula-04-boas-praticas-e-problemas.md).

> **Complemento:** em uma SPA, o Nginx precisa de `try_files $uri /index.html;`. Sem isso, atualizar a página em `/extrato` dá 404.

### Vercel

Importe o repositório e ela publica a cada push. O plano Hobby é para uso **pessoal e não comercial**. No vídeo, só a versão sem back-end é publicada, porque a API roda na máquina local.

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

> **Correção:** o exemplo do texto publica em produção também em **pull requests**, usa Node 14 (sem suporte) e `npm install`. Limite o deploy à `main` e use `npm ci`, que respeita o `package-lock.json`.

> **Complemento:** se a Vercel já está ligada ao repositório, não faça o deploy também pela Action, ou ele acontecerá duas vezes. Para ações de terceiros, fixe a versão pelo hash do commit.

## Desafio do módulo (não vale nota)

Trocar o nome fixo "Joana" pelo usuário logado:

1. Autenticar por REST ou GraphQL e guardar o usuário no estado global.
2. Deslogado: o cabeçalho mostra cadastro e login.
3. Logado: mostra o nome e a opção de sair.

## Leitura indicada (não resumida)

- [GitHub Actions](https://docs.github.com/en/actions) · [Vercel](https://vercel.com/docs)

## Para revisar

1. Qual a diferença entre entrega e deploy contínuos?
2. Por que `npm ci` no pipeline?
3. O que falta no Nginx quando `/extrato` dá 404?
