# Panorama das arquiteturas

## Em uma frase

Arquitetura são as decisões **difíceis de mudar depois**; registre o porquê de cada uma.

## Estilos

| Estilo | Ideia | Atenção |
|---|---|---|
| Camadas | Cada camada usa só a de baixo | Mudança simples pode atravessar todas |
| MVC | Modelo, tela e controle separados | No MVC tradicional, cada ação vai ao servidor |
| Limpa / Hexagonal | Regra de negócio no centro, sem depender de framework | Mais arquivos e conversões |
| Eventos | Partes reagem ao que aconteceu | Difícil seguir o fluxo |
| Pipeline | Passos em sequência transformam o dado | Bom para importação e build |
| Microsserviços | Serviços independentes | Custo de rede e operação |

## Organizar uma SPA

- Agrupe por **assunto** (`carrinho/`, `conta/`), não por tipo (`components/`, `hooks/`) quando o projeto crescer.
- Cada assunto expõe só o necessário em um arquivo de entrada.
- Separe quem busca de quem mostra.
- Estado: primeiro no componente, depois na URL, por último global.

```
src/
  features/
    carrinho/   componentes, hooks, api, index.ts
    conta/
  shared/       botão, formatadores
  app/          rotas, provedores
```

## BFF (back-end para o front-end)

Uma camada no servidor feita para **uma** interface. Junta chamadas, corta campos e guarda chaves e tokens. No Next.js, route handlers e Server Components fazem esse papel.

> **Atenção:** Coloque no BFF só **adaptação para a tela**. Regra de negócio duplicada entre BFFs volta a ser o problema original.

> **Vale saber:** Um microfrontend por microsserviço raramente encaixa. Uma tela costuma usar vários serviços. Divida pelo que o **usuário** faz.

## Micro front-ends e hexagonal

**Micro front-end** aplica a ideia de microsserviços à interface: cada time publica sua parte. Decida antes:

- Quem escolhe qual parte abrir em cada rota?
- Como a sessão é compartilhada?
- Quem cuida do design system? Se todos dependem de um pacote para publicar, a independência acaba.

**Hexagonal:** a regra de negócio fica no centro. Cada entrada (tela) e cada saída (API) tem um adaptador.

Aplicação simples, sem expectativa de crescer, fica bem com MVC. Conhecer as opções serve para escolher, não para usar todas.

## Para revisar

1. O que torna uma decisão arquitetural?
2. Quando agrupar por assunto?
3. O que não deve ir no BFF?

## Para aprofundar

- [Monolith First (Martin Fowler)](https://martinfowler.com/bliki/MonolithFirst.html)
- [Backends For Frontends (Sam Newman)](https://samnewman.io/patterns/architectural/bff/)

---

← [Bugs e feedback](../07-testes/05-bugs-e-feedback.md) · [Índice](../README.md) · [Padrões de projeto](02-padroes-de-projeto.md) →
