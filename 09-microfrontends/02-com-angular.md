# Microfrontends com Angular

## Em uma frase

Microfrontend divide a interface em aplicações publicadas por times independentes; resolve um problema de **organização**, não de código.

## Peças

- **Shell (host):** estrutura da página, navegação e login.
- **Remotes:** aplicações carregadas pelo shell, como pagamentos ou perfil.

| Ganho | Custo |
|---|---|
| Times publicam sem esperar os outros | Mais repositórios, builds e deploys |
| Falha pode ficar isolada | Integração e versões para coordenar |
| Atualização gradual de tecnologia | Bibliotecas duplicadas e página mais pesada |

> **Atenção:** Misturar Angular, React e Vue é **possível**, mas o usuário baixa vários frameworks. Use só como ponte em uma migração.

## Quando vale

Vários times, na mesma interface, se atrapalhando para publicar. Com um time só, um **monólito bem dividido** entrega quase todos os ganhos sem o custo. Veja mais em [Arquitetura de microfrontends](01-arquitetura.md).

## Ferramentas

| Ferramenta | Papel |
|---|---|
| Module Federation | Carrega código de outra aplicação em tempo de execução |
| Native Federation | A mesma ideia sobre padrões do navegador; combina com o esbuild do Angular |
| Single SPA | Orquestra frameworks diferentes |
| Nx | Organiza vários projetos em um repositório |

> **Vale saber:** Isolamento de falha não é automático. Se um remote não carregar, o shell precisa tratar o erro e mostrar uma alternativa.

## Para revisar

1. Que problema de equipe justifica essa arquitetura?
2. O que o shell deve fazer se um remote cair?
3. Por que evitar vários frameworks na mesma página?

## Para aprofundar

- [Conceitos de Module Federation](https://module-federation.io/)
- [Carregamento sob demanda](https://angular.dev/guide/routing/loading-strategies)
- [Micro Frontends with Modern Angular](https://www.angulararchitects.io/blog/micro-frontends-with-modern-angular-part-1-standalone-and-esbuild/)
- [Building Micro-Frontends (livro)](https://www.oreilly.com/library/view/building-micro-frontends/9781492082989/)

---

← [Arquitetura de microfrontends](01-arquitetura.md) · [Índice](../README.md) · [Dividir em subapps](03-subapps.md) →
