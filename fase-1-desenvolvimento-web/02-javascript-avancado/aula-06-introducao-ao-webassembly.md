# Aula 6 - Introdução ao WebAssembly

> Fase 1 · JavaScript Avançado · Prof. Israel · 1 vídeo (18:11)
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596050&c=16369)

## Em uma frase

WebAssembly (WASM) é um binário que roda ao lado do JavaScript e vale a pena para cálculo pesado, não para o dia a dia da interface.

## Como o V8 executa JavaScript

1. O código é baixado e entregue ao motor (V8 no Chrome e no Node, SpiderMonkey no Firefox).
2. O V8 gera bytecode e começa a executar.
3. O TurboFan observa os trechos mais usados e os recompila de forma otimizada **durante** a execução.

Essa análise consome recursos do aparelho do usuário. O WASM já chega compilado, tipado e compacto, então evita boa parte desse trabalho.

> **Complemento:** o WASM não pula a compilação por completo. O motor ainda converte o binário para código de máquina, só que de forma mais simples e previsível.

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

## Benchmark da aula

Animação em Three.js com 500 mil objetos, medida no DevTools:

| Versão | Tempo de scripting |
|---|---|
| JavaScript | 37 a 49 s, variando |
| Com WASM no cálculo de posição | cerca de 5 s, estável |

O próprio professor avisa que o cenário foi exagerado para forçar a diferença. Leia como ilustração, não como ganho típico: **meça antes de adotar**.

## Desafio do módulo (não vale nota)

App que planeja quando assistir a vídeos do YouTube a partir de um termo de busca e dos minutos livres por dia da semana.

- Listar os vídeos (até 200) e as 5 palavras mais frequentes em títulos e descrições.
- Calcular quantos dias leva para ver tudo, na ordem recebida.
- Um vídeo só começa se couber no tempo restante do dia; os maiores que o maior dia são ignorados.
- README com instruções. A chave da API **não** vai para o repositório.

Núcleo do cálculo, conferido com o exemplo do enunciado (resposta: 8 dias):

```js
function diasParaAssistir(semana, videos) {
  const maior = Math.max(...semana);
  const fila = videos.filter((v) => v <= maior);
  if (!fila.length) return 0;
  let dia = 0;
  let livre = semana[0];
  for (const v of fila) {
    while (v > livre) livre = semana[++dia % semana.length];
    livre -= v;
  }
  return dia + 1;
}
console.log(diasParaAssistir(
  [15, 120, 30, 150, 20, 40, 90],
  [20, 30, 60, 90, 200, 30, 40, 20, 60, 15],
)); // 8
```

Links do enunciado: [SDK googleapis](https://www.npmjs.com/package/googleapis) · [chave da YouTube API](https://developers.google.com/youtube/registering_an_application?hl=pt-br) · [webassembly.org](https://webassembly.org/)

## Artigos de referência

**[JavaScript x WebAssembly](https://medium.com/reactbrasil/como-funciona-o-javascript-uma-compara%C3%A7%C3%A3o-com-o-webassembly-por-qu%C3%AA-em-certos-casos-%C3%A9-melhor-24e9e325b59f)** (R. Oliveira, 2019)
- Memória linear separada da pilha de execução, o que dificulta certos ataques.
- Limitações citadas (depuração, threads, GC) são de 2019; confira o estado atual.

**[WebAssembly: everything you need to know](https://levelup.gitconnected.com/webassembly-everything-you-need-to-know-d1eb0a162f20)** (S. Panchal, 2024)
- WASM também roda fora do navegador, com runtimes como Wasmtime e Wasmer.
- WASI padroniza o acesso ao sistema operacional.

**[Inside the V8 engine](https://medium.com/sessionstack-blog/how-javascript-works-inside-the-v8-engine-5-tips-on-how-to-write-optimized-code-ac089e62b12e)** (A. Zlatkov, 2017)
- O V8 cria *hidden classes* por formato de objeto. Inicialize as propriedades sempre na mesma ordem e no construtor.
- Evite arrays esparsos e `delete` de elementos.

## Para revisar

1. Que etapa do V8 o WASM alivia?
2. Por que não escrever o app inteiro em WASM?
3. O que faria você descartar WASM depois de medir?
