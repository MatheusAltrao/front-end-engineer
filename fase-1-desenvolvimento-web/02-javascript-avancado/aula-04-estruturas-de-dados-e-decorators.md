# Aula 4 - Novas Estruturas de Dados e Decorators

> Fase 1 · JavaScript Avançado · Prof. Israel · 2 vídeos (14:16 e 9:19)
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596048&c=16369)

## Em uma frase

Empacotadores e transpiladores deixam usar hoje o JavaScript de amanhã. `Map` e `Set` resolvem buscas e duplicatas que custariam caro com arrays.

## Empacotador x transpilador

| | Faz | Exemplo |
|---|---|---|
| Empacotador | Junta, divide e otimiza arquivos; roda plugins | Webpack |
| Transpilador | Converte sintaxe nova em sintaxe que navegadores antigos entendem | Babel, TypeScript |

- A especificação sai da ECMA, mas cada navegador implementa no seu ritmo. O Safari é o exemplo de dor do professor.
- Consulte o [Can I Use](https://caniuse.com) antes de usar algo recente.
- Hot reload é um plugin: troca o código sem recarregar a página.

> **Atenção:** a aula cita o código minificado como vantagem para o usuário não ler a fonte. Isso só dificulta a leitura. Nunca trate como segurança nem deixe segredos no front-end.

## Decorators

Função aplicada com `@` a uma classe ou membro para acrescentar comportamento sem sujar a regra de negócio. No NestJS, `@Get('rota')` registra a rota; no Angular, `@Component` liga template e estilo à classe.

Sem suporte nativo na época da aula, dependem de transpilação. TypeScript é o caminho mais comum.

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

> **Complemento:** o TypeScript 5 também aceita os decorators no formato da proposta do TC39, com assinatura diferente (`valor, contexto`). NestJS e Angular nasceram no formato experimental, acima.

## Map

Chave e valor, com chave de qualquer tipo. O caso da aula: aplicar regras trabalhistas a funcionários buscando pelo CNPJ da empresa. Com `find` dentro do laço, cada funcionário percorre a lista de regras; com `Map`, o acesso é direto.

```js
const regras = [{ cnpj: 'A', horas: 44 }, { cnpj: 'B', horas: 40 }];
const funcionarios = [{ nome: 'Ana', cnpj: 'B' }, { nome: 'Rui', cnpj: 'A' }];

const regrasPorCnpj = new Map(regras.map((r) => [r.cnpj, r]));
const comHoras = funcionarios.map((f) => ({ ...f, horas: regrasPorCnpj.get(f.cnpj)?.horas }));
console.log(comHoras[0].horas); // 40
```

> **Correção:** o vídeo chama o `find` de operação "log de n". Ele é **O(n)**; dentro do laço, vira O(n × m). Com `Map`, fica O(n + m).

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

> **Correção:** o vídeo sugere que `WeakSet` recebe um array qualquer e que `WeakMap` recebe "campo e chaves". Ambos trabalham com **objetos** como chave ou valor, não com strings ou números.

| Preciso de | Uso |
|---|---|
| Buscar por chave muitas vezes | `Map` |
| Remover duplicatas de primitivos | `Set` |
| Associar dado a objeto sem prender memória | `WeakMap` |
| Marcar objetos já visitados | `WeakSet` |

## Artigos de referência

**[Limpando seu código com decorators](https://medium.com/nossa-coletividad/limpando-seu-c%C3%B3digo-javascript-com-decorators-2aff8b768a25)** (E. Rabelo, 2017)
- Encapsula um `setTimeout` repetido em um decorator configurável (*decorator factory*).
- O decorator recebe alvo, chave e descritor, e troca o método original.

**[Introdução ao webpack 2](https://medium.com/tableless/introdu%C3%A7%C3%A3o-ao-webpack-2-39e4c97d5b8c)** (R. Rabelo, 2016)
- Conceitos que seguem válidos: `entry`, `output`, *loaders* e árvore de dependências.
- A configuração está datada; confira a documentação atual.

## Para revisar

1. Empacotador e transpilador: quem faz o quê?
2. Por que `new Set` não remove objetos iguais?
3. Por que um `WeakMap` não pode ser iterado?
