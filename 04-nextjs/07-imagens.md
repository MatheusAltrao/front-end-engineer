# Otimização de imagens

## Em uma frase

`<Image>` redimensiona, converte o formato, adia o carregamento e reserva o espaço, desde que você informe as dimensões.

## Três origens

| Origem | Dimensões | Blur automático |
|---|---|---|
| `import foto from './foto.png'` | Automáticas | Sim |
| Caminho `"/foto.png"` em `public/` | Você informa (ou `fill`) | Não |
| URL remota | Você informa (ou `fill`) | Não |

> **Erro comum:** Esperar que `src="/profile.png"` descubra tamanho e gere blur sozinho. Só o **import estático** faz isso. Com caminho em texto, sem `width` e `height`, dá erro.

```tsx
import Image from 'next/image';
import autor from './autor.png';

export function Exemplos() {
  return (
    <>
      <Image src={autor} alt="Foto do autor" placeholder="blur" />
      <div style={{ position: 'relative', height: 300 }}>
        <Image
          src="https://cdn.exemplo.com/capa.jpg"
          alt="Capa da notícia"
          fill
          sizes="(max-width: 768px) 100vw, 50vw"
          style={{ objectFit: 'cover' }}
        />
      </div>
    </>
  );
}
```

## Imagens remotas

Sem liberar o domínio, a página dá erro.

```ts
const config = {
  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'cdn.exemplo.com', pathname: '/imagens/**' },
    ],
  },
};
export default config;
```

Seja específico: um padrão aberto deixa terceiros usarem seu servidor para otimizar imagens.

## Props

| Prop | Para que serve |
|---|---|
| `fill` | Ocupa o pai, que precisa de `position: relative` |
| `sizes` | Diz ao navegador a largura real; sem ela, `fill` baixa imagem grande demais |
| `priority` | Imagem principal acima da dobra (LCP) |
| `placeholder` + `blurDataURL` | Prévia borrada |
| `quality` | Peso x nitidez |

"Se tudo é prioridade, nada é": use em uma ou duas imagens por página.

> **Vale saber:** No Next.js 16, `priority` foi substituída por `preload`. Confira a versão do projeto.

## Para revisar

1. Quando o blur é automático?
2. O que acontece com `fill` sem `sizes`?
3. Por que restringir `remotePatterns`?

## Para aprofundar

- [Imagens no Next.js](https://nextjs.org/docs/app/getting-started/images)
- [Otimizar o LCP](https://web.dev/articles/optimize-lcp)

[Componente Image](https://nextjs.org/docs/app/api-reference/components/image)

---

← [Estilização](06-estilizacao.md) · [Índice](../README.md) · [Busca de dados](08-busca-de-dados.md) →
