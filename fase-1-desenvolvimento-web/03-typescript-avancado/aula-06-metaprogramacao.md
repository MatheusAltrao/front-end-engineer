# Aula 6 - Metaprogramação

> Fase 1 · TypeScript Avançado · Prof. Thiago Adriano · 1 vídeo (08:58)
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596077&c=16369) · [Código](https://github.com/FIAP/FRONTEND_TYPESCRIPT_AVANCADO)

## Em uma frase

Metaprogramação é código que altera código. No TypeScript, aparece principalmente como decorators.

## Onde você já viu

`@Component` e `@Input` no Angular; `@Controller` e `@Get` no NestJS. Servem para o que atravessa o sistema (log, validação, medição, injeção) sem misturar com a regra de negócio.

## Anatomia (formato experimental, o da aula)

| Parâmetro | Em um método |
|---|---|
| `target` | O protótipo da classe, ou a própria classe se o método for estático |
| `propertyKey` | O nome do membro |
| `descriptor` | O descritor; `descriptor.value` é a função original |

Para receber argumentos, use uma *factory*: uma função que devolve o decorator. O exemplo do vídeo valida um valor mínimo de investimento:

```ts
function minimo(valorMinimo: number) {
  return (_alvo: object, chave: string, d: PropertyDescriptor) => {
    const original = d.value;
    d.value = function (this: unknown, valor: number) {
      if (valor < valorMinimo) throw new Error(`${chave}: mínimo de ${valorMinimo}`);
      return original.call(this, valor);
    };
  };
}

class Acao {
  @minimo(5000)
  investir(valor: number) { return `investido ${valor}`; }
}

console.log(new Acao().investir(6000)); // investido 6000
try { new Acao().investir(3000); } catch (e) { console.log((e as Error).message); }
// investir: mínimo de 5000
```

Cuidados ao embrulhar um método:

- Use `function` e repasse o `this`; com arrow function ele se perde.
- Devolva o resultado do original.
- Se o método for assíncrono, medir o tempo exige aguardar a Promise. O `measureTime` do material mede só até ela ser criada.

## Configuração

```json
{ "compilerOptions": { "experimentalDecorators": true, "emitDecoratorMetadata": true } }
```

> **Correção:** o vídeo dá a entender que as duas flags são obrigatórias. Para decorators nesse formato basta a primeira. A segunda grava os tipos para bibliotecas de injeção que usam `reflect-metadata`.

> **Correção:** o texto diz que o TypeScript acessa tipos em execução por natureza. Não: os tipos são **apagados** na compilação. O que existe é o pouco que `emitDecoratorMetadata` grava.

> **Complemento:** desde o TypeScript 5.0 há os decorators no padrão do TC39, sem flag e com assinatura `(valor, contexto)`. Os dois formatos não são compatíveis; siga o que o seu framework exige.

## Vale a pena?

| A favor | Contra |
|---|---|
| Remove repetição | Comportamento escondido, difícil de depurar |
| Regra de negócio mais limpa | Custo na inicialização |
| Uso declarativo | Depende de configuração e versão |

Regra prática: use os do framework à vontade; crie os seus só para algo repetido em muitos lugares. Para um caso isolado, uma função que envolve outra resolve.

## Artigos de referência

**[Parte 1: descriptors](https://medium.com/@danduh/metaprogramming-javascript-typescript-part-1-descriptors-bc443d048fe9)** (D. Ostrovski, 2019)
- Todo membro tem `value`, `writable`, `enumerable` e `configurable`.
- Para travar de fato uma propriedade, `writable: false` precisa vir com `configurable: false`.

**[Parte 2: decorators](https://medium.com/@danduh/metaprogramming-in-javascript-typescript-part-2-decorators-164eed3770b6)** (D. Ostrovski, 2022)
- Exemplos prontos: aviso de método obsoleto, log e cronômetro.

**[Parte 3: injeção de dependência](https://medium.com/@danduh/metaprogramming-in-javascript-typescript-part-3-dependency-injection-80c16583ee2d)** (D. Ostrovski)
- *Não resumido: o texto não carregou.*

## Para revisar

1. Para que serve uma decorator factory?
2. Por que não usar arrow function em `descriptor.value`?
3. Quando `emitDecoratorMetadata` é necessário?
