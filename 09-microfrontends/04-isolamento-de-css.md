# Isolamento de CSS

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

> **Erro comum:** Achar que variáveis CSS de host e remote nunca colidem. Só não colidem se o remote as definir **no próprio componente**. Se os dois as declararem em `:root`, vale a última carregada.

> **Erro comum:** Chamar de isolamento um `.subapp1-button` em `styles.scss`. É estilo global com prefixo. Além disso, o `styles.scss` do remote **não é carregado** quando só um módulo é exposto ao host.

## Consistência entre times

Isolar não significa cada um com seu visual. Compartilhe **tokens** por variáveis CSS, com prefixo da empresa (`--acme-cor-primaria`), definidos só pelo shell.

## Para revisar

1. O que atravessa o Shadow DOM?
2. Quem deve definir os tokens em `:root`?
3. Por que o `styles.scss` do remote pode não aparecer no host?

## Para aprofundar

- [Estilos de componentes no Angular](https://angular.dev/guide/components/styling)
- [@scope](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@scope)
- [Using shadow DOM (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_shadow_DOM) · [CSS Modules](https://github.com/css-modules/css-modules)

---

← [Dividir em subapps](03-subapps.md) · [Índice](../README.md) · [Publicar no Azure](05-azure.md) →
