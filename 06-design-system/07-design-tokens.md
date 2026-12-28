# Design tokens na prática

## Em uma frase

Token é uma decisão de design com nome, guardada em um lugar só e lida tanto pelo Figma quanto pelo código.

Em um rebranding sem tokens, seria preciso trocar a cor botão por botão.

## Camadas

| Camada | Exemplo | Regra |
|---|---|---|
| Global | `blue.500 = #0066FF` | Valor bruto; não usar direto na tela |
| Semântica (alias) | `color.action.primary = {blue.500}` | Diz a **intenção**; é a que se usa |
| Componente | `button.bg = {color.action.primary}` | Só quando precisar de exceção |

O tema troca a camada semântica; os componentes não mudam.

```js
const tokens = {
  'blue.500': '#0066FF', 'blue.300': '#66A3FF',
  'claro.action': '{blue.500}', 'escuro.action': '{blue.300}',
};
const resolver = (nome) =>
  tokens[nome].replace(/^\{(.+)\}$/, (_, ref) => resolver(ref));
console.log(resolver('claro.action'), resolver('escuro.action')); // #0066FF #66A3FF
```

## No CSS

```css
:root { --blue-500: #0066ff; --blue-300: #66a3ff; --color-action: var(--blue-500); }
[data-theme='dark'] { --color-action: var(--blue-300); }

.botao { background: var(--color-action); }
```

## Nomes

Padrão sugerido: `[tipo].[uso].[estado]`, como `color.text.error.hover`. Um nome bom responde **onde** usar. `color.blue` como token semântico deixa de fazer sentido no dia em que a marca vira verde.

Dois tokens com o mesmo valor podem coexistir se tiverem papéis diferentes; faça os dois apontarem para o mesmo token base.

## Fluxo do Figma ao código

1. Definir no Figma (Tokens Studio ou variáveis).
2. Exportar JSON para o repositório.
3. Converter com Style Dictionary para CSS, Tailwind, iOS ou Android.
4. Revisar em PR, versionar e registrar no changelog.

## Projeto prático

Defina tokens de cor, tipografia, espaçamento e raio para dois temas, claro e escuro. Aplique em um botão e em um cartão e troque de tema sem tocar nos componentes.

Ponto de partida no Tailwind 4, em que tokens ficam no próprio CSS:

```css
@import 'tailwindcss';
@theme {
  --color-primary: #0066ff;
  --spacing-md: 16px;
  --radius-sm: 4px;
}
```

```html
<button class="bg-primary px-md rounded-sm text-white">Salvar</button>
```

No Tailwind 3, o mesmo vai em `theme.extend` no `tailwind.config`.

## Para revisar

1. Qual camada muda no modo escuro?
2. Por que não usar `blue.500` direto no componente?
3. Qual o papel do Style Dictionary?

## Para aprofundar

- [Formato de tokens da comunidade W3C](https://www.designtokens.org/)
- [Variáveis de tema no Tailwind](https://tailwindcss.com/docs/theme)
- [Propriedades personalizadas em CSS](https://developer.mozilla.org/pt-BR/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)
- [Design tokens](https://m3.material.io/foundations/design-tokens/overview) (Material Design)
- [Design tokens explained](https://atlassian.design/tokens/design-tokens/) (Atlassian)
- [O que são Design Tokens?](https://brasil.uxdesign.cc/o-que-s%C3%A3o-design-tokens-cd408431727d) (C. H. Filho)
- [Design tokens for dummies](https://uxdesign.cc/design-tokens-for-dummies-8acebf010d71) (L. Chenais)

---

← [Medindo o sucesso](06-metricas.md) · [Índice](../README.md) · [Por que testar, e o que testar](../07-testes/01-conceitos.md) →
