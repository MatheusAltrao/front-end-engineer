# Aula 5 - Arquitetura Web com Cloud

> Fase 4 · Arquiteturas Avançadas e Clean Architecture para Web · Prof. Matheus Pérez · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=647988&c=17474)

## Em uma frase

Distribua a carga entre cópias descartáveis e publique sempre pelo mesmo pipeline.

## Modelos de serviço

| Modelo | Você cuida de | Exemplo |
|---|---|---|
| IaaS | Sistema e aplicação | EC2 |
| PaaS | Só a aplicação | Elastic Beanstalk, Vercel |
| FaaS | Só a função | Lambda |
| SaaS | Nada; só usa | Gmail |

## Peças

- **Balanceador de carga:** divide o tráfego (rodízio, menos conexões) e tira do ar quem falha na verificação de saúde.
- **Escala automática:** cria e remove cópias por métrica. Exige aplicação **sem estado local**: sessão e arquivos ficam fora.
- **Serverless:** paga por uso. Atenção à partida a frio e ao limite de conexões do banco.
- **Banco gerenciado:** relacional (RDS) como padrão; chave-valor (DynamoDB) quando o padrão de acesso é conhecido.
- **CDN** e **fila** para aliviar a origem.

> **Atualizações:**
> - *Launch Configuration*, citada no texto, foi substituída por **Launch Template**.
> - O exemplo de DynamoDB usa `aws-sdk` v2, que chegou ao fim do suporte. Use a v3:

```js
import { DynamoDBClient } from '@aws-sdk/client-dynamodb'
import { DynamoDBDocumentClient, GetCommand } from '@aws-sdk/lib-dynamodb'

const db = DynamoDBDocumentClient.from(new DynamoDBClient({}))

export async function buscarUsuario(userId) {
  const { Item } = await db.send(new GetCommand({ TableName: 'Users', Key: { userId } }))
  return Item ?? null
}
```

> **Correção:** o texto indica o Azure Load Balancer para distribuição global em nuvem híbrida. Para tráfego web global, o serviço é o **Azure Front Door**.

## CI/CD

1. Instalar, lint, tipos, testes.
2. Gerar **um** pacote e usar o mesmo em todos os ambientes.
3. Publicar em homologação e testar.
4. Produção, com aprovação ou liberação gradual.
5. Monitorar e poder voltar atrás.

Veja um exemplo completo em [React, aula 7](../../fase-2-frameworks-e-microfrontends/04-react-avancado/aula-07-deploy-e-ci-cd.md).

**GitOps:** o Git descreve o estado desejado e uma ferramenta aplica. Infraestrutura como código evita configuração manual esquecida.

## Para revisar

1. Por que a sessão não pode ficar na memória do servidor?
2. O que muda entre PaaS e FaaS?
3. Por que não gerar um build por ambiente?
