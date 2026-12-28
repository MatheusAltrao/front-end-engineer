# Componentização e módulos

## Em uma frase

Componente bom faz uma coisa, recebe pouco e pode ser trocado sem quebrar o resto.

## SOLID no front-end

| Princípio | Na prática |
|---|---|
| **S** - uma responsabilidade | Buscar, validar e mostrar em lugares diferentes |
| **O** - aberto a extensão | Aceitar `children` ou variante em vez de mais um `if` |
| **L** - substituição | Seu `Button` aceita tudo o que um `<button>` aceita |
| **I** - interface pequena | Receber `nome` e `foto`, não o objeto `usuario` inteiro |
| **D** - depender de abstração | O hook recebe um serviço, não chama `fetch` direto |

Mais detalhes em [SOLID](../02-typescript/05-solid.md).

Sinais de componente grande demais: muitas props booleanas, vários `useEffect`, difícil de dar nome.

## Microfrontend com Angular

Um shell e um remote com **Native Federation**:

| | Module Federation | Native Federation |
|---|---|---|
| Base | Webpack ou Rspack | Import maps e módulos do navegador |
| Angular atual | Exige voltar ao Webpack | Usa o build padrão (esbuild) |

> **Vale saber:** O Native Federation não é recurso nativo do Angular. É um pacote da comunidade (`@angular-architects/native-federation`).

## Import maps

Dizem ao navegador qual endereço corresponde a cada nome:

```html
<script type="importmap">
{ "imports": { "@empresa/conta": "https://cdn.exemplo.com/conta-4f2a.js" } }
</script>
<script type="module">
  import { montar } from '@empresa/conta'
  montar(document.querySelector('#conta'))
</script>
```

Servem para compartilhar bibliotecas e trocar a versão de uma parte sem refazer o shell.

> **Atenção:** Quem altera o mapa altera o código da página. Proteja o arquivo e use CSP.

## Para revisar

1. Que princípio a prop `usuario` inteira viola?
2. O que o import map resolve?
3. Qual componente seu tem props booleanas demais?

## Para aprofundar

- [Pensar em React](https://react.dev/learn/thinking-in-react)
- [Bibliotecas no Angular](https://angular.dev/tools/libraries)

---

← [Padrões de projeto](02-padroes-de-projeto.md) · [Índice](../README.md) · [Padrões de estado](04-gerenciamento-de-estado.md) →
