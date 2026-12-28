# Aula 5 - Boas Práticas de Componentização

> Fase 2 · Angular Avançado I · Prof. Rafael Neves · 1 vídeo
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?c=16562&id=613054)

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

> **Correção:** o texto diz que o container não tem apresentação e o `li` recebe o clique direto. Use um `button` dentro do `li`, para funcionar com teclado e leitor de tela.

## Reaproveitar

- **Componente:** aparência com comportamento.
- **Diretiva:** comportamento em um elemento existente.
- **Pipe:** formatar um valor no template.
- **Serviço:** regra e acesso a dados.

> **Complemento:** não separe tudo por regra. Extraia o componente de apresentação quando ele for reutilizado ou quando a tela ficar difícil de ler e testar.

## Desafio do módulo (não vale nota)

Portal financeiro com cadastro, lista com filtros, painel com gráficos, alertas e login. Deve usar carregamento sob demanda, NgRx ou NGXS, `OnPush`, PWA e testes.

## Para revisar

1. Quem deve chamar a API?
2. Como o componente de apresentação avisa que algo aconteceu?
3. Pipe ou serviço: qual formata moeda no template?
