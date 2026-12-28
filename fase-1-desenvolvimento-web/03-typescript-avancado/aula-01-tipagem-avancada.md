# Aula 1 - Tipagem Avançada

> Fase 1 · TypeScript Avançado · Prof. Thiago Adriano · 1 vídeo (18:54)
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596072&c=16369) · [Código](https://github.com/FIAP/FRONTEND_TYPESCRIPT_AVANCADO)

## Em uma frase

Os tipos avançados servem para o compilador provar que você tratou todos os casos antes de o código rodar.

## Mapa rápido

| Recurso | Para que serve |
|---|---|
| União `A \| B` | O valor é um **ou** outro |
| Interseção `A & B` | O valor tem tudo dos dois |
| Asserção `x as T` | "Confie em mim, é T" |
| Type guard `x is T` | Provar o tipo em execução |
| `unknown` | Não sei o tipo; me obrigue a checar |
| `never` | Isto não deveria acontecer |
| Acesso indexado `T['campo']` | Reaproveitar o tipo de uma propriedade |
| Tipo mapeado `[P in keyof T]` | Derivar um tipo de outro |

## União discriminada e `never`

O padrão mais útil da aula. Um campo literal identifica cada variante, e o `never` faz o compilador reclamar quando alguém cria uma nova e esquece de tratá-la.

```ts
type Investimento =
  | { tipo: 'acao'; quantidade: number; preco: number }
  | { tipo: 'titulo'; valor: number }
  | { tipo: 'imovel'; avaliacao: number };

const nuncaDeveChegar = (x: never): never => {
  throw new Error(`Tipo não tratado: ${JSON.stringify(x)}`);
};

function patrimonio(i: Investimento): number {
  switch (i.tipo) {
    case 'acao': return i.quantidade * i.preco;
    case 'titulo': return i.valor;
    case 'imovel': return i.avaliacao;
    default: return nuncaDeveChegar(i); // erro de compilação se faltar um caso
  }
}
console.log(patrimonio({ tipo: 'acao', quantidade: 10, preco: 5 })); // 50
```

`void` é "termina sem devolver valor"; `never` é "não termina normalmente" (lança erro ou roda para sempre).

## `unknown`, guards e asserção

`any` desliga a checagem; `unknown` exige uma. É o tipo certo para resposta de API e `JSON.parse`.

```ts
type Usuario = { id: number; nome: string };

const ehUsuario = (x: unknown): x is Usuario =>
  typeof x === 'object' && x !== null &&
  'id' in x && typeof x.id === 'number' &&
  'nome' in x && typeof x.nome === 'string';

const dado: unknown = JSON.parse('{"id":1,"nome":"Ana"}');
if (ehUsuario(dado)) console.log(dado.nome.toUpperCase()); // ANA
```

> **Atenção:** `as` não converte nem valida nada, só cala o compilador. O material apresenta `+algumDado` como asserção para número, mas aquilo é **conversão** em execução, coisa diferente.

## Tipos derivados

```ts
interface Produto { id: number; nome: string; medidas: { peso: number } }

type Peso = Produto['medidas']['peso'];                      // number
type Parcial<T> = { [P in keyof T]?: T[P] };                 // igual a Partial<T>
type SoLeitura<T> = { readonly [P in keyof T]: T[P] };       // igual a Readonly<T>
type Erros<T> = { [P in keyof T]?: string };                 // erros de formulário

const peso: Peso = 2;
const edicao: Parcial<Produto> = { nome: 'Mouse' };
const erros: Erros<Produto> = { nome: 'Obrigatório' };
const fixo: SoLeitura<Produto> = { id: 1, nome: 'Mouse', medidas: { peso } };
console.log(edicao.nome, erros.nome, fixo.id); // Mouse Obrigatório 1
```

> **Complemento:** `Partial`, `Readonly`, `Pick`, `Omit` e `Record` já vêm prontos. Escreva um mapeado só quando nenhum servir.

## Três nomes parecidos

A aula escrita e o vídeo usam nomes próximos para coisas diferentes:

| Nome | O que é |
|---|---|
| Assinatura de índice `{ [k: string]: string }` | Objeto com chaves livres (o dicionário do vídeo) |
| Acesso indexado `T['nome']` | Extrair o tipo de um campo (o do texto) |
| `Map<K, V>` | Coleção em execução (o CRUD do vídeo) |
| Tipo mapeado | Transformação de tipos, só em compilação (o do texto) |

## Rodando os exemplos

O professor usa notebooks Jupyter com Deno. A alternativa simples é um arquivo `.ts` com `npx tsx arquivo.ts`.

## Artigos de referência

**[Tipagem no TypeScript](https://www.treinaweb.com.br/blog/tipagem-no-typescript)** (W. Gado)
- Arrays podem aceitar uniões: `(string | number)[]`.
- Um `type` para objetos melhora validação e autocomplete.

**[Tipagem estática e generics](https://dev.to/gabrielhsilvestre/typescript-tipagem-estatica-e-generics-3f01)** (G. Silvestre)
- Enums começam em 0, mas aceitam outro início ou strings.
- Tuplas fixam ordem, tamanho e tipos; arrays não.

**[TypeScript em notebook Jupyter](https://programadriano.medium.com/dica-r%C3%A1pida-executando-typescript-em-um-notebook-jupyter-c851ea70e910)** (T. Adriano)
- Passo a passo para usar o kernel do Deno no VS Code.

**[TypeScript: Tipagem](https://imasters.com.br/desenvolvimento/typescript-tipagem)** (T. Adriano)
- *Não resumido: a página deu erro ao abrir.*

## Para revisar

1. Por que `unknown` é melhor que `any` para dados de API?
2. Como o `never` avisa que falta um caso no `switch`?
3. O que `as` garante em execução?
