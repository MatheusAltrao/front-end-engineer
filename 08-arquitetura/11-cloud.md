# Arquitetura com cloud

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
> - *Launch Configuration* foi substituída por **Launch Template**.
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

> **Atenção:** O Azure Load Balancer não é a escolha para tráfego web global. O serviço é o **Azure Front Door**.

## CI/CD

1. Instalar, lint, tipos, testes.
2. Gerar **um** pacote e usar o mesmo em todos os ambientes.
3. Publicar em homologação e testar.
4. Produção, com aprovação ou liberação gradual.
5. Monitorar e poder voltar atrás.

Veja um exemplo completo em [Deploy e CI/CD com React](../03-react/07-deploy-e-ci-cd.md).

**GitOps:** o Git descreve o estado desejado e uma ferramenta aplica. Infraestrutura como código evita configuração manual esquecida.

## Para revisar

1. Por que a sessão não pode ficar na memória do servidor?
2. O que muda entre PaaS e FaaS?
3. Por que não gerar um build por ambiente?

## Para aprofundar

- [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/)
- [The Twelve-Factor App](https://12factor.net/pt_br/)

---

← [Performance na web](10-performance.md) · [Índice](../README.md) · [GraphQL no servidor](12-graphql.md) →
