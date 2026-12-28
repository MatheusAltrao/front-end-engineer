# Aula 5 - Proxy, Reflect e Gerenciamento de Memória

> Fase 1 · JavaScript Avançado · Prof. Israel · 2 vídeos (11:22 e 8:11)
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596049&c=16369)

## Em uma frase

O garbage collector só limpa o que ninguém alcança, então vazamento é quase sempre uma referência esquecida. `Proxy` e `Reflect` interceptam operações em objetos.

## Alocação de memória

- **Manual** (C): `malloc` reserva e `free` devolve. Mais controle, mais trabalho e mais erro.
- **Automática**: a linguagem aloca e um coletor libera. No JavaScript o tamanho só é conhecido em execução.

Por que se importar: o usuário pode ter um celular com 1 GB dividido com o sistema e outras abas.

## Garbage collector

| Algoritmo | Critério | Limite |
|---|---|---|
| Contagem de referências | Ninguém aponta para o objeto | Falha em ciclos (aula ↔ aluno) |
| Mark-and-sweep | O objeto não é alcançável a partir das raízes | Usado pelos navegadores modernos |

Etapas do mark-and-sweep: partir das raízes (como `window`), marcar tudo o que é alcançável e varrer o resto.

> **Correção:** no vídeo, a marcação é descrita ao contrário. O algoritmo marca o que está **vivo**; o que ficou sem marca é limpo.

## Vazamentos comuns

| Causa | Como evitar |
|---|---|
| Variável global, inclusive acidental | `'use strict'`, módulos, `const`/`let` |
| `setInterval` esquecido, que prende o que usa | `clearInterval` |
| Listener em elemento que saiu da tela | `removeEventListener` ou `AbortController` |
| Closure ou variável presa a nó removido (artigo) | Soltar a referência |

No React, isso é a função de limpeza do `useEffect`; no Vue, o `onUnmounted`; no Angular, o `ngOnDestroy`.

```js
const alvo = new EventTarget();
const controle = new AbortController();
let cliques = 0;
alvo.addEventListener('click', () => cliques++, { signal: controle.signal });

alvo.dispatchEvent(new Event('click'));
controle.abort(); // remove todos os listeners ligados ao signal
alvo.dispatchEvent(new Event('click'));
console.log(cliques); // 1
```

## DevTools

- **Performance:** onde o tempo é gasto (scripting, renderização).
- **Memory:** snapshots do heap. Tire um antes e outro depois de repetir uma ação e compare.
- **Network** e simulação de CPU lenta: teste como se fosse um aparelho modesto.

## Proxy

Envolve um objeto e intercepta operações com armadilhas (*traps*) como `get` e `set`.

```js
const aluno = { nome: 'Israel' };
const alunoProxy = new Proxy(aluno, {
  get: (alvo, prop, receptor) =>
    prop in alvo ? Reflect.get(alvo, prop, receptor) : 'propriedade não definida',
});
console.log(alunoProxy.nome);      // Israel
console.log(alunoProxy.sobrenome); // propriedade não definida
```

O uso que importa é a **reatividade**: o `set` altera o modelo e dispara a renderização, sem o modelo conhecer a tela.

```js
const reativo = (objeto, aoMudar) =>
  new Proxy(objeto, {
    set(alvo, prop, valor, receptor) {
      const ok = Reflect.set(alvo, prop, valor, receptor);
      aoMudar(prop, valor);
      return ok;
    },
  });

const estado = reativo({ total: 0 }, (p, v) => console.log(`render ${p}=${v}`));
estado.total = 10; // render total=10
```

> **Complemento:** é a base da reatividade do Vue 3. O professor supõe que React e Angular façam algo parecido, mas o React se baseia em `setState`/hooks e não observa o objeto.

## Reflect

Versão em função das operações da linguagem: `Reflect.get`, `set`, `has`, `deleteProperty`, `ownKeys`. Dentro de uma trap, repassa a operação original de forma correta.

> **Correção:** o material diz que essas APIs acessam propriedades privadas. Vale para reflexão em Java. Em JavaScript, campos `#privados` **não** são acessíveis por `Proxy` nem `Reflect`.

Use mais em bibliotecas do que em código de aplicação.

## Artigos de referência

**[Gerenciamento de memória e 4 vazamentos comuns](https://medium.com/reactbrasil/como-o-javascript-funciona-gerenciamento-de-mem%C3%B3ria-como-lidar-com-4-vazamentos-comuns-de-5cfa341b9e39)** (R. Oliveira, 2019)
- Ciclo: alocar, usar, liberar. Objetos vão para o heap.
- O momento da coleta não é previsível.

**[Proxy and Reflect: reactivity](https://medium.com/@leivadiazjulio/proxies-and-reflect-in-javascript-essential-elements-for-implementing-reactivity-1711f4c3ba7d)** (J. Leiva, 2023)
- Monta um `watch` com `Proxy` para detectar a mudança e `Map` para guardar as reações por propriedade.

## Para revisar

1. Por que um ciclo de referências não é problema no mark-and-sweep?
2. Cite três fontes de vazamento em uma SPA.
3. Por que usar `Reflect.set` em vez de `alvo[prop] = valor` na trap?
