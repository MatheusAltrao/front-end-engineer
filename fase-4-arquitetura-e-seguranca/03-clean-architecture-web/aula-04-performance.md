# Aula 4 - Performance e Otimização de Aplicações Web

> Fase 4 · Arquiteturas Avançadas e Clean Architecture para Web · Prof. Matheus Pérez · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=647987&c=17474)

## Em uma frase

Meça, ataque o maior gargalo e meça de novo; quase sempre são imagens e JavaScript.

## Métricas atuais

| Métrica | Mede | Bom |
|---|---|---|
| **LCP** | Conteúdo principal visível | até 2,5 s |
| **INP** | Resposta às interações | até 200 ms |
| **CLS** | Elementos que pulam | até 0,1 |

Vale o percentil 75 dos usuários reais. Lighthouse é teste de laboratório: bom para achar causas.

> **Atualização:** o texto lista o TTI, retirado do Lighthouse, e não cita o **INP**, que entrou nas Core Web Vitals em 2024.

## Imagens

```html
<img src="capa-800.avif" srcset="capa-400.avif 400w, capa-800.avif 800w"
  sizes="(max-width: 600px) 100vw, 800px"
  width="800" height="450" alt="Aluna estudando" fetchpriority="high" />

<img src="rodape.webp" width="400" height="300" alt="" loading="lazy" />
```

- AVIF ou WebP no tamanho exibido. [Squoosh](https://squoosh.app/) comprime no navegador.
- `width` e `height` reservam o espaço e evitam CLS.
- **Nunca** use `lazy` na imagem principal: piora o LCP.

## JavaScript

- Divida por rota e carregue o pesado sob demanda.
- `defer` mantém a ordem e espera o HTML; `async` executa assim que baixa.
- Confira o tamanho antes de instalar uma biblioteca.
- Quebre tarefas longas para não travar a interação.

Bundlers atuais já reduzem o código e removem o que não é usado. O vídeo mostra o Terser manualmente para entender o processo.

> **Correção:** o UglifyJS, sugerido no texto, não entende JavaScript moderno. Use Terser, esbuild ou SWC.

## Entrega

- CDN perto do usuário, compressão Brotli.
- Arquivo com hash: `Cache-Control: public, max-age=31536000, immutable`.
- HTML: `no-cache`, que guarda mas **confirma** antes de usar.
- Fonte: `woff2`, poucas variações, `font-display: swap`.

No vídeo, o teste usa 3G simulado com cache desligado. Repita isso: sua máquina e sua rede escondem o problema.

## Para revisar

1. Que imagem não deve ter `lazy`?
2. Qual a diferença entre `async` e `defer`?
3. O que o INP mede?
