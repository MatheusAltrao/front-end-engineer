# Publicar imagens Docker

## Em uma frase

O registro guarda as imagens; uma etiqueta única por commit diz exatamente o que está no ar.

| Registro | Bom para |
|---|---|
| Docker Hub | Imagens públicas |
| **GHCR** (GitHub) | Quem já usa o Actions |
| Amazon ECR | Deploy na AWS |
| Azure ACR | Deploy no Azure |
| Artifact Registry | Google Cloud |

> **Mudou:** O Google Container Registry foi encerrado em 2025. O substituto é o **Artifact Registry**.

> **Vale saber:** O Docker Hub limita downloads sem login. No CI, faça login.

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

## ECR e ACR pela linha de comando

```bash
# AWS
aws ecr get-login-password --region us-east-2 |
  docker login --username AWS --password-stdin CONTA.dkr.ecr.us-east-2.amazonaws.com
docker tag meu-app:1.0.0 CONTA.dkr.ecr.us-east-2.amazonaws.com/meu-app:1.0.0
docker push CONTA.dkr.ecr.us-east-2.amazonaws.com/meu-app:1.0.0
aws ecr list-images --repository-name meu-app --region us-east-2

# Azure
az login
az acr login --name meuregistro
docker tag meu-app:1.0.0 meuregistro.azurecr.io/meu-app:1.0.0
docker push meuregistro.azurecr.io/meu-app:1.0.0
```

O caminho é sempre igual: **entrar → etiquetar com o endereço do registro → enviar**. O nome do registro no Azure tem de 5 a 50 letras e números, sem traço.

> **Atenção:**
> - Não confunda: ECR é o **Registry** (guarda); ECS é o **Service** (executa).
> - Não ative o usuário administrador do ACR. Com `az login` basta a permissão `AcrPush`. A senha de administrador é compartilhada e difícil de rastrear.
> - O plano Básico do ACR **é pago**, salvo oferta de conta nova. A gratuidade do ECR também tem limite. Confira os preços.

## Para revisar

1. Por que não publicar com `latest`?
2. O que o OIDC substitui?
3. Qual a vantagem do digest?

## Para aprofundar

- [Docker com GitHub Actions](https://docs.docker.com/build/ci/github-actions/)
- [OIDC em provedores de nuvem](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-cloud-providers)

---

← [Runners próprios](08-runners-proprios.md) · [Índice](../README.md) · [Do registro à nuvem](10-deploy-na-nuvem.md) →
