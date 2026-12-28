# Aula 7 - Programação Funcional em TypeScript

> Fase 1 · TypeScript Avançado · Prof. Thiago Adriano · 1 vídeo (17:48)
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596078&c=16369) · [Código](https://github.com/FIAP/FRONTEND_TYPESCRIPT_AVANCADO)

## Em uma frase

Dados que não mudam passando por funções que só dependem do que recebem. A base está na [Aula 2 de JavaScript](../02-javascript-avancado/aula-02-closures-e-programacao-funcional.md); aqui entram os tipos.

## Conceitos

- **Imutável:** em vez de alterar, cria-se uma cópia com a mudança.
- **Stateless:** cada chamada se comporta como se fosse a primeira.
- **Função pura:** mesma entrada, mesma saída, sem efeito colateral.

O professor resume o estilo em três regras: a função recebe ao menos um argumento, sempre devolve algo e não usa laços, só recursão ou `map`/`filter`/`reduce`.

> **Correção:** o vídeo associa `const` a valor imutável. `const` só impede reatribuir a variável; o conteúdo do objeto ou array continua mutável. Para o compilador barrar, use `readonly`.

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

## Exemplo da aula: carteira de investimentos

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

`vazia` continua vazia. O segundo exemplo do vídeo consulta uma API de cotações e segue a mesma divisão: a busca (impura) fica isolada e o tratamento dos dados é feito por funções puras.

> **Atenção:** o texto diz que `calcularRetornoMedioAnual` verifica se o array está vazio, mas o código mostrado não verifica e devolveria `NaN`.

## Funcional ou POO?

O professor refez o exemplo com classes: mesmo resultado, mais código. Ele prefere POO e lembra que não há bala de prata.

| Funcional favorece | POO favorece |
|---|---|
| Transformar dados, regras de cálculo | Entidades com ciclo de vida e estado |
| Componentes e hooks do React | NestJS, Angular, domínios ricos |

Na prática, combine: núcleo puro, efeitos nas bordas.

## Desafio do módulo (não vale nota)

Simulador de investimentos em estilo funcional: valor inicial, aporte mensal, taxa anual e duração em anos; a saída é o saldo ao fim de cada ano. O enunciado sugere `calcularSaldoAnual` e `simularInvestimento`.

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

## Artigos de referência

**[Programação funcional: teoria e conceitos](https://medium.com/@marcelomg21/programa%C3%A7%C3%A3o-funcional-teoria-e-conceitos-975375cfb010)** (M. Gonçalves, 2022)
- Sem mutação, leituras concorrentes dispensam travas.
- *Functor* é o que tem `map`; *monad* acrescenta `flatMap` para encadear.

**[Código limpo e padrões de projeto](https://www.devmedia.com.br/programacao-funcional-codigo-limpo-e-padroes-de-projeto/32902)** (DevMedia, 2017; exemplos em Java)
- Passar uma função como argumento substitui o padrão Strategy.
- Recursão sem otimização de cauda pode estourar a pilha.

**[Programação funcional para iniciantes](https://medium.com/trainingcenter/programa%C3%A7%C3%A3o-funcional-para-iniciantes-9e2beddb5b43)** (E. Souza, 2017)
- Currying com a biblioteca Ramda.

## Para revisar

1. Como tornar pura uma função que usa `Math.random()`?
2. O que `readonly` garante que `const` não garante?
3. Onde devem ficar os efeitos colaterais?
