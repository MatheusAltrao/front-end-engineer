# Aula 4 - Isolamento de CSS por Microfrontend

> Fase 2 · Angular Avançado II · Prof. Rafael Neves · 1 vídeo
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?c=16562&id=613064)

## Em uma frase

CSS é global por natureza: sem isolamento, um microfrontend muda a aparência do outro.

## Técnicas

| Técnica | Isolamento | Observação |
|---|---|---|
| Estilo do componente Angular | Bom | Padrão (`Emulated`): o Angular marca os elementos |
| Prefixo nas classes | Depende de disciplina | Simples: `.perfil-botao` |
| CSS Modules | Bom | Classe única no build; comum em React |
| Shadow DOM | Forte | Barreira do navegador |

```ts
import { Component, ViewEncapsulation } from '@angular/core'

@Component({
  selector: 'app-perfil',
  encapsulation: ViewEncapsulation.ShadowDom,
  styles: `h1 { color: var(--cor-primaria, #1d4ed8); }`,
  template: `<h1>Perfil do usuário</h1>`,
})
export class Perfil {}
```

- **`Emulated`** impede que o estilo saia, mas o CSS **global** ainda entra.
- **`ShadowDom`** bloqueia seletores de fora, mas deixa passar **propriedades herdadas** (cor, fonte) e **variáveis CSS**.
- **`None`** torna o estilo global. Evite em microfrontends.

> **Correção:** o vídeo conclui que host e remote nunca colidem, porque a mesma variável teve valores diferentes. Isso só ocorreu porque o remote definiu a variável **no próprio componente**. Se os dois a declararem em `:root`, vale a última carregada.

> **Correção:** o texto coloca `.subapp1-button` em `styles.scss` e chama de isolamento. É estilo global com prefixo. Além disso, o `styles.scss` do remote **não é carregado** quando só um módulo é exposto ao host.

## Consistência entre times

Isolar não significa cada um com seu visual. Compartilhe **tokens** por variáveis CSS, com prefixo da empresa (`--fiap-cor-primaria`), definidos só pelo shell.

## Leitura indicada (não resumida)

- [Using shadow DOM (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_shadow_DOM) · [CSS Modules](https://github.com/css-modules/css-modules)

## Para revisar

1. O que atravessa o Shadow DOM?
2. Quem deve definir os tokens em `:root`?
3. Por que o `styles.scss` do remote pode não aparecer no host?
