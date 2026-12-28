# Aula 1 - Fundamentos de Cloud para Frontend

> Fase 2 · Desenvolvimento Frontend em Cloud · Prof. Douglas · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613026&c=16562)

## Em uma frase

Na nuvem você aluga infraestrutura e paga pelo uso; no on-premise você compra e cuida de tudo.

## Comparação

| | On-premise | Cloud |
|---|---|---|
| Custo inicial | Alto | Baixo |
| Custo ao longo do tempo | Mais previsível | Varia com o uso; pode surpreender |
| Escalar | Comprar e instalar peças | Minutos, para cima ou para baixo |
| Controle | Total | Dividido com o provedor |
| Manutenção | Sua equipe | Provedor cuida do hardware |
| Risco | Falha local | Queda ou mudança do provedor |

**Híbrido** combina os dois: aproveita o hardware já pago ou mantém dados sensíveis dentro de casa.

## Responsabilidade compartilhada

O provedor protege a infraestrutura. **Você** protege a configuração. O exemplo da aula: se a porta 3306 do MySQL ficar aberta para a internet, a falha é sua.

## Escalar

- **Vertical:** mais CPU e memória na mesma máquina.
- **Horizontal:** mais cópias da aplicação. Evita parada e combina com containers.

## Nível gratuito

A aula compara AWS, GCP (US$ 300 em créditos) e Azure (US$ 200), e usa os 12 meses gratuitos da AWS.

> **Correção (mudou):** contas AWS criadas a partir de 15/07/2025 recebem **até US$ 200 em créditos**, com plano gratuito de **até 6 meses**. Os 12 meses valem para contas antigas. Confira as [regras atuais](https://aws.amazon.com/free/).

> **Atenção:** o vídeo sugere usar variações do mesmo e-mail (`nome+2025@...`) para renovar o gratuito todo ano. A AWS restringe o benefício a **clientes novos**; quem já teve conta não é elegível.

## Ao criar a conta

1. Ative MFA no usuário root e não o use no dia a dia.
2. Crie um **alerta de orçamento**. O cartão é cobrado se você passar do gratuito.
3. Desligue o que não estiver usando.

## Leitura indicada (não resumida)

- [O que é computação em nuvem (AWS)](https://aws.amazon.com/pt/what-is-cloud-computing/)
- [O que é nuvem híbrida (Google)](https://cloud.google.com/learn/what-is-hybrid-cloud?hl=pt-br)
- [On-premise (TOTVS)](https://www.totvs.com/blog/negocios/on-premise/)

## Para revisar

1. Quem responde por uma porta de banco aberta?
2. Qual a diferença entre escala vertical e horizontal?
3. Quando o modelo híbrido faz sentido?
