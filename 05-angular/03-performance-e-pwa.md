# Performance e PWA

## Em uma frase

`OnPush` evita verificar componentes à toa, e o service worker guarda arquivos para as próximas visitas.

## Detecção de mudanças

Na estratégia tradicional, o Angular verifica a árvore toda a cada evento. Com `OnPush`, um componente só é verificado quando:

- um `input` recebe **nova referência**;
- acontece um evento nele;
- um **signal** lido no template muda;
- um `async` pipe emite valor.

```ts
import { ChangeDetectionStrategy, Component, computed, input, output } from '@angular/core'

@Component({
  selector: 'app-saldo',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <strong>{{ total() }}</strong>
    <button (click)="atualizar.emit()">Atualizar</button>
  `,
})
export class Saldo {
  readonly valores = input.required<readonly number[]>()
  readonly atualizar = output<void>()
  readonly total = computed(() => this.valores().reduce((a, b) => a + b, 0))
}
```

> **Erro comum:** O filho fazer `this.data.counter++` no objeto recebido do pai. Funciona no clique, mas altera um dado que não é dele. O certo é **emitir um evento** e deixar o pai criar um novo objeto.

> **Atualização:** Desde o Angular 21, projetos novos são **zoneless**: sem Zone.js, a tela reage a signals, eventos e `async`. Alterar uma propriedade comum dentro de um `setTimeout` não atualiza mais a tela.

## Outras melhorias

- `@for (item of itens(); track item.id)`: o `track` evita recriar a lista.
- `NgOptimizedImage` para imagens.
- `@defer` para partes pesadas fora da primeira tela.

## PWA

```bash
ng add @angular/pwa
ng build
npx http-server dist/meu-app/browser -p 8080
```

- **Manifesto:** nome, ícones e modo de abertura, para instalar.
- **Service worker:** cache e funcionamento sem rede.
- Exige HTTPS (exceto em `localhost`) e não funciona com `ng serve`: teste a versão compilada.

O `ngsw-config.json` separa **`assetGroups`** (arquivos da aplicação) e **`dataGroups`** (respostas da API). Para API, `freshness` tenta a rede antes; `performance` tenta o cache antes.

> **Atenção:** Não guarde em cache respostas com dados pessoais ou saldo sem avaliar o risco. E trate a atualização de versão com `SwUpdate`, para o usuário não ficar em uma versão antiga.

## Para revisar

1. Por que mutar um objeto não atualiza um filho `OnPush`?
2. Por que o PWA não funciona no `ng serve`?
3. Qual a diferença entre `freshness` e `performance`?

## Para aprofundar

- [Pular subárvores (OnPush)](https://angular.dev/best-practices/skipping-subtrees)
- [Service workers](https://angular.dev/ecosystem/service-workers)
- [Defer](https://angular.dev/guide/templates/defer)

---

← [Estado com NgRx e NGXS](02-estado.md) · [Índice](../README.md) · [Testes](04-testes.md) →
