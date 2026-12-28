# Estado com NgRx e NGXS

## Em uma frase

Componentes disparam ações, reducers calculam o novo estado e effects cuidam do que é assíncrono.

## Fluxo do NgRx

`componente → action → reducer → store → selector → componente`

Quando há API: `action → effect → API → nova action (sucesso ou erro) → reducer`.

```ts
// transacoes.ts
import { inject, Injectable } from '@angular/core'
import { HttpClient } from '@angular/common/http'
import { Actions, createEffect, ofType } from '@ngrx/effects'
import { createActionGroup, createFeature, createReducer, emptyProps, on, props } from '@ngrx/store'
import { catchError, map, of, switchMap } from 'rxjs'

export interface Transacao { id: string; tipo: string; valor: number }

export const TransacoesActions = createActionGroup({
  source: 'Transações',
  events: {
    Carregar: emptyProps(),
    'Carregar Sucesso': props<{ lista: Transacao[] }>(),
    'Carregar Erro': props<{ mensagem: string }>(),
  },
})

interface Estado { lista: Transacao[]; carregando: boolean; erro: string | null }
const inicial: Estado = { lista: [], carregando: false, erro: null }

export const transacoesFeature = createFeature({
  name: 'transacoes',
  reducer: createReducer(
    inicial,
    on(TransacoesActions.carregar, (s): Estado => ({ ...s, carregando: true, erro: null })),
    on(TransacoesActions.carregarSucesso, (s, { lista }): Estado => ({ ...s, lista, carregando: false })),
    on(TransacoesActions.carregarErro, (s, { mensagem }): Estado => ({ ...s, erro: mensagem, carregando: false })),
  ),
})

@Injectable()
export class TransacoesEffects {
  private readonly actions$ = inject(Actions)
  private readonly http = inject(HttpClient)

  readonly carregar$ = createEffect(() =>
    this.actions$.pipe(
      ofType(TransacoesActions.carregar),
      switchMap(() =>
        this.http.get<Transacao[]>('/api/transacoes').pipe(
          map((lista) => TransacoesActions.carregarSucesso({ lista })),
          catchError(() => of(TransacoesActions.carregarErro({ mensagem: 'Falha ao carregar' }))),
        ),
      ),
    ),
  )
}
```

O `catchError` fica **dentro** do `switchMap`. Do lado de fora, o primeiro erro encerra o effect.

## Qual operador escolher

| Operador | Se chegar outra ação antes de terminar | Use em |
|---|---|---|
| `switchMap` | Cancela a anterior | Busca, carregamento |
| `concatMap` | Entra na fila | Gravações em ordem |
| `mergeMap` | Roda em paralelo | Operações independentes |
| `exhaustMap` | Ignora a nova | Login, clique duplo |

> **Erro comum:** Usar `exhaustMap` para **atualizar** itens. Assim, uma edição feita enquanto outra é salva some sem aviso. Prefira `concatMap`.

## NGXS

Mesma ideia com classes e decorators: `@State`, `@Action` e `@Selector`. Tem menos arquivos que o NgRx clássico.

> **Erro comum:** Procurar `ctx.select()` e `ctx.snapshot()`. O `StateContext` do NGXS não os oferece: use `ctx.getState()` no handler, e `select()` ou `selectSnapshot()` na **Store**.

## Preciso de tudo isso?

| Situação | Escolha |
|---|---|
| Estado de uma tela | `signal` e `computed` no componente |
| Compartilhado por uma área | Serviço com signals ou NgRx **SignalStore** |
| Muitas fontes de mudança e necessidade de rastreio | NgRx com effects |

Em aplicação simples, uma store global só adiciona complexidade.

## Para revisar

1. Por que o `catchError` fica dentro do operador?
2. Que operador evita login duplicado?
3. Quando um serviço com signals basta?

## Para aprofundar

- [Signals](https://angular.dev/guide/signals)
- [NgRx SignalStore](https://ngrx.io/guide/signals/signal-store)

---

← [Arquitetura e carregamento sob demanda](01-arquitetura.md) · [Índice](../README.md) · [Performance e PWA](03-performance-e-pwa.md) →
