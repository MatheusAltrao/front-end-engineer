# Aula 3 - Design Systems no Figma

> Fase 1 · Design System · Prof.ª Rebeca Souza · 3 vídeos (4:21, 14:25 e 21:50)
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596089&c=16369)

## Em uma frase

No Figma, componente principal e instâncias funcionam como componente e uso no código: muda na origem, muda em todo lugar.

## Atomic Design

| Nível | Exemplo | Equivalente no código |
|---|---|---|
| Átomo | Ícone, label, botão | `<Botao>` |
| Molécula | Campo com label e erro | `<CampoTexto>` |
| Organismo | Formulário, barra de navegação | `<FormularioLogin>` |
| Template | Estrutura da página, sem conteúdo real | Layout |
| Página | Template com conteúdo | Rota |

Não vale discutir por horas se algo é molécula ou organismo. O ganho está em compor peças pequenas.

## Passo a passo da demonstração

1. **Cores:** poucas para começar (duas de marca, uma de texto, uma de fundo), salvas como estilos nomeados.
2. **Tipografia:** heading, body e caption, com peso, tamanho e entrelinha.
3. **Espaçamento:** escala baseada em 8 pt.
4. **Grid por dispositivo:** 4 colunas no mobile é o usual; *gutter* é o espaço entre colunas.
5. **Componente:** botão com variantes de tipo e estado.
6. **Auto Layout** (Shift + A): faz o componente crescer com o conteúdo. É o flexbox do Figma e o que corrige o texto que estourava a tela na demonstração.

## Variantes são props

| Propriedade no Figma | Prop no código |
|---|---|
| Type: Primary, Secondary, Link | `variant` |
| Size: SM, MD, LG | `size` |
| Icon: true, false | `icon` |
| State: Hover, Pressed, Disabled | Pseudo-classes CSS e `disabled` |

Usar os mesmos nomes dos dois lados elimina boa parte do ruído com design.

## Organização

- Uma página por nível: Styles, Atoms, Molecules, Organisms, Templates.
- Nome pela **função**: `Button / Primary / Large`, nunca `Blue Button`.
- Cada componente com descrição, uso certo, uso errado e nota de acessibilidade.
- Remover o que ninguém usa.

> **Complemento:** a aula usa *estilos*. Para tokens com temas, o recurso atual do Figma são as **variáveis**, que aceitam modos como claro e escuro.

## Leitura indicada (não resumida)

- [Guide to variables](https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma) e [Component properties](https://help.figma.com/hc/en-us/articles/5579474826519-Explore-component-properties) (Figma)
- [Design systems 101](https://www.figma.com/blog/design-systems-101-what-is-a-design-system/) (Figma)
- [Design Systems for Figma](https://www.designsystemsforfigma.com/): coleção de exemplos
- [How Spotify's design system goes beyond platforms](https://www.designsystems.com/how-spotifys-design-system-goes-beyond-platforms/)

## Fechando o componente (final do vídeo 3)

- **Trocar ícone por instância:** em *Properties*, exponha as propriedades das instâncias aninhadas.
- **Mostrar ou esconder ícone:** crie uma propriedade booleana de visibilidade para o lado esquerdo e outra para o direito.
- **Contraste:** o plugin *Contrast* testa um texto ou a página toda. Na aula, a cor da marca reprova e a saída é escurecer o **token**, não cada botão.
- **Tema escuro:** com cores em variáveis, basta trocar o modo da coleção no quadro. Teste o contraste de novo em cada tema.

O professor mira AA e trata AAA como desejável.

## Para revisar

1. A que o Auto Layout equivale no CSS?
2. Por que nomear pela função, e não pela cor?
3. Quais variantes de um botão viram props e quais viram CSS?
