# Aula 4 - TypeScript e React

> Fase 2 · React Avançado · Prof. Vinicios Neves · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?c=16562&id=613038) · [Código](https://github.com/viniciosneves/fiap-react-avancado-ts)

## Em uma frase

Migre um arquivo por vez e deixe o compilador apontar o próximo ajuste.

## Migrar um projeto Vite

1. Crie um projeto temporário com `npm create vite@latest tmp -- --template react-ts`.
2. Copie dele os `tsconfig`, o `vite.config.ts` e a configuração do ESLint.
3. Instale `typescript`, `@types/react` e `@types/react-dom` como dependências de desenvolvimento.
4. Renomeie `main.jsx` para `main.tsx` e ajuste o `index.html`.
5. Converta primeiro os componentes sem dependências. Troque `PropTypes` por interfaces.
6. Rode `npx tsc -b` até zerar os erros.

Em projetos grandes, `allowJs` permite conviver com os dois durante a migração. Se o editor mostrar erro antigo, reinicie o servidor do TypeScript.

O Vite usa dois arquivos: `tsconfig.app.json` para o código do navegador e `tsconfig.node.json` para o próprio Vite.

> **Complemento:** o Vite **não verifica tipos**: ele só remove as anotações. Por isso o script de build deve ser `tsc -b && vite build`.

## Opções principais

| Opção | Para quê |
|---|---|
| `strict` | Liga todas as verificações. Comece com ela |
| `jsx: "react-jsx"` | JSX sem importar o React |
| `paths` | Atalhos de importação, como `@/components` |

## Componente que mantém as props nativas

```tsx
import type { ComponentProps, FormEvent } from 'react'

interface ButtonProps extends ComponentProps<'button'> {
  isLoading?: boolean
}

export function Button({ isLoading = false, disabled, children, ...props }: ButtonProps) {
  return (
    <button {...props} disabled={disabled || isLoading} aria-busy={isLoading}>
      {isLoading ? 'Carregando...' : children}
    </button>
  )
}

export function Formulario() {
  function enviar(event: FormEvent<HTMLFormElement>) {
    event.preventDefault()
    const dados = new FormData(event.currentTarget)
    console.log(dados.get('nome'))
  }
  return (
    <form onSubmit={enviar}>
      <input name="nome" aria-label="Nome" />
      <Button type="submit">Salvar</Button>
    </form>
  )
}
```

> **Correção:** no exemplo do texto, `disabled={isLoading}` vem depois do `{...props}` e apaga o `disabled` recebido. Combine os dois, como acima.

## Styled Components

```tsx
import styled from 'styled-components'

export const Item = styled.li<{ $ativo?: boolean }>`
  font-weight: ${({ $ativo }) => ($ativo ? 700 : 400)};
`
```

O `$` marca uma prop **transitória**: usada só no estilo, sem ir para o HTML. O texto usa `primary` sem o `$`, o que gera aviso de atributo desconhecido.

> **Complemento:** o Styled Components está em modo de manutenção desde 2025. Para projeto novo, considere CSS Modules ou Tailwind.

## Leitura indicada (não resumida)

- [TypeScript com React](https://react.dev/learn/typescript)
- [Opções do tsconfig](https://www.typescriptlang.org/tsconfig)

## Para revisar

1. Por que o Vite pode subir com erros de tipo?
2. O que `ComponentProps<'button'>` traz?
3. Para que serve o `$` na prop?
