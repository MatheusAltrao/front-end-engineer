# Padrões de projeto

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

> **Erro comum:** Não oferecer como **cancelar** a inscrição, o que causa vazamento de memória.

## Singleton

Uma única instância, como o cliente HTTP com interceptor. Criar um segundo cliente faz chamadas saírem **sem** o interceptor.

Em JavaScript, exportar um objeto de um módulo já basta:

```ts
export const config = Object.freeze({ api: '/api', tentativas: 3 })
```

> **Atenção:** Em servidor (SSR), um singleton é **compartilhado entre usuários**. Nunca guarde nele sessão ou dados pessoais. Também dificulta testes: prefira receber a dependência por parâmetro.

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

> **Atenção:** Ao copiar expressões regulares, confira as barras. `/^S+@S+.S+$/`, sem `\`, recusa e-mails válidos.

## Decorator

Acrescenta algo por fora, sem mudar o original. É como a capa do celular: protege sem mudar o aparelho. No front-end: interceptor, função que envolve outra, componente que envolve outro.

> **Atenção:** Para variações visuais, use uma prop `variant` em vez de envolver em outra `div`: o estilo iria para a `div`, não para o botão. Em React, hooks substituíram a maioria dos componentes de alta ordem.

## Composite

Trata item e grupo do mesmo modo: menu com submenus, árvore de pastas. Em React é um componente que chama a si mesmo.

## Quando não usar

Três linhas claras valem mais que um padrão. Se você precisa explicar o padrão antes do código, talvez seja cedo.

## Para revisar

1. Que padrão está por trás do `addEventListener`?
2. Qual o perigo do Singleton no servidor?
3. Que `if` do seu projeto viraria uma Strategy?

## Para aprofundar

- [Padrões em React e JavaScript](https://www.patterns.dev/)
- [Catálogo de padrões](https://refactoring.guru/pt-br/design-patterns)
- Martin Fowler, *Patterns of Enterprise Application Architecture*

---

← [Panorama das arquiteturas](01-panorama.md) · [Índice](../README.md) · [Componentização e módulos](03-modulos.md) →
