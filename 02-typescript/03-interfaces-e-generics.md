# Interfaces e generics

## Em uma frase

Interface diz **o que** algo precisa oferecer; generic permite escrever uma vez e usar com vários tipos sem perder a checagem.

## Interfaces

Um contrato sem implementação. Quem usa `implements` é obrigado a cumprir tudo; se faltar um método, não compila.

```ts
interface Notificador { enviar(mensagem: string): string }

class Email implements Notificador { enviar(m: string) { return `email: ${m}`; } }
class Sms implements Notificador { enviar(m: string) { return `sms: ${m}`; } }

const canais: Notificador[] = [new Email(), new Sms(), { enviar: (m) => `push: ${m}` }];
canais.forEach((c) => console.log(c.enviar('oi')));
// email: oi
// sms: oi
// push: oi
```

O terceiro item nem é classe. O TypeScript é **estrutural**: vale o formato, não o nome nem a herança.

> **Vale saber:** Interfaces somem na compilação. Não dá para fazer `x instanceof Notificador`; em execução, use um type guard.

### `interface` ou `type`?

| | `interface` | `type` |
|---|---|---|
| Formato de objeto | Sim | Sim |
| União, tupla, mapeado | Não | Sim |
| Declarar de novo e somar campos | Sim | Não |

Escolha uma convenção no time e siga.

## Generics

`T` é um parâmetro de tipo, preenchido no uso e quase sempre inferido. `Array<T>`, `Map<K, V>` e `Promise<T>` funcionam assim.

O caso mais comum no front-end: o envelope de resposta de uma API, em que só `data` muda.

```ts
interface Pagina<T> { data: T[]; total: number; pagina: number }

const paginar = <T>(itens: T[], pagina: number, tamanho: number): Pagina<T> => ({
  data: itens.slice((pagina - 1) * tamanho, pagina * tamanho),
  total: itens.length,
  pagina,
});
console.log(paginar(['a', 'b', 'c'], 2, 2)); // { data: [ 'c' ], total: 3, pagina: 2 }
```

### Restrições com `extends`

Sem restrição, nada se sabe sobre `T`. Com ela, dá para usar o que o contrato garante.

```ts
class Repositorio<T extends { id: number }> {
  private itens = new Map<number, T>();
  salvar(item: T) { this.itens.set(item.id, item); }
  buscar(id: number): T | undefined { return this.itens.get(id); }
}
const acoes = new Repositorio<{ id: number; ticker: string }>();
acoes.salvar({ id: 1, ticker: 'ABCD3' });
console.log(acoes.buscar(1)?.ticker); // ABCD3

const campo = <T, K extends keyof T>(obj: T, chave: K): T[K] => obj[chave];
console.log(campo({ nome: 'Ana', idade: 30 }, 'idade')); // 30
```

> **Dica:** Se `T` aparece uma vez só na assinatura, provavelmente você não precisa de generic.

## Para revisar

1. Por que um objeto literal pode ser um `Notificador`?
2. O que muda com `T extends { id: number }`?
3. Quando usar `type` em vez de `interface`?

## Para aprofundar

- [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)

**[TypeScript: Generics](https://medium.com/xp-inc/typescript-generics-8d34c16043ee)** (T. Adriano)
- Usa a própria interface de `Array` para explicar o `T`.

**[TypeScript: Interfaces](https://medium.com/xp-inc/typescript-interfaces-9ef875cf046b)** (T. Adriano)
- `typeof` também evita repetir tipos; `?` marca campos e métodos opcionais.
- Interfaces estendem outras com `extends`.

**[Basic generics](https://www.w3schools.com/typescript/typescript_basic_generics.php)** (W3Schools)
- Generics aceitam valor padrão: `<T = string>`.

---

← [Orientação a objetos](02-orientacao-a-objetos.md) · [Índice](../README.md) · [Inversão de controle e injeção de dependência](04-injecao-de-dependencia.md) →
