# O compilador e o checklist de produção

## Em uma frase

O que o compilador do Next.js faz por você, e o que dá para ajustar.

## Compilador

O Next.js usa **SWC**, escrito em Rust, para transformar e reduzir o código no lugar de Babel e Terser. Desde a versão 16, o empacotador padrão é o **Turbopack**.

> **Vale saber:** O famoso "17 vezes mais rápido" compara só a **transformação/minificação** com ferramentas antigas, não o build inteiro.

Se houver um arquivo Babel próprio, parte do ganho se perde. Remova plugins que não precisa mais.

## Opções úteis

```ts
import type { NextConfig } from 'next'

const config: NextConfig = {
  compiler: {
    removeConsole: { exclude: ['error', 'warn'] },
    reactRemoveProperties: { properties: ['^data-test$'] },
  },
  transpilePackages: ['@acme/ui'],
}

export default config
```

| Opção | Para quê |
|---|---|
| `removeConsole` | Tira `console.log` do build |
| `reactRemoveProperties` | Tira atributos de teste |
| `styledComponents`, `emotion` | Suporte a CSS-in-JS |
| `define` | Troca constantes no build |
| `transpilePackages` | Compila pacotes locais do monorepo |

> **Atenção:** `exclude: ['error']` **preserva** o `console.error`; os demais são removidos.

> **Atenção:** Valores em `define` ficam visíveis no pacote. Nada de segredo ali.

## Revisão do projeto

- [ ] Páginas estáticas onde o conteúdo não muda por visita
- [ ] Componente cliente só onde há interação
- [ ] Sessão e permissão checadas em cada ação
- [ ] Validação no servidor
- [ ] `loading`, `error` e `not-found`
- [ ] Metadados e imagem de compartilhamento
- [ ] Testes dos fluxos principais
- [ ] Deploy automático

Para praticar, veja o projeto em [Metadados e SEO](13-metadados-e-seo.md#projeto-prático).

## Para revisar

1. O que `transpilePackages` resolve?
2. Que `console` vale manter em produção?
3. Que parte do seu projeto não precisa de `'use client'`?

## Para aprofundar

- [Checklist de produção](https://nextjs.org/docs/app/guides/production-checklist)
- [Variáveis de ambiente](https://nextjs.org/docs/app/guides/environment-variables)

---

← [Deploy](14-deploy.md) · [Índice](../README.md) · [Arquitetura e carregamento sob demanda](../05-angular/01-arquitetura.md) →
