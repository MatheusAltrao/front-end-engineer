# Arquitetura de microfrontends

## Em uma frase

Microfrontend dá autonomia de deploy aos times em troca de mais infraestrutura e coordenação.

## O problema que resolve

Em um monólito com vários times surgem fila de build, conflitos de código e deploy que depende de todos. Se isso não acontece com você, provavelmente não precisa de microfrontend.

## Onde juntar as partes

| Onde | Como | Observação |
|---|---|---|
| Servidor | Um proxy encaminha cada rota | Simples; troca de área recarrega a página |
| Build | Cada parte é um pacote npm | Perde o deploy independente |
| Navegador | Module Federation ou Single SPA | Mais flexível e mais complexo |
| Iframe | Uma página dentro da outra | Isola bem; ruim para navegação e acessibilidade |

## Monólito modular

Uma aplicação só, com módulos de limites claros. Costuma ser o melhor começo: um pipeline, uma versão de cada biblioteca e refatoração simples. Se um módulo precisar de autonomia, ele já está separado para sair.

## Monorepo x vários repositórios

| | Monorepo | Vários |
|---|---|---|
| Compartilhar código | Direto | Publicar e versionar pacotes |
| Mudança em várias partes | Um pull request | Vários, em ordem |
| CI | Precisa de build só do que mudou (Nx, Turborepo) | Simples por projeto |
| Permissões | Mais trabalho | Separadas |

É uma decisão **independente** da arquitetura: dá para ter microfrontends em um monorepo.

## Regras práticas

- Divida por **área do negócio** (conta, pagamentos), não por componente.
- Um microfrontend que conversa demais com os outros está pequeno demais.
- Combine desde o início: design system, versões, monitoramento e quem cuida do shell.
- Teste cada parte isolada e os fluxos principais de ponta a ponta, com tudo montado.

## Para revisar

1. Que sintomas justificam sair do monólito?
2. O que se perde ao integrar por pacote npm?
3. Como saber que um microfrontend ficou pequeno demais?

## Para aprofundar

- [Module Federation](https://module-federation.io/)
- [Segurança em microfrontends](https://cheatsheetseries.owasp.org/cheatsheets/Micro_Frontend_Security_Cheat_Sheet.html)
- [Micro Frontends (Martin Fowler)](https://martinfowler.com/articles/micro-frontends.html) · [micro-frontends.org](https://micro-frontends.org/)

---

← [GraphQL no servidor](../08-arquitetura/12-graphql.md) · [Índice](../README.md) · [Microfrontends com Angular](02-com-angular.md) →
