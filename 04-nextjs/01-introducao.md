# Next.js: o que ele resolve

## Em uma frase

Next.js é React com servidor: roteamento por pastas, renderização no servidor e otimizações prontas.

## Estratégias de renderização

| Sigla | HTML gerado | Bom para |
|---|---|---|
| CSR | No navegador | Área logada, muito interativa |
| SSR | A cada requisição | Conteúdo por usuário ou sempre atual |
| SSG | No build | Blog, institucional |
| ISR | No build, revalidado depois | Notícias, catálogo |

O SSR lembra o antigo JSP ou PHP: o servidor monta e devolve o HTML. A novidade é o React assumir a página depois (hidratação).

## Quando vale a pena

- **A favor:** SEO, primeira carga rápida, front e back-end leve no mesmo projeto, convenções prontas.
- **Contra:** custo se tudo for SSR, e complexidade de cache e invalidação.

Para um painel interno sem SEO, uma SPA com Vite pode ser mais simples.

## Criando o projeto

```bash
npx create-next-app@latest
npm run dev
```

| Pergunta | Sugestão |
|---|---|
| TypeScript, ESLint, Tailwind | Sim |
| App Router | Sim (o Pages Router é o modelo antigo) |
| Turbopack | Sim |
| Alias `@/` | Sim, evita `../../../` |

> **Vale saber:** No Next.js 16 o Turbopack é o padrão também no build e o comando `next lint` saiu; rode o ESLint diretamente.

## Para revisar

1. Qual a diferença entre SSG e ISR?
2. Em que projeto você **não** usaria Next.js?
3. O que é hidratação?

## Para aprofundar

- [Renderização na web](https://web.dev/articles/rendering-on-the-web)
- [Server Components](https://react.dev/reference/rsc/server-components)

Documentação oficial: [instalação](https://nextjs.org/docs/app/getting-started/installation), [layouts e páginas](https://nextjs.org/docs/app/getting-started/layouts-and-pages) e [estrutura](https://nextjs.org/docs/app/getting-started/project-structure).

---

← [Deploy e CI/CD com React](../03-react/07-deploy-e-ci-cd.md) · [Índice](../README.md) · [Estrutura do projeto](02-estrutura-do-projeto.md) →
