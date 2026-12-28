# Aula 3 - Monitoramento e Performance Pós-Deploy

> Fase 5 · Deploy de Aplicações Front-end e Mobile · Prof. Matheus Maranho · 2 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=682334&c=17780)

## Em uma frase

Publicar é o começo: acompanhe falhas e travamentos por versão e aparelho.

## Android vitals

No Play Console, em *Monitorar e aprimorar*:

| Métrica | Significa |
|---|---|
| Falha (*crash*) | O app fechou sozinho |
| **ANR** | O app não respondeu ao toque por cerca de 5 segundos |
| Quadros lentos | Tela travando |
| Tempo de abertura | Demora até poder usar |

Acima de **1,09%** de usuários diários com falha percebida ou **0,47%** com ANR percebido, o Google pode reduzir a visibilidade do app na loja.

> **Atenção:** app novo ou com poucos usuários pode não mostrar dados. Isso não quer dizer que não há falhas: use também Sentry ou Crashlytics.

## Causas de ANR

- Trabalho pesado na thread principal.
- Leitura de disco ou espera de rede nela.
- Travamento entre threads.

Em React Native, JavaScript pesado congela a interface mesmo sem gerar ANR.

## Alertas

*Configurações → Notificações por e-mail*: ative qualidade técnica e status da publicação.

## Rotina depois de publicar

1. **Lançamento gradual:** 5% → 20% → 50% → 100%.
2. Compare a taxa de falhas com a versão anterior.
3. Se piorar, **interrompa** o lançamento.
4. Corrija por OTA ou nova versão.

As lojas não permitem voltar à versão antiga: é preciso enviar outra com número maior.

> **Complemento:** para site, meça **LCP, INP e CLS** de pessoas reais (CrUX ou `web-vitals`) e tenha retorno imediato à versão anterior, como o *Instant Rollback* da Vercel.

## Leitura indicada (não resumida)

- [Android vitals](https://developer.android.com/topic/performance/vitals?hl=pt-br)
- [Diagnosticar e corrigir ANRs](https://developer.android.com/topic/performance/anrs/diagnose-and-fix-anrs?hl=pt-br)

## Para revisar

1. Qual a diferença entre crash e ANR?
2. Por que lançar aos poucos?
3. Por que não dá para simplesmente voltar a versão na loja?
