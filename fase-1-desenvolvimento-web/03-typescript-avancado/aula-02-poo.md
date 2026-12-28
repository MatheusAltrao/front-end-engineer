# Aula 2 - Programação Orientada a Objetos

> Fase 1 · TypeScript Avançado · Prof. Thiago Adriano · 1 vídeo (13:26)
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596073&c=16369) · [Código](https://github.com/FIAP/FRONTEND_TYPESCRIPT_AVANCADO)

## Em uma frase

Classe é o molde, objeto é a instância, e os quatro pilares existem para mudar uma parte sem quebrar as outras.

## Os quatro pilares

| Pilar | Ideia | No TypeScript |
|---|---|---|
| Encapsulamento | Esconder o estado e controlar o acesso | `private`, `#campo`, getters e setters |
| Abstração | Expor o essencial | `abstract class`, `interface` |
| Herança | Reaproveitar e especializar | `extends`, `super` |
| Polimorfismo | Tratar tipos diferentes pelo contrato comum | Parâmetro do tipo base |

## Os quatro juntos

Domínio usado no módulo inteiro: investimentos.

```ts
abstract class Investimento {
  #valor = 0;                                   // encapsulamento
  constructor(public readonly nome: string, valor: number) { this.valor = valor; }

  get valor() { return this.#valor; }
  set valor(novo: number) {
    if (novo <= 0) throw new Error('O valor deve ser positivo');
    this.#valor = novo;
  }
  abstract retornoAnual(): number;              // abstração
}

class Titulo extends Investimento {             // herança
  constructor(nome: string, valor: number, private taxa: number) { super(nome, valor); }
  retornoAnual() { return this.valor * this.taxa; }
}
class Imovel extends Investimento {
  constructor(nome: string, valor: number, private aluguel: number) { super(nome, valor); }
  retornoAnual() { return this.aluguel * 12; }
}

const carteira: Investimento[] = [new Titulo('Y', 1000, 0.1), new Imovel('Z', 300_000, 1500)];
for (const i of carteira) console.log(i.nome, i.retornoAnual()); // polimorfismo
// Y 100
// Z 18000
```

O laço não sabe qual classe está tratando. Uma `Acao` nova entra na lista sem mexer nele.

> **Correção:** no exemplo de encapsulamento do material, o construtor grava direto em `_valor` e aceita negativos. Aqui ele passa pelo setter, então a regra vale também na criação.

> **Complemento:** `private` do TypeScript só existe em compilação; no JavaScript gerado o campo fica acessível. `#campo` é privado de verdade.

> **Correção:** o código de polimorfismo do material está em **C#**, não em TypeScript. O exemplo acima cobre a mesma ideia.

## Classe abstrata ou interface?

- **Classe abstrata:** quando há código ou estado para compartilhar.
- **Interface:** quando só o contrato importa. Uma classe pode implementar várias.

Prefira hierarquias rasas; para combinar comportamentos, composição costuma envelhecer melhor. O professor reforça que essa base sustenta SOLID e Clean Architecture.

## Artigos de referência

**[Java OOP](https://www.w3schools.com/java/java_oop.asp)** (W3Schools)
- Contrasta com o estilo procedural e liga POO ao princípio DRY.

**[Entenda facilmente POO](https://www.dio.me/articles/entenda-facilmente-programacao-orientada-a-objeto-poo)** (R. Silva)
- Mostra os pilares com um carro: a quilometragem é protegida contra valor negativo.

**[O que é POO](https://coodesh.com/blog/dicionario/o-que-e-poo-em-programacao/)** (Coodesh)
- Verbete introdutório com definição e linguagens que suportam o paradigma.

## Para revisar

1. Qual a diferença entre `private` e `#`?
2. Quando preferir interface a classe abstrata?
3. Onde está o polimorfismo no laço da carteira?
