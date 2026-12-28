# WebAssembly: quando vale a pena

## Em uma frase

WebAssembly (WASM) é um binário que roda ao lado do JavaScript e vale a pena para cálculo pesado, não para o dia a dia da interface.

## Como o V8 executa JavaScript

1. O código é baixado e entregue ao motor (V8 no Chrome e no Node, SpiderMonkey no Firefox).
2. O V8 gera bytecode e começa a executar.
3. O TurboFan observa os trechos mais usados e os recompila de forma otimizada **durante** a execução.

Essa análise consome recursos do aparelho do usuário. O WASM já chega compilado, tipado e compacto, então evita boa parte desse trabalho.

> **Vale saber:** O WASM não pula a compilação por completo. O motor ainda converte o binário para código de máquina, só que de forma mais simples e previsível.

## Onde entra e onde não entra

| Bom para | Ruim para |
|---|---|
| Jogos, 3D, imagem, vídeo, criptografia | Manipular DOM, formulários, chamadas de API |
| Reaproveitar código em C++ ou Rust | Lógica simples, em que o custo de manter outra linguagem não compensa |

O WASM não acessa o DOM diretamente: passa pelo JavaScript, e atravessar essa fronteira muitas vezes tem custo.

**Linguagens:** C, C++, Rust, Go e AssemblyScript, com sintaxe próxima do TypeScript. É a entrada mais fácil para quem vem do front-end.

## Fluxo de uso

1. Isolar o trecho pesado.
2. Escrever na linguagem escolhida e compilar para `.wasm`.
3. Carregar com a API `WebAssembly` e chamar as funções exportadas.

Módulo mínimo que soma dois inteiros, com os bytes escritos à mão:

```js
const bytes = new Uint8Array([
  0x00, 0x61, 0x73, 0x6d, 0x01, 0x00, 0x00, 0x00,
  0x01, 0x07, 0x01, 0x60, 0x02, 0x7f, 0x7f, 0x01, 0x7f,
  0x03, 0x02, 0x01, 0x00,
  0x07, 0x07, 0x01, 0x03, 0x61, 0x64, 0x64, 0x00, 0x00,
  0x0a, 0x09, 0x01, 0x07, 0x00, 0x20, 0x00, 0x20, 0x01, 0x6a, 0x0b,
]);
const { instance } = await WebAssembly.instantiate(bytes);
console.log(instance.exports.add(2, 3)); // 5
// No navegador: WebAssembly.instantiateStreaming(fetch('modulo.wasm'))
```

## Um benchmark para ler com cuidado

Animação em Three.js com 500 mil objetos, medida no DevTools:

| Versão | Tempo de scripting |
|---|---|
| JavaScript | 37 a 49 s, variando |
| Com WASM no cálculo de posição | cerca de 5 s, estável |

O cenário é exagerado para forçar a diferença. Leia como ilustração, não como ganho típico: **meça antes de adotar**.

## Projeto prático

Filtro de imagem no navegador (tons de cinza ou desfoque) em duas versões: JavaScript puro e WebAssembly.
- Rode as duas com imagens de tamanhos diferentes e registre o tempo com `performance.now()`.
- Inclua na conta o custo de copiar os pixels para a memória do módulo e trazê-los de volta.
- Leve o cálculo para um Web Worker e veja se a tela continua respondendo.
- Conclua com uma tabela: a partir de que tamanho o WASM compensa?

## Para revisar

1. Que etapa do V8 o WASM alivia?
2. Por que não escrever o app inteiro em WASM?
3. O que faria você descartar WASM depois de medir?

## Para aprofundar

- [Conceitos de WebAssembly](https://developer.mozilla.org/pt-BR/docs/WebAssembly/Guides/Concepts)
- [Carregar e executar](https://developer.mozilla.org/en-US/docs/WebAssembly/Guides/Loading_and_running)
- [Usando Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers)

**[JavaScript x WebAssembly](https://medium.com/reactbrasil/como-funciona-o-javascript-uma-compara%C3%A7%C3%A3o-com-o-webassembly-por-qu%C3%AA-em-certos-casos-%C3%A9-melhor-24e9e325b59f)** (R. Oliveira, 2019)
- Memória linear separada da pilha de execução, o que dificulta certos ataques.
- Limitações citadas (depuração, threads, GC) são de 2019; confira o estado atual.

**[WebAssembly: everything you need to know](https://levelup.gitconnected.com/webassembly-everything-you-need-to-know-d1eb0a162f20)** (S. Panchal, 2024)
- WASM também roda fora do navegador, com runtimes como Wasmtime e Wasmer.
- WASI padroniza o acesso ao sistema operacional.

**[Inside the V8 engine](https://medium.com/sessionstack-blog/how-javascript-works-inside-the-v8-engine-5-tips-on-how-to-write-optimized-code-ac089e62b12e)** (A. Zlatkov, 2017)
- O V8 cria *hidden classes* por formato de objeto. Inicialize as propriedades sempre na mesma ordem e no construtor.
- Evite arrays esparsos e `delete` de elementos.

---

← [Proxy, Reflect e memória](05-proxy-reflect-e-memoria.md) · [Índice](../README.md) · [Tipagem avançada](../02-typescript/01-tipagem-avancada.md) →
