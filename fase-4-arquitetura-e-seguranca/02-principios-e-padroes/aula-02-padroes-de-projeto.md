# Aula 2 - Explorando Padrões de Projeto em Front-end

> Fase 4 · Princípios e Padrões de Arquitetura em Frontend · Prof. Vinicios Neves · 5 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=647972&c=17474)

## Em uma frase

Padrão é uma solução conhecida, com nome, problema, solução e **consequências**. Use quando o problema existir.

## Observer

Um avisa, vários reagem. É a base de eventos do DOM, stores e signals.

```ts
type Ouvinte<T> = (estado: T) => void

export function criarStore<T extends object>(inicial: T) {
  let estado = inicial
  const ouvintes = new Set<Ouvinte<T>>()
  return {
    ler: () => estado,
    mudar(parte: Partial<T>) {
      estado = { ...estado, ...parte }
      ouvintes.forEach((o) => o(estado))
    },
    assinar(ouvinte: Ouvinte<T>) {
      ouvintes.add(ouvinte)
      return () => void ouvintes.delete(ouvinte)
    },
  }
}

const carrinho = criarStore({ itens: 0 })
const parar = carrinho.assinar((c) => console.log(`Itens: ${c.itens}`))
carrinho.mudar({ itens: 1 })
parar()
carrinho.mudar({ itens: 2 }) // ninguém ouve
```

> **Correção:** o exemplo do texto não oferece como **cancelar** a inscrição, o que causa vazamento de memória.

## Singleton

Uma única instância, como o cliente HTTP com interceptor. No vídeo, criar um segundo cliente faz chamadas saírem **sem** o interceptor.

Em JavaScript, exportar um objeto de um módulo já basta:

```ts
export const config = Object.freeze({ api: '/api', tentativas: 3 })
```

> **Atenção:** em servidor (SSR), um singleton é **compartilhado entre usuários**. Nunca guarde nele sessão ou dados pessoais. Também dificulta testes: prefira receber a dependência por parâmetro.

## Strategy

Troca a regra sem `if` espalhado: desconto por cupom, categoria ou campanha.

```ts
type Regra = (valor: string) => string | null

const obrigatorio: Regra = (v) => (v.trim() ? null : 'Campo obrigatório')
const email: Regra = (v) => (/^\S+@\S+\.\S+$/.test(v) ? null : 'E-mail inválido')

export function validar(valor: string, regras: Regra[]) {
  for (const regra of regras) {
    const erro = regra(valor)
    if (erro) return erro
  }
  return null
}

console.log(validar('teste', [obrigatorio, email])) // E-mail inválido
console.log(validar('a@b.com', [obrigatorio, email])) // null
```

> **Correção:** a expressão do texto perdeu as barras (`/^S+@S+.S+$/`) e recusaria e-mails válidos.

## Decorator

Acrescenta algo por fora, sem mudar o original. A analogia do vídeo é a pizza: base mais ingredientes. No front-end: interceptor, função que envolve outra, componente que envolve outro.

> **Correção:** no exemplo do texto, o estilo vai para uma `div` ao redor, e o botão **não** fica verde. Para variações visuais, use uma prop `variant`. Em React, hooks substituíram a maioria dos componentes de alta ordem.

## Composite

Trata item e grupo do mesmo modo: menu com submenus, árvore de pastas. Em React é um componente que chama a si mesmo.

## Quando não usar

Três linhas claras valem mais que um padrão. Se você precisa explicar o padrão antes do código, talvez seja cedo.

## Leitura indicada (não resumida)

- Martin Fowler, *Patterns of Enterprise Application Architecture*

## Para revisar

1. Que padrão está por trás do `addEventListener`?
2. Qual o perigo do Singleton no servidor?
3. Que `if` do seu projeto viraria uma Strategy?
