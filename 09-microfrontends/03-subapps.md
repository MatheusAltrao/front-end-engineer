# Dividir em subapps

## Em uma frase

O remote **expõe** uma rota ou componente e o host o **carrega** por URL, em tempo de execução.

## Passo a passo

1. `ng new workspace --create-application=false`: espaço de trabalho vazio.
2. Gerar `host-app` e `micro-front-app` em `projects/`.
3. Adicionar `@angular-architects/module-federation` a cada um, com portas próprias (4200 e 4300).
4. No remote, configurar `exposes` com o módulo de perfil.
5. No host, criar a rota com `loadRemoteModule`.
6. Rodar os dois ao mesmo tempo.

Erros frequentes:

| Sintoma | Causa |
|---|---|
| `remoteEntry.js` não abre | Servidor não reiniciado após mudar o webpack |
| Módulo exposto não compila | Faltou importá-lo no módulo raiz do remote |
| Remote abre sem conteúdo | Faltou a rota interna com `forChild` |

## Versão atual

Com Native Federation (`@angular-architects/native-federation`), o host fica assim:

```js
// app.routes.ts do host
import { loadRemoteModule } from '@angular-architects/native-federation'

export const routes = [
  {
    path: 'perfil',
    loadChildren: () =>
      loadRemoteModule('micro-front-app', './routes')
        .then((m) => m.routes)
        .catch(() => [{ path: '**', loadComponent: () => import('./indisponivel').then((m) => m.Indisponivel) }]),
  },
]
```

> **Erro comum:** Carregar o subapp com `import('subapp1/src/app/...')`. Isso junta tudo **no mesmo build**: é carregamento sob demanda, não microfrontend. Sem federação não há deploy independente.

## Comunicação

| Forma | Quando |
|---|---|
| URL | Primeira opção: rota e parâmetros |
| Evento do navegador | Avisar sem criar dependência |
| Serviço ou store compartilhado | Só com a **mesma** biblioteca compartilhada como *singleton* |
| `postMessage` | Iframe |

```ts
const evento = new CustomEvent('conta:atualizada', { detail: { id: '42' } })
window.dispatchEvent(evento)
```

> **Segurança:** nunca use `postMessage(msg, '*')` sem conferir quem enviou. Informe a origem exata e valide na chegada:

```ts
const ORIGEM = 'https://perfil.exemplo.com'

export function enviar(frame: HTMLIFrameElement) {
  frame.contentWindow?.postMessage({ tipo: 'ola' }, ORIGEM)
}

window.addEventListener('message', (e) => {
  if (e.origin !== ORIGEM) return
  console.log(e.data)
})
```

> **Vale saber:** Importar o serviço ou a store do shell dentro do subapp prende os dois ao mesmo deploy.

## Para revisar

1. O que diferencia carregamento sob demanda de microfrontend?
2. Por que preferir a URL para comunicar?
3. Qual o risco de `postMessage` com `'*'`?

## Para aprofundar

- [window.postMessage()](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage)
- [Module Federation](https://github.com/module-federation/core)
- [O poder dos micro-frontends (AWS)](https://aws.amazon.com/pt/blogs/aws-brasil/o-poder-dos-micro-frontends-uma-abordagem-moderna-para-a-arquitetura-frontend/)

---

← [Microfrontends com Angular](02-com-angular.md) · [Índice](../README.md) · [Isolamento de CSS](04-isolamento-de-css.md) →
