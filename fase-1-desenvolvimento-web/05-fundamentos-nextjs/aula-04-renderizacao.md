# Aula 4 - Renderização no Next.js

> Fase 1 · Fundamentos Essenciais do Next.js · Prof. Gustavo · 1 vídeo (24:17)
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596105&c=16369)

## Em uma frase

Todo componente é de servidor até você dizer o contrário; use `'use client'` só na menor parte interativa.

O vídeo trata de Server e Client Components. O texto da aula fala de `Link`, `Image`, fontes e CSS, assuntos das aulas [5](aula-05-layouts.md), [6](aula-06-estilizacao.md) e [7](aula-07-otimizacao-de-imagens.md).

## Server x Client

| Preciso de | Server | Client |
|---|---|---|
| Buscar dados, usar segredo ou banco | Sim | Não |
| `useState`, `useEffect` | Não | Sim |
| `onClick`, `window`, `localStorage` | Não | Sim |
| Mandar menos JavaScript | Sim | Não |

> **Correção:** o vídeo sugere que o Client Component é renderizado só no navegador. Ele também gera HTML **no servidor** na primeira carga e depois é hidratado. Por isso `window` direto no corpo do componente quebra; use dentro de um efeito ou evento.

## Empurre o client para a ponta

Marcar a página inteira leva tudo o que ela importa para o navegador. Isole o pedaço interativo:

```tsx
'use client';
import { useState, type ReactNode } from 'react';

export function Recolhivel({ titulo, children }: { titulo: string; children: ReactNode }) {
  const [aberto, setAberto] = useState(false);
  return (
    <section>
      <button aria-expanded={aberto} onClick={() => setAberto(!aberto)}>{titulo}</button>
      {aberto && children}
    </section>
  );
}
```

O `children` pode ser um Server Component: quem é passado como prop não vira client.

## Demonstração: prévia em modal

1. Link para `/preview/[slug]` no card da notícia.
2. Slot `@modal` com rota interceptada `(.)preview/[slug]`.
3. `default.tsx` devolvendo `null` no slot.
4. Layout raiz recebendo e renderizando `modal`.

No vídeo, a rota deu 404 até o `default.tsx` ficar na pasta certa: ele vai dentro do **slot**, não da pasta interna.

## Fontes

`next/font` baixa a fonte no build e serve do seu domínio: sem requisição ao Google e com menos salto de layout.

```tsx
import { Inter } from 'next/font/google';
const inter = Inter({ subsets: ['latin'] });

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return <html lang="pt-BR" className={inter.className}><body>{children}</body></html>;
}
```

## Para revisar

1. Client Component gera HTML no servidor?
2. Como usar um Server Component dentro de um Client?
3. Por que não pôr `'use client'` na página?
