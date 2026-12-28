# Front-end Engineer

Notas de estudo sobre front-end, do JavaScript por baixo do capô até publicar e manter um app em produção. São 133 notas curtas em 18 trilhas, em português, abertas para quem quiser estudar junto.

Cada nota segue o mesmo formato:

- **Em uma frase:** a ideia central, para decidir se vale ler agora.
- **Exemplos curtos** e tabelas de comparação.
- **Erros comuns** e o que mudou nas versões recentes.
- **Para revisar:** perguntas para responder sem olhar.
- **Para aprofundar:** documentação oficial e boas leituras.

## Trilhas

| # | Trilha | O que tem | Notas |
|---|---|---|---|
| 1 | [JavaScript além do básico](#javascript-além-do-básico) | Como a linguagem funciona por baixo: assincronia, funções, objetos e memória. | 6 |
| 2 | [TypeScript na prática](#typescript-na-prática) | Tipos que ajudam, orientação a objetos sem exagero e SOLID. | 7 |
| 3 | [React em aplicações reais](#react-em-aplicações-reais) | Estado, desempenho, tipos, APIs e deploy. | 7 |
| 4 | [Next.js](#nextjs) | App Router de ponta a ponta: rotas, renderização, dados, autenticação e deploy. | 15 |
| 5 | [Angular moderno](#angular-moderno) | Standalone, signals, estado, testes e SSR. | 6 |
| 6 | [Design System](#design-system) | Acessibilidade, tokens, Figma, governança e métricas. | 7 |
| 7 | [Testes de front-end](#testes-de-front-end) | Escolher o tipo certo, escrever testes estáveis e aprender com os bugs. | 5 |
| 8 | [Arquitetura de front-end](#arquitetura-de-front-end) | Padrões, Clean Architecture, reatividade, desempenho e decisões. | 12 |
| 9 | [Microfrontends](#microfrontends) | Quando fazem sentido, federação, isolamento e Single SPA. | 9 |
| 10 | [React Native](#react-native) | Fluidez, animações, navegação, segurança e código nativo. | 7 |
| 11 | [Dart](#dart) | A linguagem antes do framework. | 6 |
| 12 | [Flutter: mobile e web](#flutter-mobile-e-web) | Interfaces, estado, recursos do aparelho, publicação e web. | 12 |
| 13 | [Arquitetura mobile](#arquitetura-mobile) | Camadas, padrões de UX, desempenho e segurança em apps. | 5 |
| 14 | [Segurança para front-end](#segurança-para-front-end) | Do princípio ao servidor, com OWASP como guia. | 7 |
| 15 | [Docker](#docker) | Imagens pequenas, redes, volumes e Compose. | 4 |
| 16 | [Cloud para front-end](#cloud-para-front-end) | O necessário para publicar com segurança e sem susto na fatura. | 4 |
| 17 | [CI/CD](#cicd) | Do primeiro workflow a imagens publicadas, com segurança. | 10 |
| 18 | [Publicar e manter apps](#publicar-e-manter-apps) | Lojas, versões, monitoramento e evolução. | 4 |

## Por onde começar

- **Já programa e quer base sólida:** JavaScript → TypeScript → React → Testes.
- **Quer publicar projetos de verdade:** Next.js → Docker → Cloud → CI/CD.
- **Vai para mobile:** React Native, ou Dart → Flutter, e depois Arquitetura mobile.
- **Quer crescer para sênior:** Arquitetura → Segurança → Design System → Microfrontends.

Várias notas terminam com um **projeto prático**. Fazer um deles ensina mais do que ler cinco notas.

## Índice completo

### JavaScript além do básico

1. [Promises, async/await e event loop](01-javascript/01-promises-e-async-await.md)
2. [Closures e programação funcional](01-javascript/02-closures-e-funcoes.md)
3. [Protótipos, herança e módulos](01-javascript/03-prototipos-e-modulos.md)
4. [Map, Set e decorators](01-javascript/04-map-set-e-decorators.md)
5. [Proxy, Reflect e memória](01-javascript/05-proxy-reflect-e-memoria.md)
6. [WebAssembly: quando vale a pena](01-javascript/06-webassembly.md)

### TypeScript na prática

1. [Tipagem avançada](02-typescript/01-tipagem-avancada.md)
2. [Orientação a objetos](02-typescript/02-orientacao-a-objetos.md)
3. [Interfaces e generics](02-typescript/03-interfaces-e-generics.md)
4. [Inversão de controle e injeção de dependência](02-typescript/04-injecao-de-dependencia.md)
5. [SOLID com senso crítico](02-typescript/05-solid.md)
6. [Metaprogramação com decorators](02-typescript/06-metaprogramacao.md)
7. [Programação funcional com tipos](02-typescript/07-programacao-funcional.md)

### React em aplicações reais

1. [Estado global com Redux Toolkit](03-react/01-redux.md)
2. [Estado atômico: de Recoil a Jotai](03-react/02-estado-atomico.md)
3. [Otimizações de renderização](03-react/03-otimizacoes.md)
4. [TypeScript com React](03-react/04-typescript-com-react.md)
5. [Consumindo APIs REST](03-react/05-apis-rest.md)
6. [Consumindo GraphQL](03-react/06-graphql.md)
7. [Deploy e CI/CD com React](03-react/07-deploy-e-ci-cd.md)

### Next.js

1. [Next.js: o que ele resolve](04-nextjs/01-introducao.md)
2. [Estrutura do projeto](04-nextjs/02-estrutura-do-projeto.md)
3. [Roteamento](04-nextjs/03-roteamento.md)
4. [Server e Client Components](04-nextjs/04-renderizacao.md)
5. [Layouts](04-nextjs/05-layouts.md)
6. [Estilização](04-nextjs/06-estilizacao.md)
7. [Otimização de imagens](04-nextjs/07-imagens.md)
8. [Busca de dados](04-nextjs/08-busca-de-dados.md)
9. [Mutação de dados com Server Actions](04-nextjs/09-mutacao-de-dados.md)
10. [Route Handlers](04-nextjs/10-route-handlers.md)
11. [Autenticação e autorização](04-nextjs/11-autenticacao.md)
12. [Erros, carregamento e vazios](04-nextjs/12-erros-e-estados.md)
13. [Metadados e SEO](04-nextjs/13-metadados-e-seo.md)
14. [Deploy](04-nextjs/14-deploy.md)
15. [O compilador e o checklist de produção](04-nextjs/15-compilador.md)

### Angular moderno

1. [Arquitetura e carregamento sob demanda](05-angular/01-arquitetura.md)
2. [Estado com NgRx e NGXS](05-angular/02-estado.md)
3. [Performance e PWA](05-angular/03-performance-e-pwa.md)
4. [Testes](05-angular/04-testes.md)
5. [Componentização](05-angular/05-componentizacao.md)
6. [SSR e integração com APIs](05-angular/06-ssr-e-apis.md)

### Design System

1. [Acessibilidade primeiro](06-design-system/01-acessibilidade.md)
2. [Produtos complexos e multiplataforma](06-design-system/02-multiplataforma.md)
3. [Figma: componentes e variáveis](06-design-system/03-figma.md)
4. [Colaboração entre design, produto e código](06-design-system/04-colaboracao.md)
5. [Documentação e governança](06-design-system/05-governanca.md)
6. [Medindo o sucesso](06-design-system/06-metricas.md)
7. [Design tokens na prática](06-design-system/07-design-tokens.md)

### Testes de front-end

1. [Por que testar, e o que testar](07-testes/01-conceitos.md)
2. [Tipos de teste](07-testes/02-tipos-de-teste.md)
3. [Ferramentas](07-testes/03-ferramentas.md)
4. [Testes automatizados com Playwright](07-testes/04-testes-automatizados.md)
5. [Bugs e feedback](07-testes/05-bugs-e-feedback.md)

### Arquitetura de front-end

1. [Panorama das arquiteturas](08-arquitetura/01-panorama.md)
2. [Padrões de projeto](08-arquitetura/02-padroes-de-projeto.md)
3. [Componentização e módulos](08-arquitetura/03-modulos.md)
4. [Padrões de estado](08-arquitetura/04-gerenciamento-de-estado.md)
5. [Arquiteturas CSS](08-arquitetura/05-arquiteturas-css.md)
6. [Como comparar e decidir](08-arquitetura/06-comparativo.md)
7. [Clean Architecture na web](08-arquitetura/07-clean-architecture.md)
8. [Refatorar sem parar tudo](08-arquitetura/08-refatoracao.md)
9. [Programação reativa](08-arquitetura/09-programacao-reativa.md)
10. [Performance na web](08-arquitetura/10-performance.md)
11. [Arquitetura com cloud](08-arquitetura/11-cloud.md)
12. [GraphQL no servidor](08-arquitetura/12-graphql.md)

### Microfrontends

1. [Arquitetura de microfrontends](09-microfrontends/01-arquitetura.md)
2. [Microfrontends com Angular](09-microfrontends/02-com-angular.md)
3. [Dividir em subapps](09-microfrontends/03-subapps.md)
4. [Isolamento de CSS](09-microfrontends/04-isolamento-de-css.md)
5. [Publicar no Azure](09-microfrontends/05-azure.md)
6. [Single SPA: root config](09-microfrontends/06-single-spa-root-config.md)
7. [Single SPA: aplicações](09-microfrontends/07-single-spa-aplicacoes.md)
8. [Single SPA: rotas e eventos](09-microfrontends/08-single-spa-rotas.md)
9. [Single SPA: parcels e utilitários](09-microfrontends/09-single-spa-utilitarios.md)

### React Native

1. [Medir e otimizar](10-react-native/01-performance.md)
2. [Animações](10-react-native/02-animacoes.md)
3. [Context e estado global](10-react-native/03-estado-global.md)
4. [Navegação e deep linking](10-react-native/04-navegacao.md)
5. [Segurança, biometria e Firebase](10-react-native/05-seguranca-e-firebase.md)
6. [Testes](10-react-native/06-testes.md)
7. [Módulos nativos](10-react-native/07-modulos-nativos.md)

### Dart

1. [Primeiros passos em Dart](11-dart/01-introducao.md)
2. [Orientação a objetos](11-dart/02-orientacao-a-objetos.md)
3. [Assincronia, streams e isolates](11-dart/03-assincronia.md)
4. [Pacotes](11-dart/04-pacotes.md)
5. [Requisições HTTP](11-dart/05-requisicoes-http.md)
6. [Do Dart ao Flutter](11-dart/06-do-dart-ao-flutter.md)

### Flutter: mobile e web

1. [Interfaces](12-flutter/01-interfaces.md)
2. [Navegação](12-flutter/02-navegacao.md)
3. [Estado e streams](12-flutter/03-estado-e-streams.md)
4. [Câmera, armazenamento e sensores](12-flutter/04-camera-armazenamento-sensores.md)
5. [Autenticação e formulários](12-flutter/05-autenticacao.md)
6. [Publicar e manter](12-flutter/06-publicacao.md)
7. [Flutter na web](12-flutter/07-web-fundamentos.md)
8. [Layouts responsivos](12-flutter/08-web-responsivo.md)
9. [Vários idiomas](12-flutter/09-web-idiomas.md)
10. [Temas claro e escuro](12-flutter/10-web-temas.md)
11. [Testes](12-flutter/11-web-testes.md)
12. [Deploy na web](12-flutter/12-web-deploy.md)

### Arquitetura mobile

1. [Arquitetura em camadas](13-arquitetura-mobile/01-camadas.md)
2. [Clean Architecture em apps](13-arquitetura-mobile/02-clean-architecture.md)
3. [Padrões e UX mobile](13-arquitetura-mobile/03-padroes-e-ux.md)
4. [Desempenho](13-arquitetura-mobile/04-desempenho.md)
5. [Segurança em apps](13-arquitetura-mobile/05-seguranca.md)

### Segurança para front-end

1. [Princípios e criptografia](14-seguranca/01-principios.md)
2. [Codificação segura](14-seguranca/02-codificacao-segura.md)
3. [Autenticação e senhas](14-seguranca/03-autenticacao.md)
4. [OWASP Top 10](14-seguranca/04-owasp-top-10.md)
5. [Servidores](14-seguranca/05-servidores.md)
6. [Padrões e leis](14-seguranca/06-padroes-e-leis.md)
7. [Encontrar e corrigir falhas](14-seguranca/07-verificacao.md)

### Docker

1. [O que é um container](15-docker/01-introducao.md)
2. [Imagens, volumes e redes](15-docker/02-imagens-volumes-e-redes.md)
3. [Docker Compose](15-docker/03-compose.md)
4. [Boas práticas](15-docker/04-boas-praticas.md)

### Cloud para front-end

1. [Fundamentos](16-cloud/01-fundamentos.md)
2. [Site estático na AWS](16-cloud/02-site-estatico-na-aws.md)
3. [React e Next.js na cloud](16-cloud/03-react-e-nextjs.md)
4. [Segurança, custos e monitoramento](16-cloud/04-seguranca-e-custos.md)

### CI/CD

1. [Integração e entrega contínuas](17-ci-cd/01-introducao.md)
2. [Primeiros workflows](17-ci-cd/02-primeiros-workflows.md)
3. [Montar um pipeline](17-ci-cd/03-pipeline-completo.md)
4. [Branches e ambientes](17-ci-cd/04-branches-e-ambientes.md)
5. [Segurança no pipeline](17-ci-cd/05-seguranca.md)
6. [Monitoramento e resposta rápida](17-ci-cd/06-monitoramento.md)
7. [GitHub Actions a fundo](17-ci-cd/07-github-actions.md)
8. [Runners próprios](17-ci-cd/08-runners-proprios.md)
9. [Publicar imagens Docker](17-ci-cd/09-imagens-docker.md)
10. [Do registro à nuvem](17-ci-cd/10-deploy-na-nuvem.md)

### Publicar e manter apps

1. [Google Play e App Store](18-publicacao-mobile/01-lojas.md)
2. [Versões e configurações](18-publicacao-mobile/02-versoes-e-configuracoes.md)
3. [Monitorar depois do lançamento](18-publicacao-mobile/03-monitoramento.md)
4. [Feedback e próximas versões](18-publicacao-mobile/04-feedback-e-iteracao.md)

## O que ainda não foi testado

Os exemplos de Dart e Flutter, os testes com Playwright e os comandos de nuvem não foram executados. Versões, preços e regras de lojas mudam: confira na fonte oficial antes de usar em produção.

## Como contribuir

Achou um erro, um link quebrado ou algo desatualizado? Abra uma issue ou um pull request. Ajuda muito:

- indicar a fonte da correção;
- manter as notas curtas e em linguagem simples;
- escrever exemplos próprios, sem copiar material de terceiros.
