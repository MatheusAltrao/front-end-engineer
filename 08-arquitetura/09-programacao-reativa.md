# Programação reativa

## Em uma frase

Descreva o que fazer com os eventos ao longo do tempo, em vez de controlar cada um à mão.

## Peças do RxJS

| Peça | Papel |
|---|---|
| Observable | Fonte de valores no tempo |
| Observer | Reage a `next`, `error` e `complete` |
| Operador | Transforma ou combina |
| Subscription | A ligação; precisa ser cancelada |
| Subject | Fonte em que você mesmo emite |

`useState` guarda **um** valor. Um Observable descreve uma **sequência**, com atraso, filtro e cancelamento.

## Busca com espera

```ts
import { catchError, debounceTime, distinctUntilChanged, from, map, of, Subject, switchMap } from 'rxjs'

export const termo$ = new Subject<string>()

export const resultados$ = termo$.pipe(
  map((t) => t.trim()),
  debounceTime(300),
  distinctUntilChanged(),
  switchMap((t) =>
    t.length < 2
      ? of<string[]>([])
      : from(
          fetch(`/api/busca?q=${encodeURIComponent(t)}`).then((r) =>
            r.ok ? (r.json() as Promise<string[]>) : Promise.reject(new Error(String(r.status))),
          ),
        ).pipe(catchError(() => of<string[]>([]))),
  ),
)
```

- `debounceTime` espera parar de digitar.
- `switchMap` ignora a resposta antiga. `concatMap` mantém a ordem; `mergeMap` roda tudo junto; `exhaustMap` ignora novos enquanto ocupado.

> **Vale saber:** Com `from(fetch(...))`, o `switchMap` descarta o resultado, mas a requisição continua. Para cancelar de verdade, use `fromFetch` do RxJS.

> **Erros comuns em consulta periódica:**
> - `interval(30000)` só dispara **depois** de 30 s. Use `timer(0, 30_000)` para começar na hora.
> - Sem `catchError` dentro do `switchMap`, a primeira falha encerra o fluxo para sempre.
> - Isso é consulta repetida, não envio pelo servidor. Para tempo real, use SSE ou WebSocket.

## Quando usar

| Situação | Ferramenta |
|---|---|
| Valor na tela | Estado do framework ou signal |
| Uma requisição | `async/await` ou TanStack Query |
| Vários eventos combinados | RxJS |

Em React ou Vue, raramente vale adicionar RxJS só para uma busca.

## Para revisar

1. Que operador evita resposta fora de ordem?
2. O que acontece ao não cancelar uma inscrição?
3. `interval` começa imediatamente?

## Para aprofundar

- [Observables](https://rxjs.dev/guide/observable)
- [Operadores](https://rxjs.dev/guide/operators)
- [Server-sent events](https://developer.mozilla.org/pt-BR/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [The Reactive Manifesto](https://www.reactivemanifesto.org/)

---

← [Refatorar sem parar tudo](08-refatoracao.md) · [Índice](../README.md) · [Performance na web](10-performance.md) →
