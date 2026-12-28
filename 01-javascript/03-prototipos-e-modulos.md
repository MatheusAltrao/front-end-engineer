# Protótipos, herança e módulos

## Em uma frase

`class` é uma sintaxe melhor sobre a herança por protótipos, e módulos resolveram o caos de scripts globais no HTML.

> `class`, `extends` e `import`/`export` chegaram no **ES6 (ES2015)**. Por baixo, a herança continua sendo por protótipos.

## Herança

Uma classe base guarda o que é comum e as filhas especializam. Exemplo: um repositório genérico com as operações de banco, estendido por entidade. É a base de padrões como o Active Record.

```js
class BaseDAO {
  #dados = new Map();
  constructor(tabela) { this.tabela = tabela; }
  criar(id, valor) { this.#dados.set(id, valor); }
  buscar(id) { return this.#dados.get(id); }
}
class UsuarioDAO extends BaseDAO {
  constructor() { super('usuarios'); }
}
const dao = new UsuarioDAO();
dao.criar(1, { nome: 'Ana' });
console.log(dao.tabela, dao.buscar(1)); // usuarios { nome: 'Ana' }
```

### Antes do ES6

```js
function Animal(nome) { this.nome = nome; }
Animal.prototype.falar = function () { return `${this.nome} faz barulho`; };

function Cachorro(nome) { Animal.call(this, nome); }
Cachorro.prototype = Object.create(Animal.prototype);
Cachorro.prototype.constructor = Cachorro;

console.log(new Cachorro('Rex').falar()); // Rex faz barulho
```

Propriedade privada era convenção (`_id`) ou closure. Hoje existe `#campo`.

## Cadeia de protótipos

Ao acessar uma propriedade, o motor procura no objeto e sobe a cadeia até `Object.prototype`. Heranças profundas deixam a busca mais longa e o código mais difícil de seguir.

> **Vale saber:** Campos definidos com `this.nome` no construtor ficam no próprio objeto. Quem sobe a cadeia são principalmente os **métodos**. O motivo maior para evitar hierarquias fundas costuma ser o acoplamento, e a alternativa é composição.

## Módulos

**Antes:** várias tags `<script>`, com três problemas.

1. A ordem importava; esquecer um arquivo quebrava a tela.
2. Tudo caía no escopo global (`window`), com nomes em conflito.
3. Dezenas de requisições para carregar a página.

**Empacotadores** envolvem cada arquivo em uma função, isolando o escopo, e geram um build. O custo é configuração, aprendizado por ferramenta e bundles grandes, que depois precisam ser divididos.

**Módulos nativos:** `<script type="module" src="main.js">` faz o navegador resolver a árvore de `import`. No Node, `"type": "module"` no `package.json`.

```html
<script type="module">
  import { somar } from './matematica.js';
  botao.onclick = async () => {
    const { gerarPdf } = await import('./pdf.js'); // só quando precisar
    gerarPdf(somar(1, 2));
  };
</script>
```

Em projeto pequeno, HTML com módulos nativos pode bastar, sem bundler.

## Para revisar

1. O que `extends` faz com o `prototype`?
2. Que problemas de `<script>` os módulos eliminam?
3. Quando usar `import()` dinâmico?

## Para aprofundar

- [Herança e cadeia de protótipos](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain)
- [Módulos JavaScript](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Guide/Modules)
- [Classes](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Classes)

**[JavaScript Modules](https://medium.com/cstech/javascript-modules-e3ef549a9e33)** (O. Özmen, 2023)

| Formato | Onde | Sintaxe |
|---|---|---|
| CommonJS | Node, síncrono | `require` / `module.exports` |
| AMD | Navegador, assíncrono (RequireJS) | `define` |
| UMD | Os dois ambientes | Detecta o ambiente |
| ES Modules | Padrão da linguagem | `import` / `export` |

**[15 JavaScript concepts](https://madasamy.medium.com/15-javascript-concepts-that-every-nodejs-programmer-must-to-know-6894f5157cb7)** (M. Madasamy, 2018)
- Métodos no `prototype` são compartilhados pelas instâncias, sem duplicar função na memória.
- Revisa também IIFE, memoização, `call`/`apply`/`bind`, `async` e `defer`.

**[A herança prototípica em JavaScript](https://ricardo-reis.medium.com/a-heran%C3%A7a-protot%C3%ADpica-em-javascript-a36a258a9e1c)** (R. Reis, 2020)

---

← [Closures e programação funcional](02-closures-e-funcoes.md) · [Índice](../README.md) · [Map, Set e decorators](04-map-set-e-decorators.md) →
