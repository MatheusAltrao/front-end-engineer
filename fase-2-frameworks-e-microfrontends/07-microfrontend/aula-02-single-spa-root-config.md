# Aula 2 - Single SPA: Root Config

> Fase 2 · Microfrontend · Prof. Vinicios Neves · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613073&c=16562)

## Em uma frase

O *root config* é a página que registra os microfrontends e decide quando montar e desmontar cada um.

## Criar

```bash
npx create-single-spa --moduleType root-config
npx create-single-spa --moduleType app-parcel --framework react
```

O nome da organização e do projeto formam o identificador, como `@bytebank/account`.

## Como as peças se ligam

1. **`index.ejs`** tem um **import map**: qual endereço corresponde a cada nome.
2. **`microfrontend-layout.html`** diz qual aplicação aparece em cada rota.
3. O root config registra as aplicações e chama `start()`.

```html
<script type="importmap">
{
  "imports": {
    "single-spa": "https://cdn.exemplo.com/single-spa.js",
    "@bytebank/root-config": "//localhost:9000/bytebank-root-config.js",
    "@bytebank/account": "//localhost:8500/bytebank-account.js"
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

> **Erro do vídeo:** a conta não abre porque o `react` não está no import map. A solução vem na [aula 3](aula-03-single-spa-aplicacoes-globais.md).

## Cuidados

- Root config enxuto: sem framework e sem regra de negócio.
- CSS é global: use CSS Modules ou prefixo.
- Vários frameworks juntos é possível, mas pesa para o usuário.

> **Complemento de segurança:** quem controla o import map controla todo o código da página. Restrinja quem pode alterá-lo, sirva por HTTPS e use CSP.

## Alternativas citadas

[create-mf-app](https://github.com/jherr/create-mf-app) (Module Federation) e [Bit](https://bit.dev/).

## Para revisar

1. O que o import map resolve?
2. O que acontece se o `unmount` não limpar os ouvintes?
3. Como publicar uma parte sem refazer o shell?
