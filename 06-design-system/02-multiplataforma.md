# Produtos complexos e multiplataforma

## Em uma frase

Consistência não é ter o mesmo botão em toda tela: é ter a mesma intenção, adaptada a cada plataforma.

## O que torna um produto complexo

Vários dispositivos, perfis de usuário e contextos ao mesmo tempo. Pense em um streaming, do celular à TV.

| Plataforma | Interação | O que muda |
|---|---|---|
| Web | Mouse e teclado | Hover, diferenças entre navegadores |
| Mobile | Toque e gestos | Alvos maiores, sem hover, iOS e Android |
| Desktop | Teclado e mouse | Atalhos, foco, leitores de tela |
| TV | Controle remoto | Foco direcional, interface simples |

Um botão com sombra e animação que funciona no desktop pode virar poluição no celular.

## Estratégias para escalar

- **Atomic Design:** átomos, moléculas, organismos, templates e páginas ([Figma: componentes e variáveis](03-figma.md)).
- **Componentes configuráveis:** variações por propriedade, não por cópia.
- **Design tokens:** o que se compartilha entre plataformas são os valores, não o código do componente ([Design tokens na prática](07-design-tokens.md)).
- **Versionamento:** Git, changelog e testes visuais.

## Construir ou adotar?

Partir de um sistema pronto acelera. O risco é ficar com cara genérica ou esbarrar em personalizações difíceis. Adote com critério.

| Sistema | Empresa | Destaque |
|---|---|---|
| Material Design | Google | Popular e completo |
| Carbon | IBM | Acessibilidade |
| Fluent UI | Microsoft | Vários produtos e plataformas |
| Base Web | Uber | Open source, baseado em tokens |
| Chakra UI | Comunidade | Componentes para React |

> **Vale saber:** Hoje também vale avaliar bibliotecas sem estilo (Radix, React Aria; Reka UI no Vue). Elas entregam comportamento e acessibilidade e deixam o visual com você.

## Por onde começar

1. Tokens de cor, tipografia e espaçamento.
2. Os poucos componentes mais usados (botão, input, card).
3. Documentação junto com cada um.
4. Medir o uso e só então ampliar.

## Para revisar

1. O que deve ser igual e o que pode mudar entre web e TV?
2. Quando adotar um sistema pronto?
3. Por que compartilhar tokens em vez de componentes?

## Para aprofundar

- [Radix Primitives](https://www.radix-ui.com/primitives)
- [React Aria](https://react-aria.adobe.com/)
- [Carbon](https://carbondesignsystem.com/) · [Base Web](https://baseweb.design/) · [Fluent UI](https://developer.microsoft.com/en-us/fluentui) · [Airbnb no Figma](https://www.figma.com/community/file/1233410639171582044)
- [A importância do Design System em grandes corporações](https://medium.com/ux-strategy/a-import%C3%A2ncia-do-design-system-em-grandes-corpora%C3%A7%C3%B5es-b6f7bc932168) (T. Costa)
- [Documentação de componentes para interfaces](https://repositorio.ufc.br/bitstream/riufc/78784/1/2024_tcc_mvspereira.pdf) (M. Pereira, TCC da UFC)

---

← [Acessibilidade primeiro](01-acessibilidade.md) · [Índice](../README.md) · [Figma: componentes e variáveis](03-figma.md) →
