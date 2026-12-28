# Integração e entrega contínuas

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

Vale fazer um deploy **manual** uma vez, para enxergar o que será automatizado. No dia a dia, use Git no terminal ou no editor.

## Para revisar

1. Qual a diferença entre entrega e implantação contínua?
2. Por que mudanças pequenas facilitam?
3. O que seu projeto ainda verifica à mão?

## Para aprofundar

- [Integração contínua](https://docs.github.com/en/actions/get-started/continuous-integration)
- [Métricas DORA](https://dora.dev/guides/dora-metrics/)
- [Continuous Integration, de Martin Fowler](https://martinfowler.com/articles/continuousIntegration.html)

---

← [Segurança, custos e monitoramento](../16-cloud/04-seguranca-e-custos.md) · [Índice](../README.md) · [Primeiros workflows](02-primeiros-workflows.md) →
