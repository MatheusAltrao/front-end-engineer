# Aula 1 - SSR e Integração com APIs

> Fase 2 · Angular Avançado II · Prof. Rafael Neves · 2 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?c=16562&id=613061) · [Código](https://github.com/RafaelNevesdeOliveira/microfrontendFiap)

## Em uma frase

SSR entrega a página já montada; vale quando SEO e primeira exibição importam mais que a simplicidade.

## SSR

```bash
ng add @angular/ssr
```

> **Correção:** o texto manda instalar `@nguniversal/express-engine`. Esse pacote foi substituído por `@angular/ssr` no Angular 17, que é o usado no vídeo.

| Ganho | Custo |
|---|---|
| Buscadores e prévias de link leem o conteúdo | Servidor Node para manter |
| Conteúdo visível mais cedo | Mais processamento por visita |
| | Código não pode usar `window` no servidor |

> **Correção:** o texto cita melhora no tempo até o primeiro byte. Com SSR ele tende a **piorar**, pois o servidor monta a página antes de responder. O que melhora é a primeira exibição (FCP e LCP).

O Angular permite escolher por rota: `RenderMode.Prerender` (no build), `Server` (por visita) ou `Client`. Página pública pede as duas primeiras; painel com login costuma ficar no cliente.

## REST x GraphQL

A diferença está resumida na [aula 6 de React](../04-react-avancado/aula-06-graphql.md). No Angular:

```ts
import { inject, Injectable } from '@angular/core'
import { HttpClient, httpResource } from '@angular/common/http'

export interface Movimentacao { id: string; tipo: string; valor: number; data: string }

@Injectable({ providedIn: 'root' })
export class SaldoService {
  private readonly http = inject(HttpClient)

  readonly movimentacoes = httpResource<Movimentacao[]>(() => '/api/movimentacoes', { defaultValue: [] })

  adicionar(nova: Omit<Movimentacao, 'id'>) {
    return this.http.post<Movimentacao>('/api/movimentacoes', nova)
  }
}
```

`httpResource` serve para **ler** e expõe `value()`, `isLoading()` e `error()`. Para gravar, use `HttpClient`. GraphQL usa `ng add apollo-angular`.

> **Correção:** o texto devolve uma `Promise` rejeitada no `catchError` e perde o objeto do erro. Em Observables, use `throwError(() => erro)`.

> **Complemento:** o vídeo diz que REST sempre traz tudo. Uma API REST bem feita oferece paginação e seleção de campos.

## Estratégias de deploy

| Estratégia | Como funciona | Atenção |
|---|---|---|
| Blue-green | Dois ambientes; troca o tráfego de uma vez | Custo dobrado durante a troca |
| Canary | Poucos usuários recebem antes | Exige métricas e roteamento |
| Rolling | Troca as cópias aos poucos | Duas versões convivem |

> **Atualização:** os exemplos usam Node 14, `--prod` e `firebase deploy --token`. Use Node LTS, `ng build` e conta de serviço, pois o token de CI do Firebase foi descontinuado. A saída do build fica em `dist/<projeto>/browser`.

## Para revisar

1. Que página da sua aplicação justifica SSR?
2. Por que `window` quebra no servidor?
3. Quando escolher canary em vez de blue-green?
