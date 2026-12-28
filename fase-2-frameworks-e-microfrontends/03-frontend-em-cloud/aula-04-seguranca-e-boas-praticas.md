# Aula 4 - Melhores Práticas e Segurança em Cloud

> Fase 2 · Desenvolvimento Frontend em Cloud · Prof. Douglas · 5 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613029&c=16562)

Os vídeos usam AWS; o texto cobre Azure.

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

No vídeo, uma política permite ler o bucket e adicionar tags, mas não removê-las, e só para um usuário. Versão equivalente:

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

> **Correção:** o vídeo diz que, com o root vazado, a única saída é excluir a conta. Se você ainda tem acesso, troque a senha, renove o MFA, apague as chaves do root e acione o suporte.

> **Complemento:** a aula configura senha que expira a cada 15 dias. Guias atuais, como o do NIST, **desaconselham** troca periódica sem suspeita de vazamento. Senha longa e MFA valem mais.

## Rede

- **Pública:** só o que precisa ser visto, como CDN e load balancer.
- **Privada:** API e banco.
- Nunca libere `0.0.0.0/0` para 22, 3306 ou 5432.
- Para acessar um banco privado, use VPN ou um *bastion host*.

> **Complemento:** o Session Manager da AWS dá acesso à máquina sem abrir a porta 22.

## Auditoria e recuperação

- **CloudTrail:** quem fez o quê e quando.
- **Backup:** só conta se a **restauração** for testada. Guarde protegido, pois é uma cópia completa.
- **Disaster recovery:** plano para voltar em outra região.

## Monitoramento com CloudWatch

1. **Métricas:** CPU, memória, requisições, latência, erros 4xx e 5xx.
2. **Logs:** pesquisáveis por período e por container.
3. **Alarmes:** avisam por e-mail (SNS) ou acionam escala automática.

Exemplo da aula: reduzir a CPU e a memória do container cortou custo, mas a memória foi de 34% para 66%. As métricas mostram se a economia ainda deixa folga. O alarme criado dispara acima de 250 MB de 512 MB.

> **Complemento:** alarme em 50% gera ruído. Comece perto de 80% por alguns minutos seguidos e ajuste.

## CDN e cache

A CDN responde do ponto mais próximo e protege a origem. O risco é servir versão antiga: em um lançamento com hora marcada, parte do público vê a novidade e parte não. Planeje a invalidação junto do deploy.

> **Correção:** o vídeo diz que o conteúdo é replicado para todos os pontos. No CloudFront, cada ponto guarda a cópia **quando alguém pede**; o primeiro acesso ainda busca na origem. O tráfego da CDN até o usuário também é cobrado.

## Azure

| Necessidade | Serviço |
|---|---|
| Arquivos estáticos | Blob Storage ou Static Web Apps |
| Aplicação dinâmica | App Service (Web App) |
| CDN | Azure Front Door |

> **Correção (mudou):** a aula indica o Azure CDN. A versão clássica será desativada em **30/09/2027** e não aceita novos perfis; use o [Azure Front Door](https://learn.microsoft.com/azure/frontdoor/migration-faq).

## Desafio do módulo (não vale nota)

Publicar uma aplicação em cada nuvem (AWS, GCP e Azure) dentro do nível gratuito, com a origem protegida por CDN. Ao terminar, apague os recursos.

## Leitura indicada (não resumida)

- [Introdução ao Blob Storage](https://learn.microsoft.com/pt-br/azure/storage/blobs/storage-blobs-introduction)
- [Visão geral do App Service](https://learn.microsoft.com/pt-br/azure/app-service/overview)
- [CloudWatch](https://aws.amazon.com/pt/cloudwatch/)

## Para revisar

1. Por que o menor privilégio limita o estrago de um vazamento?
2. O que fica na rede pública e o que fica na privada?
3. Qual a diferença entre CloudTrail e CloudWatch?
