# Arquiteturas CSS

## Em uma frase

O problema do CSS grande é o escopo global; cada abordagem o resolve de um jeito.

| Abordagem | Como isola | Prós | Contras |
|---|---|---|---|
| **BEM** | Nome: `card__titulo--ativo` | Sem ferramenta | Depende de disciplina |
| **CSS Modules** | Classe única no build | CSS comum, sem custo na execução | Composição por `import` |
| **Tailwind** | Classes utilitárias | Rápido, consistente, CSS pequeno | HTML carregado |
| **CSS-in-JS** | Classe gerada | Estilo com lógica | Custo na execução; ruim com Server Components |
| **Scoped (Vue)** | Atributo `data-v-` | Simples | Alcança a raiz do filho |

> **Vale saber:** O CSS nativo já resolve muita coisa: aninhamento, `@layer` para a ordem de prioridade, variáveis e `@scope`.

## Vue: scoped ou módulos?

```vue
<template>
  <p :class="$style.alerta">Atenção</p>
</template>

<style module>
.alerta { color: var(--cor-erro); }
</style>
```

- `scoped` basta na maioria dos componentes. Para alcançar um filho, `:deep(.classe)`.
- `module` serve quando a classe precisa ser usada no JavaScript.

> **Vale saber:** `scoped` não é só para projetos pequenos. O atributo é único por componente e funciona bem em projetos grandes; a escolha é mais de estilo da equipe.

## Atomic Design

| Nível | Exemplo |
|---|---|
| Átomo | Botão, campo |
| Molécula | Campo com rótulo e erro |
| Organismo | Cabeçalho, cartão de produto |
| Template | Estrutura da página sem dados |
| Página | Template com dados |

> **Vale saber:** Cores e fontes não são átomos. Elas são **design tokens**, um nível anterior.

> **Atenção:** Discutir se algo é molécula ou organismo costuma render pouco. Muitas equipes usam só `ui/` (genérico) e `features/` (do negócio).

Documente no Storybook, com estados de erro, carregando e desabilitado.

## Para revisar

1. O que BEM não consegue garantir?
2. Quando `module` é melhor que `scoped`?
3. Token e átomo são a mesma coisa?

## Para aprofundar

- [@layer](https://developer.mozilla.org/pt-BR/docs/Web/CSS/Reference/At-rules/@layer)
- [@scope](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@scope)
- [Aninhamento](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Nesting/Using)

---

← [Padrões de estado](04-gerenciamento-de-estado.md) · [Índice](../README.md) · [Como comparar e decidir](06-comparativo.md) →
