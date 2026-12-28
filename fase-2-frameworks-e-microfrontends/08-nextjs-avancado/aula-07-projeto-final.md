# Aula 7 - Projeto Final e Compilador

> Fase 2 · Next.js Avançado · Prof. Gustavo Lima · 1 vídeo
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613089&c=16562) · [Código](https://github.com/GustavoLima93/demo-nextjs-with-app-router)

## Em uma frase

O vídeo revisa os dois projetos do curso; o texto explica o que o compilador do Next.js faz por você.

## Compilador

O Next.js usa **SWC**, escrito em Rust, para transformar e reduzir o código no lugar de Babel e Terser. Desde a versão 16, o empacotador padrão é o **Turbopack**.

> **Complemento:** o "17 vezes mais rápido" do texto compara só a **transformação/minificação** com ferramentas antigas, não o build inteiro.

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

> **Correção:** o texto diz que `exclude: ['error']` elimina tudo, inclusive `console.error`. É o contrário: ele **preserva** os erros.

> **Atenção:** valores em `define` ficam visíveis no pacote. Nada de segredo ali.

## Revisão do projeto

- [ ] Páginas estáticas onde o conteúdo não muda por visita
- [ ] Componente cliente só onde há interação
- [ ] Sessão e permissão checadas em cada ação
- [ ] Validação no servidor
- [ ] `loading`, `error` e `not-found`
- [ ] Metadados e imagem de compartilhamento
- [ ] Testes dos fluxos principais
- [ ] Deploy automático

O desafio da disciplina está na [aula 5](aula-05-metadados-e-seo.md#desafio-do-módulo-não-vale-nota).

## Para revisar

1. O que `transpilePackages` resolve?
2. Que `console` vale manter em produção?
3. Que parte do seu projeto não precisa de `'use client'`?
