# Segurança, custos e monitoramento

## Em uma frase

A maior parte dos incidentes vem de configuração errada: dê o mínimo de acesso, exija MFA e monitore.

## Ameaças principais

| Ameaça | Causa comum | Defesa |
|---|---|---|
| Vazamento de dados | Chave no repositório, banco exposto | Segredos fora do código, rede privada |
| Sequestro de conta | Senha ou chave vazada | MFA, credencial temporária |
| DDoS | Excesso de requisições | CDN, WAF, limite de requisições |
| API insegura | Porta aberta "só um minuto" | Regras restritas e revisão periódica |

A base é a tríade **confidencialidade, integridade e disponibilidade**, com defesa em camadas.

## IAM

- **Root:** só para criar a conta e tarefas exclusivas dele. MFA sempre.
- **Usuário, grupo, role:** pessoa, conjunto de pessoas e identidade temporária usada por serviços.
- **Menor privilégio:** se a chave que vazou só acessa um bucket, o resto da conta fica protegido.

Exemplo de política: permite ler o bucket e adicionar tags, mas não removê-las, e só para um usuário.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:GetObjectTagging", "s3:PutObjectTagging"],
      "Resource": "arn:aws:s3:::meu-bucket/*"
    }
  ]
}
```

O que não está permitido já é negado. Prefira anexar a política a um grupo ou role em vez de citar o usuário na condição.

> **Atenção:** `PutObjectTagging` substitui o conjunto de tags. Sem a remoção liberada, ainda é possível sobrescrevê-las.

> **Root vazou?** Se você ainda tem acesso, troque a senha, renove o MFA, apague as chaves do root e acione o suporte. Excluir a conta não é a única saída.

> **Vale saber:** Expirar senha a cada poucos dias é prática antiga. Guias atuais, como o do NIST, **desaconselham** troca periódica sem suspeita de vazamento. Senha longa e MFA valem mais.

## Rede

- **Pública:** só o que precisa ser visto, como CDN e load balancer.
- **Privada:** API e banco.
- Nunca libere `0.0.0.0/0` para 22, 3306 ou 5432.
- Para acessar um banco privado, use VPN ou um *bastion host*.

> **Vale saber:** O Session Manager da AWS dá acesso à máquina sem abrir a porta 22.

## Auditoria e recuperação

- **CloudTrail:** quem fez o quê e quando.
- **Backup:** só conta se a **restauração** for testada. Guarde protegido, pois é uma cópia completa.
- **Disaster recovery:** plano para voltar em outra região.

## Monitoramento com CloudWatch

1. **Métricas:** CPU, memória, requisições, latência, erros 4xx e 5xx.
2. **Logs:** pesquisáveis por período e por container.
3. **Alarmes:** avisam por e-mail (SNS) ou acionam escala automática.

Ao reduzir CPU e memória de um container, o custo cai e o uso percentual sobe. As métricas mostram se a economia ainda deixa folga.

> **Vale saber:** Alarme em 50% gera ruído. Comece perto de 80% por alguns minutos seguidos e ajuste.

## CDN e cache

A CDN responde do ponto mais próximo e protege a origem. O risco é servir versão antiga: em um lançamento com hora marcada, parte do público vê a novidade e parte não. Planeje a invalidação junto do deploy.

> **Erro comum:** Achar que o conteúdo é replicado para todos os pontos. No CloudFront, cada ponto guarda a cópia **quando alguém pede**; o primeiro acesso ainda busca na origem. O tráfego da CDN até o usuário também é cobrado.

## Azure

| Necessidade | Serviço |
|---|---|
| Arquivos estáticos | Blob Storage ou Static Web Apps |
| Aplicação dinâmica | App Service (Web App) |
| CDN | Azure Front Door |

> **Mudou:** O Azure CDN clássico será desativado em **30/09/2027** e não aceita novos perfis; use o [Azure Front Door](https://learn.microsoft.com/azure/frontdoor/migration-faq).

## Projeto prático

Publique o mesmo site estático em dois provedores, com a origem privada atrás da CDN. Compare passos, custo estimado e tempo de invalidação do cache. Ao terminar, apague os recursos.

## Para revisar

1. Por que o menor privilégio limita o estrago de um vazamento?
2. O que fica na rede pública e o que fica na privada?
3. Qual a diferença entre CloudTrail e CloudWatch?

## Para aprofundar

- [Gestão de segredos na nuvem](https://cheatsheetseries.owasp.org/cheatsheets/Cloud_Secrets_Management_Cheat_Sheet.html)
- [Boas práticas do IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Introdução ao Blob Storage](https://learn.microsoft.com/pt-br/azure/storage/blobs/storage-blobs-introduction)
- [Visão geral do App Service](https://learn.microsoft.com/pt-br/azure/app-service/overview)
- [CloudWatch](https://aws.amazon.com/pt/cloudwatch/)

---

← [React e Next.js na cloud](03-react-e-nextjs.md) · [Índice](../README.md) · [Integração e entrega contínuas](../17-ci-cd/01-introducao.md) →
