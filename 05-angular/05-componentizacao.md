# Componentização

## Em uma frase

Um componente busca e decide; o outro só mostra e avisa.

## Container e apresentação

| | Container (*smart*) | Apresentação (*dumb*) |
|---|---|---|
| Conhece | Serviços e estado | Só o que recebe |
| Recebe dados | De serviço ou store | Por `input` |
| Reage | Executa a regra | Emite `output` |
| Reutilizar | Difícil | Fácil |

São dois nomes para a mesma ideia.

```ts
// lista.ts
import { Component, input, output } from '@angular/core'

export interface Transacao { id: string; descricao: string }

@Component({
  selector: 'app-lista-transacoes',
  template: `
    <ul>
      @for (t of itens(); track t.id) {
        <li><button (click)="selecionada.emit(t)">{{ t.descricao }}</button></li>
      }
    </ul>
  `,
})
export class ListaTransacoes {
  readonly itens = input.required<readonly Transacao[]>()
  readonly selecionada = output<Transacao>()
}
```

```ts
// pagina.ts
import { Component, inject, Injectable, signal } from '@angular/core'
import { ListaTransacoes, type Transacao } from './lista'

@Injectable({ providedIn: 'root' })
export class TransacoesService {
  readonly itens = signal<Transacao[]>([{ id: '1', descricao: 'Depósito' }])
}

@Component({
  selector: 'app-pagina-transacoes',
  imports: [ListaTransacoes],
  template: `<app-lista-transacoes [itens]="service.itens()" (selecionada)="abrir($event)" />`,
})
export class PaginaTransacoes {
  protected readonly service = inject(TransacoesService)
  protected abrir(t: Transacao) { console.log(t.id) }
}
```

> **Erro comum:** Colocar o clique direto no `li`. Use um `button` dentro dele, para funcionar com teclado e leitor de tela.

## Reaproveitar

- **Componente:** aparência com comportamento.
- **Diretiva:** comportamento em um elemento existente.
- **Pipe:** formatar um valor no template.
- **Serviço:** regra e acesso a dados.

> **Vale saber:** Não separe tudo por regra. Extraia o componente de apresentação quando ele for reutilizado ou quando a tela ficar difícil de ler e testar.

## Projeto prático

Controle de estoque de uma loja pequena: lista com filtros, formulário de entrada e saída e aviso de estoque baixo. Use carregamento sob demanda, `OnPush` e testes nos componentes de apresentação. Só adote NgRx ou NGXS se sentir falta.

## Para revisar

1. Quem deve chamar a API?
2. Como o componente de apresentação avisa que algo aconteceu?
3. Pipe ou serviço: qual formata moeda no template?

## Para aprofundar

- [Inputs](https://angular.dev/guide/components/inputs)
- [Projeção de conteúdo](https://angular.dev/guide/components/content-projection)

---

← [Testes](04-testes.md) · [Índice](../README.md) · [SSR e integração com APIs](06-ssr-e-apis.md) →
