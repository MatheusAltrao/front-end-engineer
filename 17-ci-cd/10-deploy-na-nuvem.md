# Do registro à nuvem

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

> **Erros comuns:**
> - Usar `build-push-action` com `push: true` e **sem `tags`**: não há para onde enviar a imagem.
> - Esquecer de avisar o Render. O *Deploy Hook*, em *Settings* do serviço, resolve.
> - Copiar ações em versões antigas (`checkout@v2`, `login-action@v1`).

O endereço do *hook* é um **segredo**: quem o tem pode publicar. Desligue o *Auto-Deploy* para não publicar duas vezes. No plano gratuito, o serviço "dorme" sem uso e demora na primeira visita.

## Azure e AWS

- **Azure:** Container Apps ou App Service.
- **AWS:** ECS com Fargate.

## Depois do deploy

```bash
curl --fail --retry 10 --retry-delay 5 --retry-all-errors https://meu-app.onrender.com/health
```

Publicar sem conferir não é terminar. Para voltar, publique a imagem do commit anterior: por isso a etiqueta única importa.

## Projeto prático

1. Pegue uma aplicação sua e escreva um Dockerfile em etapas.
2. Monte o pipeline: teste, build e análise de vulnerabilidades da imagem.
3. Publique em um registro, com a tag do commit.
4. Repita em um segundo registro e compare a autenticação.

> **Dica:** Faça um registro funcionar de ponta a ponta antes do segundo.

## Para revisar

1. Por que `push: true` sem `tags` falha?
2. Por que a URL do hook é segredo?
3. Como voltar à versão anterior?

## Para aprofundar

- [Deploy no Amazon ECS](https://docs.github.com/en/actions/how-tos/deploy/deploy-to-third-party-platforms/amazon-elastic-container-service)
- [Docker no Azure App Service](https://docs.github.com/en/actions/how-tos/deploy/deploy-to-third-party-platforms/docker-to-azure-app-service)

---

← [Publicar imagens Docker](09-imagens-docker.md) · [Índice](../README.md) · [Google Play e App Store](../18-publicacao-mobile/01-lojas.md) →
