# Aula 4 - Colaboração entre Designers, PMs e Desenvolvedores

> Fase 1 · Design System · Prof.ª Rebeca Souza · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=596090&c=16369)

## Em uma frase

Design System é produto interno, não entrega do time de design; se só um lado cuida, vira biblioteca abandonada.

## Quem traz o quê

| Papel | Contribuição | Sem ele |
|---|---|---|
| Designer | Linguagem visual, usabilidade | Peças sem coerência |
| Dev | Viabilidade, performance, testes, acessibilidade | Componente bonito e inviável |
| PM | Prioridade e impacto no negócio | Sistema sem tempo no roadmap |

## Sintomas de falta de comunicação

- Figma e código divergentes.
- Regra de uso ambígua, cada um interpreta de um jeito.
- Componente refeito porque ninguém sabia que existia.

O antídoto é envolver **durante**, não avisar depois.

## No Scrum

| Momento | O que entra |
|---|---|
| Backlog | Componentes e tokens como itens visíveis |
| Planning | O que do sistema será entregue |
| Review | Mostrar o componente novo |
| Retro | Como foi a colaboração |

Fora das cerimônias: governança quinzenal ou mensal, revisão técnica de componente e pareamento design + dev.

## Versionamento semântico

| Versão | Quando | Exemplo |
|---|---|---|
| Major `2.0.0` | Quebra quem usa | Renomear uma prop |
| Minor `1.3.0` | Novidade compatível | Nova variante |
| Patch `1.2.1` | Correção | Ajuste de foco |

> **Complemento:** mudança só visual também pode quebrar. Alterar o padding de um botão é compatível em código, mas pode estourar o layout de quem usa. Testes de regressão visual ajudam a decidir a versão.

## O que levar como dev

- Peça para entrar na conversa **antes** do layout final.
- Todo PR de componente com exemplo no Storybook e linha no changelog.
- Decisão registrada com o motivo, para não rediscutir em seis meses.

## Leitura indicada (não resumida)

- [A relação entre Designers, POs e PMs](https://brasil.uxdesign.cc/a-rela%C3%A7%C3%A3o-entre-designers-pos-e-pms-b76f7698c42a) (G. Maciel)
- [Product Designer vs Product Manager](https://uxdesign.cc/product-designer-vs-product-manager-whats-the-difference-anyway-1309c6a01ee9) (V. Grim)
- [Product Manager: role and best practices](https://www.atlassian.com/agile/product-management/product-manager) (Atlassian)
- [Tamanho ideal de times de produto](https://blog.bossabox.com/times-de-produto-e-tecnologia-qual-tamanho-ideal/) (BossaBox)

## Para revisar

1. Renomear uma prop é major, minor ou patch?
2. O que o PM acrescenta ao Design System?
3. Em que momento o dev deve entrar na criação de um componente?
