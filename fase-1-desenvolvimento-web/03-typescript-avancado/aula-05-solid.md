# Aula 5 - Princípios do SOLID

> Fase 1 · TypeScript Avançado · Prof. Thiago Adriano · 2 vídeos (18:04 e 14:27)
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596076&c=16369) · [Código](https://github.com/FIAP/FRONTEND_TYPESCRIPT_AVANCADO)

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

No vídeo, `AcaoService` calcula, descreve **e** salva. A correção separa em um serviço de cálculo e um repositório. É o princípio mais simples e o que sustenta os demais.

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

> **Correção 1:** o vídeo diz que `Imovel` viola o LSP por ter um método a mais (`calcularDepreciacao`). **Acrescentar** método não viola: quem usa `Investimento` nem o enxerga. Já mover esse método para a base, como ele faz em seguida, cria o problema que o ISP resolve.
>
> **Correção 2:** o texto afirma que `ContaInvestimento`, que recusa saques acima de 1.000, respeita o LSP. É discutível: ela impõe uma condição que a base não tinha. Como `retirar` já podia devolver `false`, o contrato de tipos se mantém, mas quem espera sacar tendo saldo é surpreendido.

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

Regra de negócio e infraestrutura dependem de uma abstração. No vídeo, o caso de uso tinha um método por tipo concreto (`Acao`, `Titulo`, `Imovel`); ao receber `Investimento`, sobra um método só.

**DIP não é DI:** DIP é o princípio (depender de abstração); DI é um jeito de entregar a dependência ([Aula 4](aula-04-inversao-de-controle-e-injecao-de-dependencia.md)).

## Como eles se conectam

Separar responsabilidades (S) cria peças pequenas; contratos enxutos (I) e respeitados (L) permitem trocá-las; com isso o sistema cresce sem reabrir código (O) e a regra de negócio fica isolada (D).

> **Complemento:** no front-end os princípios valem para funções, hooks e componentes. Trate-os como diagnóstico, não como meta: uma interface com uma única implementação, criada "por SOLID", só acrescenta código.

## Artigos de referência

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
- *Não resumido: a página não abriu.*

## Para revisar

1. Por que acrescentar um método não viola o LSP?
2. Qual a diferença entre DIP e DI?
3. Que princípio um `switch` por tipo costuma violar?
