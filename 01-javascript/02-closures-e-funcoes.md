# Closures e programação funcional

## Em uma frase

Programação funcional monta funcionalidades a partir de funções pequenas e previsíveis. Closures são o mecanismo do JavaScript que torna isso possível.

## POO x funcional

| | Orientação a objetos | Funcional |
|---|---|---|
| Unidade | Classe com estado e métodos | Função |
| Estado | Muda dentro do objeto | Não muda: gera-se um novo |
| Exemplo | `transferencia.validar()` | `validar(transferencia)` |

O `useState` do React segue essa ideia: não se altera o valor, pede-se um novo estado.

## Função pura

- Mesma entrada, mesma saída.
- Sem efeito colateral (não lê arquivo, não chama API, não altera o que está fora).
- Uma responsabilidade.

Ganhos: teste sem mock, leitura rápida, reuso e composição. Efeitos colaterais continuam existindo; a ideia é isolá-los nas bordas.

## Função de alta ordem

Recebe ou devolve outra função. Todo callback passa por uma.

```js
const aplicarDesconto = (desconto, valor) => desconto(valor);
const inss = (v) => v * 0.9;
console.log(aplicarDesconto(inss, 1000)); // 900
```

## Recursão

Substitui o laço quando não se quer variável mutável. Um uso clássico é API paginada: a função chama a si mesma com o cursor da próxima página até não haver mais resultados.

```js
const paginas = { a: { itens: [1, 2], prox: 'b' }, b: { itens: [3, 4], prox: null } };
const buscar = async (token) => paginas[token];

async function buscarTudo(token, limite, acumulado = []) {
  const { itens, prox } = await buscar(token);
  const lista = [...acumulado, ...itens];
  if (lista.length >= limite || !prox) return lista.slice(0, limite);
  return buscarTudo(prox, limite, lista);
}
console.log(await buscarTudo('a', 3)); // [ 1, 2, 3 ]
```

Sem condição de parada clara há estouro de pilha. Linguagens funcionais reaproveitam o quadro da pilha (recursão de cauda); no JavaScript não conte com isso.

## Métodos de array

| Método | Devolve | Use para |
|---|---|---|
| `map` | Array do mesmo tamanho | Transformar cada item |
| `filter` | Array menor ou igual | Selecionar |
| `reduce` | Qualquer coisa | Somar, contar, agrupar |
| `forEach` | Nada | Só efeito colateral |

Usar `map` sem aproveitar o retorno cria um array à toa. O callback recebe `(item, índice, array)`; no `reduce`, o acumulador vem antes.

```js
const frutas = ['banana', 'maçã', 'banana'];
const contagem = frutas.reduce((acc, f) => ({ ...acc, [f]: (acc[f] ?? 0) + 1 }), {});
console.log(contagem); // { banana: 2, 'maçã': 1 }
```

## Currying e compose

Currying transforma `f(a, b)` em `f(a)(b)`. Serve para criar versões especializadas e para deixar funções com um parâmetro, que é o que a composição pede. `bind` faz algo parecido fixando os primeiros argumentos.

```js
const adicionarImposto = (taxa) => (valor) => valor * (1 + taxa);
const comIpva = adicionarImposto(0.21);
console.log(comIpva(100)); // 121

const pipe = (...fns) => (x) => fns.reduce((v, fn) => fn(v), x);
const normalizar = pipe(
  (t) => t.trim(),
  (t) => t.toLowerCase(),
  (t) => t.normalize('NFD').replace(/\p{Diacritic}/gu, ''),
  (t) => t.replace(/\s+/g, ' '),
);
console.log(normalizar('  Olá   MUNDO ')); // 'ola mundo'
```

> **Vale saber:** `pipe` executa da esquerda para a direita (`reduce`) e `compose` da direita para a esquerda (`reduceRight`). No RxJS o `pipe` faz esse papel.

## Escopo e hoisting

- `var` tem escopo de função e a declaração sobe com valor `undefined`, vazando de blocos `if`.
- `let` e `const` têm escopo de bloco e dão erro se usados antes da declaração.
- `const` impede reatribuir, não impede alterar o objeto. Para isso existe `Object.freeze`, que é raso.

> **Erro comum:** Achar que `this` se comporta igual nos dois tipos de função. Em `function`, o `this` depende de como ela é chamada (no `onclick`, é o elemento). Na arrow function, ele é léxico e vem de onde foi declarada.

## Closures

Uma função que mantém acesso às variáveis de onde foi criada, mesmo depois que a função externa terminou. Usos: estado privado, funções configuradas (currying) e controle de tempo.

```js
const criarContador = () => {
  let n = 0;
  return () => ++n;
};
const proximo = criarContador();
proximo();
console.log(proximo()); // 2
```

### Debounce

Só executa depois que as chamadas param por um tempo. Em um campo de busca, evita uma requisição por tecla.

```js
function debounce(fn, ms) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), ms);
  };
}
const buscarDebounced = debounce((termo) => console.log('busca:', termo), 50);
['j', 'ja', 'jav'].forEach((t) => buscarDebounced(t)); // só "busca: jav"
```

Em projeto real, use uma biblioteca (RxJS, Lodash, Underscore).

## Mercado

Você já usa isso no dia a dia: o React trocou classes por hooks, e o Angular se apoia no RxJS.

## Para revisar

1. O que torna uma função impura?
2. Por que currying facilita o `compose`?
3. Qual variável fica "presa" na closure do debounce?

## Para aprofundar

- [Closures](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Guide/Closures)
- [Array.prototype.reduce()](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [this](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Operators/this)

**[Entendendo programação funcional em JavaScript](https://medium.com/tableless/entendendo-programa%C3%A7%C3%A3o-funcional-em-javascript-de-uma-vez-c676489be08b)** (M. Lima, 2016)
- Dependência oculta é o que torna uma função impura difícil de manter.
- `describe` e `it`, dos frameworks de teste, são funções de alta ordem do dia a dia.

**[Fundamentos de programação funcional](https://medium.com/@paula_vaz/fundamentos-de-programa%C3%A7%C3%A3o-funcional-4b483aeeda9d)** (P. Vaz, 2019; exemplos em Swift)
- A raiz é o cálculo lambda, dos anos 1930; a LISP veio dele.
- Imutabilidade também ajuda em cenários com várias threads.

---

← [Promises, async/await e event loop](01-promises-e-async-await.md) · [Índice](../README.md) · [Protótipos, herança e módulos](03-prototipos-e-modulos.md) →
