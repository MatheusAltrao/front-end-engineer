# Aula 3 - Aplicações em Cloud com React e Next.js

> Fase 2 · Desenvolvimento Frontend em Cloud · Prof. Douglas · 5 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613028&c=16562) · Código: [ECS](https://github.com/dougls/deploy-ecs), [Amplify](https://github.com/dougls/deploy-amplify-fiap), [Beanstalk](https://github.com/dougls/deploy-beanstalk-fiap)

Os vídeos usam AWS; o texto cobre GCP.

## Em uma frase

Quanto mais o serviço faz por você, menos controle você tem; comece pelo mais simples que atende.

## Qual serviço usar

| Serviço | Você entrega | Bom para |
|---|---|---|
| **Amplify** | Repositório Git | Subir rápido, com HTTPS e deploy por branch |
| **ECS + Fargate** | Imagem Docker | Containers sem cuidar de servidor |
| **Elastic Beanstalk** | Código ou container | Servidor gerenciado, com ajustes finos |
| **Cloud Run** (GCP) | Imagem Docker | Containers que escalam até zero |

## ECS

| Peça | O que é |
|---|---|
| Cluster | Agrupa os serviços |
| Task definition | A receita: imagem, CPU, memória, porta, logs |
| Service | Mantém N cópias rodando e troca versões |
| Task avulsa | Roda e termina: scripts e rotinas |

- **Fargate:** sem servidor para administrar. **EC2:** você administra. **Anywhere:** roda em máquinas suas.
- **Spot:** usa capacidade ociosa e custa menos, mas pode ser interrompido. Bom para homologação.
- O disco do container é temporário: 20 GB por padrão, até 200 GB.
- Ative o **rollback automático** quando a nova versão não ficar saudável.
- Use tags e prefixos (`tsk-`, `svc-`) para achar custos e erros.
- Em produção, coloque um **load balancer** na frente e pelo menos duas cópias.

## Amplify

Conectar GitHub, escolher a branch e publicar levou menos de 2 minutos no vídeo. Ele detecta o framework e cobra por minuto de build, armazenamento e tráfego.

## Elastic Beanstalk

Cria a EC2, o proxy e o monitoramento por você. O serviço não tem custo próprio: você paga os recursos criados. No vídeo, o primeiro deploy falha porque faltava a **role da instância** (*instance profile*); crie-a antes.

> **Complemento:** para um React já compilado em arquivos estáticos, Beanstalk e ECS são exagero. Use [S3 + CloudFront](aula-02-deploy-estatico-na-aws.md) ou Amplify.

## Cloud Run

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production HOSTNAME=0.0.0.0 PORT=8080
COPY --from=build /app/.next/standalone ./
COPY --from=build /app/.next/static ./.next/static
COPY --from=build /app/public ./public
USER node
CMD ["node", "server.js"]
```

Este exemplo é para Next.js e exige `output: 'standalone'` no `next.config`.

```bash
gcloud auth login
gcloud config set project MEU_PROJETO
gcloud services enable run.googleapis.com artifactregistry.googleapis.com
gcloud artifacts repositories create web --repository-format=docker --location=southamerica-east1
gcloud auth configure-docker southamerica-east1-docker.pkg.dev

IMG=southamerica-east1-docker.pkg.dev/MEU_PROJETO/web/app:1.0
docker build --platform linux/amd64 -t $IMG . && docker push $IMG
gcloud run deploy app --image $IMG --region southamerica-east1 --allow-unauthenticated
```

`--allow-unauthenticated` deixa o serviço **público**; use só em sites abertos. O container precisa ouvir na porta da variável `PORT`.

> **Correção:** o texto usa Node 14 e `create-react-app`, ambos descontinuados. Use uma versão LTS e Vite ou Next.js. "Stackdriver", citado no estudo de caso, hoje é Cloud Monitoring e Cloud Logging.

## CloudFront x Cloud CDN

Os dois fazem cache global. O CloudFront permite mais personalização (Lambda@Edge); o Cloud CDN é mais simples e integrado ao GCP. Escolha pela nuvem que você já usa.

## Para revisar

1. Qual a diferença entre service e task avulsa no ECS?
2. Por que não usar Spot no caminho crítico de produção?
3. Que serviço você usaria para um SPA estático? E para Next.js com SSR?
