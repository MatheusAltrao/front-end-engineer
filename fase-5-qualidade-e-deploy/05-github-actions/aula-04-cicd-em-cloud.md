# Aula 4 - CI/CD em Cloud

> Fase 5 · GitHub Actions · Prof. Gustavo Scarpim · 2 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=682344&c=17780)

## Em uma frase

Teste, construa uma imagem, guarde no registro e mande a nuvem usar **aquela** imagem.

## Render com deploy hook

Duas formas:

| Forma | Quem constrói |
|---|---|
| Repositório ligado ao Render | O Render, a cada envio |
| Imagem do registro + *deploy hook* | O GitHub Actions |

```yaml
name: Publicar
on:
  push:
    branches: [main]
permissions:
  contents: read
  packages: write
jobs:
  testar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with: { node-version: 24, cache: npm }
      - run: npm ci
      - run: npm test

  publicar:
    needs: testar
    runs-on: ubuntu-latest
    env:
      IMAGEM: ghcr.io/minha-conta/meu-app
    steps:
      - uses: actions/checkout@v6
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ env.IMAGEM }}:${{ github.sha }}
      - name: Avisar o Render
        run: |
          curl --fail --silent --show-error -X POST --get "$HOOK" \
            --data-urlencode "imgURL=$IMAGEM:$GITHUB_SHA"
        env:
          HOOK: ${{ secrets.RENDER_DEPLOY_HOOK }}
```

> **Correções no exemplo do texto:**
> - `build-push-action` com `push: true` e **sem `tags`** não tem para onde enviar a imagem.
> - Falta avisar o Render. O vídeo resolve com o *Deploy Hook*, em *Settings* do serviço.
> - As ações estão em versões antigas (`checkout@v2`, `login-action@v1`).

O endereço do *hook* é um **segredo**: quem o tem pode publicar. Desligue o *Auto-Deploy* para não publicar duas vezes. No plano gratuito, o serviço "dorme" sem uso e demora na primeira visita.

## Azure e AWS

- **Azure:** Container Apps ou App Service. O texto cita o programa Visual Studio Dev Essentials; os benefícios mudam.
- **AWS:** ECS com Fargate. O texto menciona um laboratório que a coordenação do curso pode abrir.

## Depois do deploy

```bash
curl --fail --retry 10 --retry-delay 5 --retry-all-errors https://meu-app.onrender.com/health
```

Publicar sem conferir não é terminar. Para voltar, publique a imagem do commit anterior: por isso a etiqueta única importa.

## Desafio do módulo (não vale nota)

1. Criar o repositório e uma aplicação simples.
2. Escrever o Dockerfile.
3. Automatizar build e testes.
4. Publicar a imagem no Docker Hub, no ECR e no ACR.

> **Dica:** faça um registro funcionar de ponta a ponta antes do segundo.

## Para revisar

1. O que faltava no exemplo da aula?
2. Por que a URL do hook é segredo?
3. Como voltar à versão anterior?
