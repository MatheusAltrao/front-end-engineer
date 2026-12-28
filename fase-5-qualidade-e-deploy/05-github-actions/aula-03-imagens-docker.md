# Aula 3 - Repositório de Imagens Docker

> Fase 5 · GitHub Actions · Prof. Gustavo Scarpim · 4 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=682343&c=17780)

## Em uma frase

O registro guarda as imagens; uma etiqueta única por commit diz exatamente o que está no ar.

*Parte final das transcrições não consultada.*

| Registro | Bom para |
|---|---|
| Docker Hub | Imagens públicas |
| **GHCR** (GitHub) | Quem já usa o Actions |
| Amazon ECR | Deploy na AWS |
| Azure ACR | Deploy no Azure |
| Artifact Registry | Google Cloud |

> **Atualização:** o Google Container Registry, citado no texto, foi encerrado em 2025. O substituto é o **Artifact Registry**.

> **Complemento:** o Docker Hub limita downloads sem login. No CI, faça login.

## Etiquetas

- `latest` não significa "a mais nova", é só o nome padrão. Não use em produção.
- Use o commit (`sha-3f9c2ab`) e a versão (`1.5.0`).
- O *digest* (`@sha256:...`) nunca muda: é a referência mais segura.

```bash
docker build -t usuario/meu-app:1.0.0 .
docker login
docker push usuario/meu-app:1.0.0
```

## No Actions

```yaml
name: Imagem
on:
  push:
    branches: [main]
permissions:
  contents: read
  packages: write
jobs:
  publicar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}
          tags: |
            type=sha
            type=raw,value=latest
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

No GHCR não é preciso criar segredo. No **Docker Hub**, use um *access token*, não a senha.

## AWS sem chave guardada

```yaml
name: ECR
on:
  push:
    branches: [main]
permissions:
  contents: read
  id-token: write
jobs:
  publicar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: aws-actions/configure-aws-credentials@v5
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: us-east-1
      - id: ecr
        uses: aws-actions/amazon-ecr-login@v2
      - run: |
          docker build -t "$REGISTRO/meu-app:$GITHUB_SHA" .
          docker push "$REGISTRO/meu-app:$GITHUB_SHA"
        env:
          REGISTRO: ${{ steps.ecr.outputs.registry }}
```

No Azure, `az acr login --name meuregistro` e depois `docker push`.

## Cuidados

- Regra de limpeza para imagens antigas: elas custam.
- Verificação de falhas (Trivy, Docker Scout, ECR).
- Conta de nuvem pede cartão: crie **alerta de orçamento** primeiro e apague o que não usa.
- Nada de segredo na imagem: as camadas podem ser lidas.

## Para revisar

1. Por que não publicar com `latest`?
2. O que o OIDC substitui?
3. Qual a vantagem do digest?
