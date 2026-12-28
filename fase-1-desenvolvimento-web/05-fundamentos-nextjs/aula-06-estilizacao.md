# Aula 6 - Estilização de Projetos

> Fase 1 · Fundamentos Essenciais do Next.js · 1 vídeo (27:32)
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596107&c=16369)

## Em uma frase

Global só para o que é global, CSS Modules ou Tailwind para o resto, e atenção à ordem dos imports.

## Opções

| Abordagem | Use quando | Cuidado |
|---|---|---|
| Tailwind | Produtividade e consistência | Marcação verbosa |
| CSS Modules | Isolar estilo de um componente | Um arquivo a mais por componente |
| Global | Reset, tipografia, variáveis | Vaza para tudo |
| Sass | Reaproveitar base existente | Mais uma ferramenta |
| CSS-in-JS | Migrar projeto que já usa | Exige Client Component |

## CSS Modules

O arquivo termina em `.module.css` e as classes ganham nomes únicos no build.

```tsx
import styles from './botao.module.css';

export function Botao({ className = '', ...props }: React.ComponentProps<'button'>) {
  return <button className={`${styles.botao} ${className}`} {...props} />;
}
```

> **Correção:** no "Código 9" do material, a interpolação está entre aspas simples. Assim o `${...}` vira texto e a classe não é aplicada; precisa de crase.

Na demonstração, o professor converte um modal de Tailwind para CSS Modules com **BEM** (`bloco__elemento--modificador`). Funciona, mas o módulo já isola os nomes, então classes curtas bastariam.

## Global e bibliotecas

Importe no layout raiz: `import './global.css'` ou `import 'bootstrap/dist/css/bootstrap.css'`.

> **Correção:** o texto diz que o Next faz *tree-shaking* do Bootstrap. Ele divide e minifica, mas não remove classes sem uso: o arquivo importado vai inteiro. O Tailwind, sim, gera só o que você usa.

## Ordem do CSS

Segue a ordem dos imports. Com a mesma especificidade, vence quem vem **depois**: importe o componente base antes do estilo da página que o personaliza.

- Desligue a ordenação automática de imports para CSS.
- Confira com `next build`: a ordem pode diferir do `next dev`.

## Rotas paralelas (fim do vídeo)

O dashboard de exemplo usa slots (`@analytics`, `@trends`, `@atividades`): ao trocar de aba, só o miolo navega e os painéis continuam.

## Referências da aula

As três são páginas gerais da documentação: [layouts e páginas](https://nextjs.org/docs/app/getting-started/layouts-and-pages), [instalação](https://nextjs.org/docs/app/getting-started/installation) e [estrutura](https://nextjs.org/docs/app/getting-started/project-structure).

## Para revisar

1. Quem vence: o CSS importado antes ou depois?
2. Por que CSS-in-JS combina mal com Server Components?
3. O que deve ficar no CSS global?
