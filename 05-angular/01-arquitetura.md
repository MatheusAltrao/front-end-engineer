# Arquitetura e carregamento sob demanda

> Exemplos verificados no **Angular 22**.

## Em uma frase

Separe a aplicação por funcionalidade e carregue cada parte só quando o usuário precisar dela.

## Organização

| Pasta | Conteúdo |
|---|---|
| `core` | Uma vez por aplicação: autenticação, guards, interceptors, tratamento de erro |
| `features` | Uma pasta por área do negócio |
| `shared` | Componentes, pipes e diretivas reutilizáveis |

## Carregamento sob demanda

Projetos antigos usam módulos (`NgModule` com `loadChildren`). Desde o Angular 17, o padrão são **componentes standalone**, sem módulo:

```ts
// app.routes.ts
import type { Routes } from '@angular/router'

export const routes: Routes = [
  { path: '', pathMatch: 'full', redirectTo: 'inicio' },
  { path: 'inicio', loadComponent: () => import('./inicio').then((m) => m.Inicio) },
  { path: '**', redirectTo: 'inicio' },
]
```

```ts
// inicio.ts
import { Component, signal } from '@angular/core'

@Component({
  selector: 'app-inicio',
  template: `
    <button (click)="aberto.set(true)">Ver gráfico</button>
    @if (aberto()) {
      <p>Gráfico</p>
    }
  `,
})
export class Inicio {
  readonly aberto = signal(false)
}
```

```ts
// app.config.ts
import type { ApplicationConfig } from '@angular/core'
import { PreloadAllModules, provideRouter, withPreloading } from '@angular/router'
import { routes } from './app.routes'

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes, withPreloading(PreloadAllModules))],
}
```

- Na navegação, o `import()` baixa um arquivo JavaScript separado. Veja isso na aba de rede.
- `PreloadAllModules` baixa o restante em segundo plano depois da abertura. Boa opção para aplicações pequenas; em grandes, escolha o que antecipar.
- Para um pedaço pesado **dentro** da página, use `@defer` no template.

> **Atualização:** A opção `--prod` foi removida (produção já é o padrão) e o Angular atual compila com esbuild. Rode `ng build --stats-json` e abra o resultado em um analisador compatível com esbuild.

## Para revisar

1. O que vai em `core` e o que vai em `shared`?
2. O que acontece na rede ao abrir uma rota sob demanda?
3. Quando usar `@defer` em vez de uma rota?

## Para aprofundar

- [Estratégias de carregamento](https://angular.dev/guide/routing/loading-strategies)
- [Guia de estilo](https://angular.dev/style-guide)
- [Injeção de dependência](https://angular.dev/guide/di)
- [Lazy loading no Angular (Kinsta)](https://kinsta.com/blog/lazy-loading-in-angular/)

---

← [O compilador e o checklist de produção](../04-nextjs/15-compilador.md) · [Índice](../README.md) · [Estado com NgRx e NGXS](02-estado.md) →
