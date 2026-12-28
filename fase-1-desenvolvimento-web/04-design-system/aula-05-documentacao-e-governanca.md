# Aula 5 - Documentação e Governança

> Fase 1 · Design System · Prof.ª Rebeca Souza · 3 vídeos (5:40, 7:41 e 8:01)
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596091&c=16369)

## Em uma frase

"Governança é o motor e a documentação é o mapa": uma decide como o sistema muda, a outra faz com que todos saibam usá-lo.

A professora abre com um caso comum: sistema feito com capricho e abandonado seis meses depois.

## Governança: o que precisa estar definido

1. **Papéis:** quem mantém, quem propõe, quem aprova.
2. **Contribuição:** onde propor, critérios, prazo de resposta.
3. **Critérios de entrada:** o que vira componente.
4. **Ritmo:** releases, SemVer, aviso de depreciação.

### Isso entra no sistema?

- Resolve necessidade de mais de um produto ou time?
- Uma variação do que já existe não basta?
- Atende ao mínimo de acessibilidade?
- Tem documentação e exemplo?

Se a primeira resposta for "não", o componente fica no produto. Um estágio **experimental** permite testar antes de prometer estabilidade.

> **Equilíbrio:** controle demais empurra os times para soluções paralelas; controle de menos cria cinco botões parecidos.

## Documentação de um componente

```md
# Botão
Para que serve e quando NÃO usar
## Exemplos      (todos os estados, com código)
## Propriedades  (nome, tipo, padrão)
## Acessibilidade (teclado, ARIA, contraste)
## Erros comuns
## Histórico     (versões e depreciações)
```

Além das páginas de componente: princípios, tokens com o **porquê** dos valores, glossário, changelog e guia de contribuição.

Cada público busca algo: designer quer regras visuais, dev quer código e props, PM quer entender o ganho.

## Manter viva

- Dono definido, fixo ou em rodízio.
- Atualização no **mesmo PR** do componente.
- Registro de decisões com contexto e alternativas (como um ADR).
- Canal de dúvidas; pergunta repetida é falha da documentação.

## Leitura indicada (não resumida)

- [Governance models](https://zeroheight.com/help/guides/design-system-governance-models-and-which-is-right-for-your-organization/) (Zeroheight)
- [Design System Governance](https://www.uxpin.com/studio/blog/design-system-governance/) (UXPin)
- [O processo de governança](https://medium.com/editoraux/o-processo-de-governan%C3%A7a-de-sistemas-de-design-982d51a72bc9) (A. Cerqueira)
- [O Design System nasceu! E agora?](https://design2020.webflow.io/artigos/o-design-system-nasceu-e-agora-como-manter-ele-funcionando) (T. Cardoso)

## Para revisar

1. Quando um componente **não** deve entrar no sistema?
2. O que acontece quando a governança é rígida demais?
3. Por que documentar no mesmo PR?
