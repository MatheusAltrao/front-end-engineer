# Estrutura do projeto

## Em uma frase

Pasta vira segmento de URL, mas só existe rota onde há `page.tsx` ou `route.ts`.

## Arquivos especiais

| Arquivo | Função |
|---|---|
| `page.tsx` | Torna a rota pública |
| `layout.tsx` | Moldura que persiste na navegação |
| `template.tsx` | Como o layout, mas remonta a cada navegação (animação de entrada) |
| `loading.tsx` | Exibido enquanto carrega (Suspense) |
| `error.tsx` | Isola a falha do segmento; precisa ser Client Component |
| `not-found.tsx` | 404 |
| `route.ts` | Endpoint HTTP |

## Nomes de pasta

| Padrão | Efeito |
|---|---|
| `[id]` | Segmento dinâmico |
| `[...slug]` | Vários segmentos |
| `(marketing)` | Agrupa sem aparecer na URL |
| `_interno` | Ignorada pelo roteador |
| `@modal` | Slot de rota paralela |

O grupo serve para dar layout próprio a uma seção. Cuidado: `(a)/sobre` e `(b)/sobre` geram a mesma URL e dão erro.

## Três formas de organizar

| Estratégia | Como | Melhor em |
|---|---|---|
| Código fora de `app` | `app` só com rotas; `components`, `lib` ao lado | Times grandes, limites claros |
| Tudo em `app` | Pastas auxiliares dentro dela | Projetos pequenos |
| Por funcionalidade | Cada rota com seus componentes e hooks | Médios e grandes |

```text
src/
├── app/
│   ├── (site)/page.tsx
│   └── dashboard/
│       ├── _components/grafico.tsx   # só o dashboard usa
│       ├── layout.tsx
│       └── page.tsx
└── components/botao.tsx              # usado em vários lugares
```

Regra prática: comece perto de quem usa e promova para global quando aparecer o segundo uso.

A pasta `src` é opcional e só separa código de configuração; o comportamento é o mesmo.

## Referência

[Project structure and organization](https://nextjs.org/docs/app/getting-started/project-structure)

## Para revisar

1. Uma pasta sem `page.tsx` responde a alguma URL?
2. Quando usar `template` em vez de `layout`?
3. Para que serve `(grupo)`?

## Para aprofundar

- [Instalação](https://nextjs.org/docs/app/getting-started/installation)
- [Estrutura do projeto](https://nextjs.org/docs/app/getting-started/project-structure)

---

← [Next.js: o que ele resolve](01-introducao.md) · [Índice](../README.md) · [Roteamento](03-roteamento.md) →
