# Aula 6 - Medindo o Sucesso de um Design System

> Fase 1 · Design System · Prof.ª Rebeca Souza · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596092&c=16369)

## Em uma frase

Sucesso é resolver o problema para o qual o sistema foi criado; defina isso primeiro e só depois escolha a métrica.

## Métricas

| Métrica | Pergunta | Onde medir |
|---|---|---|
| Adoção | Quem usa? | Imports nos repositórios, bibliotecas do Figma |
| Reutilização | Usam pronto ou refazem? | Instâncias x cópias (*detach*) |
| Velocidade | Entrega mais rápido? | Ciclo antes e depois |
| Consistência | Quanto foge do padrão? | Cores e tamanhos soltos no CSS |
| Contribuição | Outros times participam? | PRs e issues externos |
| Satisfação | Ajuda ou atrapalha? | Pesquisa curta e entrevistas |
| Qualidade | Menos bugs de UI? | Tickets de QA |

Comece com duas ou três. **Adoção** vem antes: sem uso, o resto não significa nada.

## Medindo no código

Um jeito simples de acompanhar consistência é contar cores escritas à mão em vez de tokens:

```js
const css = `
.a { color: var(--color-text); }
.b { color: #ff0000; background: var(--color-bg); }
`;
const comToken = css.match(/var\(--color-[\w-]+\)/g)?.length ?? 0;
const soltas = css.match(/#[0-9a-f]{3,8}\b/gi)?.length ?? 0;
console.log(`${Math.round((comToken / (comToken + soltas)) * 100)}% com token`); // 67% com token
```

## Lendo os números

| Sinal | Antes de culpar os times, verifique |
|---|---|
| Adoção baixa | Conhecem o sistema? Está no onboarding? |
| Muitas cópias | Faltam variantes ou flexibilidade? |
| Poucas contribuições | O processo é fechado ou confuso? |
| Documentação sem acesso | Está desatualizada ou espalhada? |
| Bugs de UI subindo | Figma e código divergiram? |

Cruze dados: reutilização alta **com** satisfação baixa pode ser uso por obrigação.

> **Atenção:** comparar "antes e depois" não prova causa. Time, escopo e prazo também mudam. Apresente como indício e registre o ponto de partida **antes** de lançar o sistema.

## Leitura indicada (não resumida)

- [O que aprendi liderando o DS da Hotmart por 5 anos](https://medium.com/@andrerolla/m%C3%A9tricas-de-design-system-o-que-aprendi-liderando-o-ds-da-hotmart-por-5-anos-e9c0fd8b4e1b) (A. Rolla)
- [How to measure the dev side](https://zeroheight.com/help/guides/how-to-measure-the-dev-side-of-a-design-system/) (J. Mahe)
- [Design System Metrics](https://www.uxpin.com/studio/blog/design-system-metrics/) (UXPin)
- [Design System Metrics](https://thedesignsystem.guide/design-system-metrics) (The Design System Guide)

## Para revisar

1. Por que adoção vem antes das outras métricas?
2. O que muitas instâncias desvinculadas (*detach*) indicam?
3. O que registrar antes de lançar o sistema?
