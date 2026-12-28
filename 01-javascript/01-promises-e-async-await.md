# Promises, async/await e event loop

## Em uma frase

O JavaScript tem uma thread só, mas não trava porque delega as esperas ao ambiente e recebe os resultados por filas. Promises e `async/await` são a forma legível de lidar com isso.

## Event loop

| Peça | Papel |
|---|---|
| Memory heap | Onde ficam os dados alocados |
| Call stack | O que está sendo executado agora |
| Web APIs | Fetch, timers, eventos de DOM: trabalho feito fora da thread do JS |
| Callback queue | Callbacks prontos, esperando a vez |
| Event loop | Move da fila para a stack quando ela esvazia |

Pense no event loop como um atendente de balcão: ele só chama a próxima senha quando termina o atendimento atual. Por isso o tempo do `setTimeout` é um mínimo, não uma garantia.

```js
console.log('1');
setTimeout(() => console.log('4 (fila de tarefas)'), 0);
Promise.resolve().then(() => console.log('3 (microtask)'));
console.log('2');
// 1, 2, 3, 4
```

> **Vale saber:** Não existe uma fila só. Callbacks de Promise vão para a fila de *microtasks* (Job Queue), que é esvaziada antes da próxima tarefa comum.

## Do callback ao callback hell

Callback é a função entregue para rodar quando algo terminar. O problema aparece quando cada passo depende do anterior (renovar token, buscar saldo, buscar transações): o código se aninha, fica difícil de ler, de testar e de tratar erro.

## Promises

Um objeto que representa um resultado futuro. Estados: `pending`, `fulfilled` e `rejected`.

- `.then()` sempre devolve uma nova Promise, por isso dá para encadear.
- Um único `.catch()` no fim captura a falha de qualquer etapa.
- Encadear `.then()` dentro de `.then()` recria o problema: é o "promise hell".

> **Erro comum:** Tentar ler o estado com `.status` na Promise. Não dá: o estado é interno. O campo `status` existe só nos objetos devolvidos por `Promise.allSettled`.

### Qual combinador usar

| Método | Resolve quando | Use para |
|---|---|---|
| `Promise.all` | Todas dão certo; rejeita na primeira falha | Preciso de todos os valores (somar dois estoques) |
| `Promise.allSettled` | Todas terminam, com sucesso ou não | Importação em lote: reenviar só o que falhou |
| `Promise.race` | A primeira termina, mesmo com erro | Timeout |
| `Promise.any` | A primeira dá **certo** | Vários provedores, fico com o mais rápido |

O exemplo que justifica o `allSettled`: de 10 cadastros, 8 são salvos e 2 falham. Com `Promise.all` a tela entende que tudo falhou, o usuário clica de novo e os 8 ficam duplicados.

```js
const buscaDeposito = async (id) => {
  if (id === 3) throw new Error('API fora do ar');
  return { id, itens: id * 10 };
};

const [d1, d2] = await Promise.all([buscaDeposito(1), buscaDeposito(2)]);
console.log(d1.itens + d2.itens); // 30

const resultados = await Promise.allSettled([1, 2, 3].map(buscaDeposito));
const ok = resultados.filter((r) => r.status === 'fulfilled').map((r) => r.value);
const falhas = resultados.filter((r) => r.status === 'rejected');
console.log(ok.length, falhas.length); // 2 1
```

## Async/await

- `async` faz a função sempre devolver uma Promise.
- `await` pausa **aquela função**, não a thread.
- Dois `await` seguidos rodam em série. Se as chamadas são independentes, use `Promise.all`.
- Erros viram exceção: trate com `try/catch`.

> **Vale saber:** `await` não vive só dentro de função `async`. Em ES Modules já existe *top-level await*.

## Cuidado: disparar mil chamadas de uma vez

Criar 1.000 Promises juntas pressiona memória, rede e API. A solução é processar em lotes: um pouco mais lento, bem mais estável.

```js
async function emLotes(itens, tamanho, tarefa) {
  const saida = [];
  for (let i = 0; i < itens.length; i += tamanho) {
    const lote = itens.slice(i, i + tamanho);
    saida.push(...(await Promise.all(lote.map(tarefa))));
  }
  return saida;
}

const ids = Array.from({ length: 1000 }, (_, i) => i);
const total = await emLotes(ids, 100, async (id) => id);
console.log(total.length); // 1000
```

## Para revisar

1. Por que `setTimeout(fn, 0)` não roda imediatamente?
2. Quando `Promise.all` é a escolha errada?
3. Qual a diferença entre `race` e `any`?

## Para aprofundar

- [Event loop](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Execution_model)
- [Usando Promises](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Guide/Using_promises)
- [Microtasks em detalhe](https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide)

**[Como o JavaScript funciona: o event loop](https://medium.com/reactbrasil/como-o-javascript-funciona-o-event-loop-e-o-surgimento-da-programa%C3%A7%C3%A3o-ass%C3%ADncrona-5-maneiras-de-18d0b8d6849a)** (R. Oliveira, 2019)

- O event loop pertence ao ambiente (navegador, Node), não à engine.
- A Job Queue do ES6 dá prioridade às Promises sobre as tarefas comuns.
- `async/await` melhora também a depuração, além da leitura.

---

[Índice](../README.md) · [Closures e programação funcional](02-closures-e-funcoes.md) →
