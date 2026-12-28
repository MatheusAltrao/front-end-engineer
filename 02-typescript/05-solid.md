# SOLID com senso crítico

## Em uma frase

Cinco princípios reunidos por Robert C. Martin (Uncle Bob) para que mudar um ponto do sistema não quebre os outros.

| | Princípio | Pergunta para o seu código |
|---|---|---|
| **S** | Responsabilidade única | Quantos motivos fariam esta classe mudar? |
| **O** | Aberto/fechado | Um caso novo exige editar código que já funciona? |
| **L** | Substituição de Liskov | A subclasse surpreende quem espera a base? |
| **I** | Segregação de interfaces | Alguém implementa método que não usa? |
| **D** | Inversão de dependência | A regra de negócio conhece detalhes de infraestrutura? |

## S - Responsabilidade única

Uma classe que calcula, descreve **e** salva tem três motivos para mudar. A saída é separar em um serviço de cálculo e um repositório. É o princípio mais simples e o que sustenta os demais.

## O - Aberto/fechado

Sinal de alerta: uma cadeia de `if (x instanceof Acao)... else if (x instanceof Titulo)`. Cada tipo novo obriga a reabrir a função. A saída é o polimorfismo.

```ts
interface CalculadoraDeJuros { calcular(principal: number): number }

const simples = (taxa: number, meses: number): CalculadoraDeJuros => ({
  calcular: (p) => p * taxa * meses,
});
const compostos = (taxa: number, meses: number): CalculadoraDeJuros => ({
  calcular: (p) => p * ((1 + taxa) ** meses - 1),
});

const juros = (c: CalculadoraDeJuros, p: number) => Math.round(c.calcular(p) * 100) / 100;
console.log(juros(simples(0.01, 12), 1000));   // 120
console.log(juros(compostos(0.01, 12), 1000)); // 126.83
```

## L - Substituição de Liskov

Quem usa a classe base deve poder receber qualquer subclasse sem perceber. Quebra quando a subclasse exige mais, entrega menos ou lança erro onde a base não lançava.

```ts
class Conta {
  constructor(protected saldo: number) {}
  sacar(v: number) { if (v > this.saldo) return false; this.saldo -= v; return true; }
}
class ContaTravada extends Conta {
  override sacar(): boolean { throw new Error('Saque indisponível'); } // viola o LSP
}
const pagar = (c: Conta) => (c.sacar(10) ? 'pago' : 'sem saldo');
console.log(pagar(new Conta(50))); // pago
try { pagar(new ContaTravada(50)); } catch { console.log('quebrou quem confiava em Conta'); }
```

> **Erro comum:** Achar que um método a mais no subtipo viola o LSP. **Acrescentar** não viola: quem usa a base nem o enxerga. Já mover esse método para a base, sem que todos precisem dele, cria o problema que o ISP resolve.
>
> **Caso discutível:** uma conta que recusa saques acima de 1.000 respeita o LSP? Ela impõe uma condição que a base não tinha. Se `retirar` já podia devolver `false`, o contrato de tipos se mantém, mas quem espera sacar tendo saldo é surpreendido.

## I - Segregação de interfaces

Várias interfaces pequenas em vez de uma grande. Só o imóvel deprecia, então só ele assina esse contrato.

```ts
interface Rentavel { retornoAnual(): number }
interface Depreciavel { depreciacaoAnual(): number }

class Acao implements Rentavel { retornoAnual() { return 500; } }
class Imovel implements Rentavel, Depreciavel {
  retornoAnual() { return 18_000; }
  depreciacaoAnual() { return 4_000; }
}
const total = (itens: Rentavel[]) => itens.reduce((s, i) => s + i.retornoAnual(), 0);
console.log(total([new Acao(), new Imovel()])); // 18500
```

## D - Inversão de dependência

Regra de negócio e infraestrutura dependem de uma abstração. Se o caso de uso tem um método por tipo concreto, passe a receber a interface: sobra um método só.

**DIP não é DI:** DIP é o princípio (depender de abstração); DI é um jeito de entregar a dependência ([Inversão de controle e injeção de dependência](04-injecao-de-dependencia.md)).

## Como eles se conectam

Separar responsabilidades (S) cria peças pequenas; contratos enxutos (I) e respeitados (L) permitem trocá-las; com isso o sistema cresce sem reabrir código (O) e a regra de negócio fica isolada (D).

> **Vale saber:** No front-end os princípios valem para funções, hooks e componentes. Trate-os como diagnóstico, não como meta: uma interface com uma única implementação, criada "por SOLID", só acrescenta código.

## Para revisar

1. Por que acrescentar um método não viola o LSP?
2. Qual a diferença entre DIP e DI?
3. Que princípio um `switch` por tipo costuma violar?

## Para aprofundar

- [Compatibilidade de tipos](https://www.typescriptlang.org/docs/handbook/type-compatibility.html)
- [TypeScript para quem vem de POO](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-oop.html)

**[Solid Relevance](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)** (R. C. Martin, 2020)
- Rebate a tese de que SOLID envelheceu. Microsserviços não curam código emaranhado.
- LSP trata de subtipos em geral, não só de herança. Quando falha, surgem `if` de tipo por todo lado.

**[The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)** (R. C. Martin, 2012)
- Regra da dependência: o código só aponta para dentro. Entidades e casos de uso não conhecem banco, web ou framework.
- Fronteiras são cruzadas com DIP: a interface fica dentro e a implementação, fora.

**[SOLID com TypeScript: OCP](https://programadriano.medium.com/princ%C3%ADpios-do-solid-com-typescript-2c6a4911242d)** (T. Adriano, 2020)
- Um exportador com `if` por formato (PDF, Excel) ilustra a violação.

**[SOLID com TypeScript: SRP](https://medium.com/xp-inc/princ%C3%ADpios-do-solid-com-typescript-1e585c6eeb5e)** (T. Adriano, 2020)
- Tira envio de e-mail e rotas de dentro da classe `App`.

**[O que é SOLID](https://medium.com/desenvolvendo-com-paixao/o-que-%C3%A9-solid-o-guia-completo-para-voc%C3%AA-entender-os-5-princ%C3%ADpios-da-poo-2b937b3fc530)** (J. R. Paixão, 2019)

---

← [Inversão de controle e injeção de dependência](04-injecao-de-dependencia.md) · [Índice](../README.md) · [Metaprogramação com decorators](06-metaprogramacao.md) →
