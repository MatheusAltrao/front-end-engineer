# Map, Set e decorators

## Em uma frase

Empacotadores e transpiladores deixam usar hoje o JavaScript de amanhã. `Map` e `Set` resolvem buscas e duplicatas que custariam caro com arrays.

## Empacotador x transpilador

| | Faz | Exemplo |
|---|---|---|
| Empacotador | Junta, divide e otimiza arquivos; roda plugins | Webpack |
| Transpilador | Converte sintaxe nova em sintaxe que navegadores antigos entendem | Babel, TypeScript |

- A especificação sai da ECMA, mas cada navegador implementa no seu ritmo. Confira o suporte antes de usar.
- Consulte o [Can I Use](https://caniuse.com) antes de usar algo recente.
- Hot reload é um plugin: troca o código sem recarregar a página.

> **Atenção:** Código minificado só dificulta a leitura. Nunca trate como segurança nem deixe segredos no front-end.

## Decorators

Função aplicada com `@` a uma classe ou membro para acrescentar comportamento sem sujar a regra de negócio. No NestJS, `@Get('rota')` registra a rota; no Angular, `@Component` liga template e estilo à classe.

Sem suporte nativo amplo, dependem de transpilação. TypeScript é o caminho mais comum.

```ts
function log(_alvo: object, chave: string, descritor: PropertyDescriptor) {
  const original = descritor.value;
  descritor.value = function (this: unknown, ...args: unknown[]) {
    console.log(`${chave} chamado`, args);
    return original.apply(this, args);
  };
}

class Calculadora {
  @log // requer "experimentalDecorators": true
  somar(a: number, b: number) { return a + b; }
}
```

> **Vale saber:** O TypeScript 5 também aceita os decorators no formato da proposta do TC39, com assinatura diferente (`valor, contexto`). NestJS e Angular nasceram no formato experimental, acima.

## Map

Chave e valor, com chave de qualquer tipo. Caso típico: cruzar milhares de pedidos com seus clientes pelo ID. Com `find` dentro do laço, cada pedido percorre a lista de clientes; com `Map`, o acesso é direto.

```js
const regras = [{ cnpj: 'A', horas: 44 }, { cnpj: 'B', horas: 40 }];
const funcionarios = [{ nome: 'Ana', cnpj: 'B' }, { nome: 'Rui', cnpj: 'A' }];

const regrasPorCnpj = new Map(regras.map((r) => [r.cnpj, r]));
const comHoras = funcionarios.map((f) => ({ ...f, horas: regrasPorCnpj.get(f.cnpj)?.horas }));
console.log(comHoras[0].horas); // 40
```

> **Custo:** `find` é **O(n)**; dentro do laço, vira O(n × m). Com `Map`, fica O(n + m).

## Set

Valores únicos.

```js
const nomes = ['Ana', 'Rui', 'Ana'];
console.log([...new Set(nomes)].length); // 2
console.log(new Set([{ id: 1 }, { id: 1 }]).size); // 2: objetos comparam por referência
```

## WeakMap e WeakSet

As chaves (WeakMap) ou os valores (WeakSet) são objetos com referência fraca: se nada mais aponta para eles, o garbage collector pode limpar. Em troca, não há `size` nem iteração. Bom uso: metadados ou cache ligados a um objeto ou nó do DOM.

```js
const cache = new WeakMap();
const usuario = { id: 1 };
cache.set(usuario, 'dados calculados');
console.log(cache.has(usuario)); // true
```

> **Erro comum:** Usar strings ou números como chave. `WeakMap` e `WeakSet` trabalham com **objetos**.

| Preciso de | Uso |
|---|---|
| Buscar por chave muitas vezes | `Map` |
| Remover duplicatas de primitivos | `Set` |
| Associar dado a objeto sem prender memória | `WeakMap` |
| Marcar objetos já visitados | `WeakSet` |

## Para revisar

1. Empacotador e transpilador: quem faz o quê?
2. Por que `new Set` não remove objetos iguais?
3. Por que um `WeakMap` não pode ser iterado?

## Para aprofundar

- [Map](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Map)
- [Set](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Set)
- [Proposta de decorators no TC39](https://github.com/tc39/proposal-decorators)

**[Limpando seu código com decorators](https://medium.com/nossa-coletividad/limpando-seu-c%C3%B3digo-javascript-com-decorators-2aff8b768a25)** (E. Rabelo, 2017)
- Encapsula um `setTimeout` repetido em um decorator configurável (*decorator factory*).
- O decorator recebe alvo, chave e descritor, e troca o método original.

**[Introdução ao webpack 2](https://medium.com/tableless/introdu%C3%A7%C3%A3o-ao-webpack-2-39e4c97d5b8c)** (R. Rabelo, 2016)
- Conceitos que seguem válidos: `entry`, `output`, *loaders* e árvore de dependências.
- A configuração está datada; confira a documentação atual.

---

← [Protótipos, herança e módulos](03-prototipos-e-modulos.md) · [Índice](../README.md) · [Proxy, Reflect e memória](05-proxy-reflect-e-memoria.md) →
