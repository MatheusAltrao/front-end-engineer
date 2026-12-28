# Aula 2 - Deploy de Aplicações Estáticas com AWS

> Fase 2 · Desenvolvimento Frontend em Cloud · Prof. Douglas · 5 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613027&c=16562) · [Código S3 + CloudFront](https://github.com/dougls/deploy-fiap) · [Código ECR/ECS](https://github.com/dougls/deploy-ecs)

## Em uma frase

Para site estático, S3 privado com CloudFront na frente é mais barato, seguro e simples que manter um servidor.

## EC2 x S3 + CloudFront

| | EC2 + Nginx | S3 + CloudFront |
|---|---|---|
| Você cuida de | Sistema, Nginx, portas, disco | Só dos arquivos |
| Custo na aula | ~US$ 7,80/mês (t3.micro) | Centavos, conforme o uso |
| HTTPS | Você configura | Incluído na URL do CloudFront |
| Use quando | Precisa de servidor próprio | Site ou SPA já compilado |

Se usar EC2: libere SSH (22) só para o seu IP, guarde a chave `.pem` (não dá para baixar de novo) e rode `systemctl enable nginx` para ele voltar após reiniciar.

> **Correção (mudou):** o vídeo diz que Elastic IP em uso é gratuito. Desde fevereiro de 2024, **todo IPv4 público** custa US$ 0,005 por hora, em uso ou não: cerca de US$ 3,60 por mês.

## Passo a passo

1. Crie o bucket e envie os arquivos.
2. Mantenha o bucket **privado**. A aula primeiro o abre para mostrar o risco e depois fecha.
3. Crie a distribuição do CloudFront com o S3 como origem.
4. Autorize só essa distribuição na política do bucket (*Origin Access Control*).
5. Redirecione HTTP para HTTPS e permita só `GET` e `HEAD`.
6. Defina `index.html` como objeto raiz.

> **Complemento:** em uma SPA, abrir `/perfil` direto dá erro, pois esse arquivo não existe. Configure os erros 403 e 404 para responder `/index.html` com status 200.

## Deploy automático

```yaml
name: Deploy
on:
  push:
    branches: [main]
permissions:
  id-token: write
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with: { node-version: 22, cache: npm }
      - run: npm ci && npm run build
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: us-east-1
      - run: aws s3 sync dist "s3://${{ secrets.BUCKET_NAME }}" --delete
      - run: aws cloudfront create-invalidation --distribution-id "${{ secrets.CDN_ID }}" --paths "/*"
```

O último passo é a lição do vídeo: sem **invalidar o cache**, o site antigo continua aparecendo. Para enviar só o necessário, sincronize a pasta do build em vez de listar exclusões.

> **Complemento de segurança:**
> - A aula usa chaves de acesso fixas nos segredos do GitHub. O exemplo acima usa uma **role via OIDC**, com credencial temporária.
> - A aula libera `CloudFrontFullAccess` e `ECRFullAccess`. Para este fluxo basta `cloudfront:CreateInvalidation`, além de listar, gravar e apagar **naquele** bucket.

> **Complemento:** arquivos com hash no nome podem ter cache longo; o `index.html` deve ter cache curto. Assim quase não é preciso invalidar.

## Imagens no ECR

O ECR é o "Docker Hub" da AWS. Fluxo: login, `build`, `tag` com o endereço do repositório, `push`.

- Ative a verificação de vulnerabilidades no envio.
- Ative tags imutáveis, para uma versão nunca ser sobrescrita.
- A imagem da aula cresceu de 45 MB para 144 MB com a aplicação.

## Termos

- **Região:** área geográfica. São Paulo tem menor latência aqui, mas costuma custar mais que a Virgínia.
- **Zona de disponibilidade:** data centers isolados dentro da região. Use mais de uma para tolerar falhas.
- **Ponto de presença (edge):** servidor da CDN perto do usuário.

## Leitura indicada (não resumida)

- [Site estático no S3](https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html)
- [Primeiros passos com CloudFront](https://aws.amazon.com/pt/cloudfront/getting-started/)
- [O que é uma CDN](https://aws.amazon.com/pt/what-is/cdn/)

## Para revisar

1. Por que manter o bucket privado se o site é público?
2. O que acontece se você não invalidar o cache?
3. Que permissões mínimas o deploy precisa?
