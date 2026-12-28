# Programação funcional com tipos

## Em uma frase

Dados que não mudam passando por funções que só dependem do que recebem. A base está na [Closures e programação funcional](../01-javascript/02-closures-e-funcoes.md); aqui entram os tipos.

## Conceitos

- **Imutável:** em vez de alterar, cria-se uma cópia com a mudança.
- **Stateless:** cada chamada se comporta como se fosse a primeira.
- **Função pura:** mesma entrada, mesma saída, sem efeito colateral.

O estilo cabe em três regras: a função depende só dos argumentos, sempre devolve algo e troca laços por recursão ou `map`/`filter`/`reduce`.

> **Erro comum:** Confundir `const` com valor imutável. `const` só impede reatribuir a variável; o conteúdo do objeto ou array continua mutável. Para o compilador barrar, use `readonly`.

## Pura x impura

```ts
const retornoFinal = (inicial: number, taxa: number, anos: number) =>
  inicial * (1 + taxa) ** anos;                                   // pura

const valorAtualImpuro = (v: number) => v * (1 + Math.random());  // impura: muda a cada chamada
const valorAtual = (v: number, taxa: number) => v * (1 + taxa);   // pura: a taxa vem de fora

console.log(retornoFinal(1000, 0.5, 2), valorAtual(100, 0.5)); // 2250 150
console.log(typeof valorAtualImpuro(1)); // number, valor imprevisível
```

A correção é quase sempre esta: transformar a dependência escondida em **parâmetro**.

## Exemplo: carteira de investimentos

```ts
type Investimento = Readonly<{ id: number; tipo: 'acao' | 'titulo'; valor: number }>;
type Carteira = readonly Investimento[];

const adicionar = (c: Carteira, i: Investimento): Carteira => [...c, i];
const total = (c: Carteira) => c.reduce((s, i) => s + i.valor, 0);
const porTipo = (c: Carteira, tipo: Investimento['tipo']) => c.filter((i) => i.tipo === tipo);

const vazia: Carteira = [];
const c1 = adicionar(vazia, { id: 1, tipo: 'acao', valor: 100 });
const c2 = adicionar(c1, { id: 2, tipo: 'titulo', valor: 50 });
console.log(total(c2), porTipo(c2, 'acao').length, vazia.length); // 150 1 0
```

`vazia` continua vazia. Para dados de uma API, vale a mesma divisão: a busca (impura) fica isolada e o tratamento dos dados é feito por funções puras.

> **Atenção:** Ao calcular médias, trate o array vazio. Dividir por zero itens devolve `NaN`.

## Funcional ou POO?

Com classes, o resultado é o mesmo, com mais código. Nenhum dos estilos é bala de prata; misturar os dois é comum.

| Funcional favorece | POO favorece |
|---|---|
| Transformar dados, regras de cálculo | Entidades com ciclo de vida e estado |
| Componentes e hooks do React | NestJS, Angular, domínios ricos |

Na prática, combine: núcleo puro, efeitos nas bordas.

## Projeto prático

Simulador de metas em estilo funcional: a partir de saldo inicial, aporte mensal e taxa anual, mostrar o saldo ano a ano. Um ponto de partida:

```ts
const calcularSaldoAnual = (saldo: number, aporteAnual: number, taxa: number) =>
  saldo * (1 + taxa) + aporteAnual;

const simularInvestimento = (
  inicial: number, aporteMensal: number, taxa: number, anos: number,
): number[] =>
  Array.from({ length: anos }).reduce<number[]>(
    (saldos) => [...saldos, calcularSaldoAnual(saldos.at(-1) ?? inicial, aporteMensal * 12, taxa)],
    [],
  );

console.log(simularInvestimento(1000, 100, 0.5, 2)); // [ 2700, 5250 ]
```

Simplificação assumida: os aportes do ano só passam a render no ano seguinte. Para mais precisão, capitalize mês a mês com a taxa mensal equivalente, `(1 + taxa) ** (1 / 12) - 1`.

## Para revisar

1. Como tornar pura uma função que usa `Math.random()`?
2. O que `readonly` garante que `const` não garante?
3. Onde devem ficar os efeitos colaterais?

## Para aprofundar

- [TypeScript para quem vem de linguagens funcionais](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html)
- [More on Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html)

**[Programação funcional: teoria e conceitos](https://medium.com/@marcelomg21/programa%C3%A7%C3%A3o-funcional-teoria-e-conceitos-975375cfb010)** (M. Gonçalves, 2022)
- Sem mutação, leituras concorrentes dispensam travas.
- *Functor* é o que tem `map`; *monad* acrescenta `flatMap` para encadear.

**[Código limpo e padrões de projeto](https://www.devmedia.com.br/programacao-funcional-codigo-limpo-e-padroes-de-projeto/32902)** (DevMedia, 2017; exemplos em Java)
- Passar uma função como argumento substitui o padrão Strategy.
- Recursão sem otimização de cauda pode estourar a pilha.

**[Programação funcional para iniciantes](https://medium.com/trainingcenter/programa%C3%A7%C3%A3o-funcional-para-iniciantes-9e2beddb5b43)** (E. Souza, 2017)
- Currying com a biblioteca Ramda.

---

← [Metaprogramação com decorators](06-metaprogramacao.md) · [Índice](../README.md) · [Estado global com Redux Toolkit](../03-react/01-redux.md) →
