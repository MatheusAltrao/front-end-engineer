# Aula 1 - Introdução à CI/CD para Desenvolvimento Front-end

> Fase 5 · Integração Contínua e Entrega Contínua (CI/CD) para Front-end · Prof. Douglas · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=682319&c=17780)

## Em uma frase

Integre pouco e sempre, deixe a máquina verificar e publique do mesmo jeito todas as vezes.

| Sigla | Nome | O que faz |
|---|---|---|
| CI | Integração contínua | Verifica cada mudança: lint, tipos, testes, build |
| CD | Entrega contínua | Deixa pronto para publicar, com aprovação |
| CD | Implantação contínua | Publica sozinho se tudo passar |

CI pode existir sem CD. O contrário é perigoso.

> **Nota:** ter um pipeline não é o mesmo que fazer CI. Ramo aberto por três semanas não é integração contínua, mesmo com testes automáticos.

## O que verificar no front-end

- Formatação, lint e tipos.
- Testes unitários e de integração.
- Build de produção.
- E2E nos fluxos principais.
- Acessibilidade e tamanho do pacote.

## Benefícios reais

- Erro descoberto em minutos, com pouca mudança para investigar.
- Publicar deixa de ser um evento.
- "Funciona na minha máquina" perde sentido: vale o que o CI diz.

## Ponto de partida

O professor começa com deploy **manual**, enviando arquivos pelo site do GitHub, para mostrar o que será automatizado. No dia a dia, use Git no terminal ou no editor.

## Leitura indicada (não resumida)

- [Continuous Integration, de Martin Fowler](https://martinfowler.com/articles/continuousIntegration.html)

## Para revisar

1. Qual a diferença entre entrega e implantação contínua?
2. Por que mudanças pequenas facilitam?
3. O que seu projeto ainda verifica à mão?
