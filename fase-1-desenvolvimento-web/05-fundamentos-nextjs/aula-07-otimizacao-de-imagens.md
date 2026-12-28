# Aula 7 - Otimização de Imagens

> Fase 1 · Fundamentos Essenciais do Next.js · 1 vídeo (13:39)
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596108&c=16369)

## Em uma frase

`<Image>` redimensiona, converte o formato, adia o carregamento e reserva o espaço, desde que você informe as dimensões.

## Três origens

| Origem | Dimensões | Blur automático |
|---|---|---|
| `import foto from './foto.png'` | Automáticas | Sim |
| Caminho `"/foto.png"` em `public/` | Você informa (ou `fill`) | Não |
| URL remota | Você informa (ou `fill`) | Não |

> **Correção:** o texto afirma que `src="/profile.png"` descobre tamanho e gera blur sozinho. Só o **import estático** faz isso, como o próprio vídeo explica. O "Código 4" do material, sem `width` e `height`, dá erro.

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

Sem liberar o domínio, a página dá erro. O professor mostra isso removendo a configuração do projeto.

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

> **Complemento:** no Next.js 16, `priority` foi substituída por `preload`. Confira a versão do projeto.

## Referências da aula

São as mesmas páginas gerais da [Aula 6](aula-06-estilizacao.md). Para este tema, vá direto à [documentação do componente](https://nextjs.org/docs/app/api-reference/components/image).

## Para revisar

1. Quando o blur é automático?
2. O que acontece com `fill` sem `sizes`?
3. Por que restringir `remotePatterns`?
