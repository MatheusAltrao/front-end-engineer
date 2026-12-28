# Inversão de controle e injeção de dependência

## Em uma frase

Uma classe não deve criar o que ela usa; deve receber pronto.

## Quem é quem

| Termo | O que é |
|---|---|
| Acoplamento | Mudar B obriga a mudar A |
| Inversão de Controle (IoC) | O **princípio**: quem decide a criação é alguém de fora |
| Injeção de Dependência (DI) | A **técnica** mais comum para aplicar IoC |
| Container | Ferramenta que registra e monta as dependências |

DI não exige container. Passar pelo construtor já é injeção.

## Antes e depois

O problema é o `new` dentro da classe: `private repo = new RepositorioSql()`. Se o repositório ganhar um parâmetro no construtor, todo lugar que o cria precisa mudar, e testar sem banco fica difícil.

```ts
interface Imovel { nome: string; valor: number }
interface Repositorio { salvar(i: Imovel): void }

class ImovelService {
  constructor(private readonly repo: Repositorio) {} // recebe a abstração
  cadastrar(i: Imovel) {
    if (i.valor <= 0) throw new Error('Valor inválido');
    this.repo.salvar(i);
  }
}

// No teste, um objeto simples substitui o banco:
const salvos: Imovel[] = [];
new ImovelService({ salvar: (i) => void salvos.push(i) }).cadastrar({ nome: 'Ap', valor: 1 });
console.log(salvos.length); // 1
```

## Um container feito à mão

Montar um com `Map` mostra que não há mágica: registrar uma fábrica e resolver pelo nome.

```ts
class Container {
  private fabricas = new Map<string, () => unknown>();
  registrar<T>(token: string, fabrica: () => T) { this.fabricas.set(token, fabrica); }
  resolver<T>(token: string): T {
    const fabrica = this.fabricas.get(token);
    if (!fabrica) throw new Error(`Não registrado: ${token}`);
    return fabrica() as T;
  }
}

interface Mensageiro { enviar(para: string): string }
const c = new Container();
c.registrar<Mensageiro>('Mensageiro', () => ({ enviar: (p) => `email para ${p}` }));
console.log(c.resolver<Mensageiro>('Mensageiro').enviar('ana')); // email para ana
```

Trocar e-mail por SMS vira uma mudança no registro, não em quem usa.

## Em projeto real

Uma biblioteca comum é a **tsyringe**, com `@injectable()`, `@inject('Token')` e `container.register`. Ela depende de `reflect-metadata` e das flags de decorators no `tsconfig`.

O token é uma string porque interfaces não existem em execução.

> **Vale saber:** Em React, passar por props ou Context cumpre o mesmo papel; no Vue, `provide`/`inject`. Container completo faz mais sentido em NestJS, Angular ou back-ends grandes. Em app pequeno, injete pelo construtor ou por parâmetro.

## Para revisar

1. IoC e DI são a mesma coisa?
2. Dá para fazer DI sem container?
3. Por que o token não pode ser a interface?

## Para aprofundar

- [Inversion of Control Containers (Martin Fowler)](https://martinfowler.com/articles/injection.html)
- [tsyringe](https://github.com/microsoft/tsyringe)

**[.NET: Injeção de dependência](https://programadriano.medium.com/net-inje%C3%A7%C3%A3o-de-depend%C3%AAncia-c7475a93b5cb)** (T. Adriano)

| Ciclo de vida | Instâncias |
|---|---|
| Singleton | Uma para a aplicação toda |
| Scoped | Uma por requisição |
| Transient | Uma a cada pedido |

**[IoC com TypeScript](https://medium.com/xp-inc/ioc-ivers%C3%A3o-de-controle-bd13c84d5560)** (T. Adriano)
- Compara a versão acoplada e a refatorada de um serviço de notícias.

**[Inversão de Controle x Injeção de Dependência](https://www.devmedia.com.br/inversao-de-controle-x-injecao-de-dependencia/18763)** (DevMedia)
- Uma venda que cria o próprio log mostra como o acoplamento atrapalha o uso de mocks.

---

← [Interfaces e generics](03-interfaces-e-generics.md) · [Índice](../README.md) · [SOLID com senso crítico](05-solid.md) →
