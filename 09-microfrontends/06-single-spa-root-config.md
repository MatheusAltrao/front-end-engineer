# Single SPA: root config

## Em uma frase

O *root config* é a página que registra os microfrontends e decide quando montar e desmontar cada um.

## Criar

```bash
npx create-single-spa --moduleType root-config
npx create-single-spa --moduleType app-parcel --framework react
```

O nome da organização e do projeto formam o identificador, como `@acme/account`.

## Como as peças se ligam

1. **`index.ejs`** tem um **import map**: qual endereço corresponde a cada nome.
2. **`microfrontend-layout.html`** diz qual aplicação aparece em cada rota.
3. O root config registra as aplicações e chama `start()`.

```html
<script type="importmap">
{
  "imports": {
    "single-spa": "https://cdn.exemplo.com/single-spa.js",
    "@acme/root-config": "//localhost:9000/acme-root-config.js",
    "@acme/account": "//localhost:8500/acme-account.js"
  }
}
</script>
```

O import map pode ficar em um arquivo externo por ambiente. Trocar o endereço ali **publica uma nova versão** sem refazer o shell.

## Ciclo de vida

Cada aplicação exporta três funções assíncronas:

```js
export async function bootstrap() {}
export async function mount({ domElement }) { domElement.textContent = 'Conta' }
export async function unmount({ domElement }) { domElement.textContent = '' }
```

Bibliotecas como `single-spa-react` geram isso. O `unmount` deve remover também timers e ouvintes de evento.

> **Se a aplicação não abrir:** confira se o `react` está no import map. Veja [Aplicações globais](07-single-spa-aplicacoes.md).

## Cuidados

- Root config enxuto: sem framework e sem regra de negócio.
- CSS é global: use CSS Modules ou prefixo.
- Vários frameworks juntos é possível, mas pesa para o usuário.

> **Segurança:** quem controla o import map controla todo o código da página. Restrinja quem pode alterá-lo, sirva por HTTPS e use CSP.

## Alternativas

[create-mf-app](https://github.com/jherr/create-mf-app) (Module Federation) e [Bit](https://bit.dev/).

## Para revisar

1. O que o import map resolve?
2. O que acontece se o `unmount` não limpar os ouvintes?
3. Como publicar uma parte sem refazer o shell?

## Para aprofundar

- [Import maps](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script/type/importmap)
- [Content Security Policy](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Guides/CSP)

---

← [Publicar no Azure](05-azure.md) · [Índice](../README.md) · [Single SPA: aplicações](07-single-spa-aplicacoes.md) →
