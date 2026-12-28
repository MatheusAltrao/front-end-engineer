# Aula 5 - Gestão de Bugs e Feedbacks

> Fase 5 · Fundamentos de Teste para Front-end · Prof. João Carvalho · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=682312&c=17780) · [Código](https://github.com/FIAP/fiap-sneakers-store)

## Em uma frase

Bug bem descrito é corrigido mais rápido; monitoramento encontra o que ninguém relatou.

## Ciclo de vida

Identificar → validar → priorizar → corrigir → testar → fechar. Pode voltar: um bug fechado que reaparece é **reaberto**.

## Severidade x prioridade

| | Significa | Quem decide |
|---|---|---|
| Severidade | Tamanho do dano | Time técnico |
| Prioridade | Quando corrigir | Produto com o time |

Logo errado na página inicial: severidade baixa, prioridade alta. Falha grave em função que ninguém usa: o contrário.

## Modelo de registro

```md
Título: Cálculo de frete não mostra opções no carrinho
Ambiente: produção, versão 2.4.1, Chrome no Windows 11
Passos:
1. Adicionar qualquer produto ao carrinho
2. Informar o CEP 01001-000
3. Clicar em Calcular
Esperado: lista com preço e prazo
Atual: a área continua vazia; POST /frete responde 500
Frequência: sempre
Evidência: vídeo e ID do erro
```

Escreva fatos, não suposições. Tire dados pessoais das evidências.

## Ferramentas

| Ferramenta | Bom para |
|---|---|
| Jira | Times de software, fluxo detalhado e relatórios |
| Trello | Quadro simples |
| Notion | Tarefas junto da documentação |

| Coleta | O que mostra |
|---|---|
| **Sentry** | Erros, com versão e linha do código |
| **Microsoft Clarity** | Mapa de calor e gravação de sessão |
| **Feedback Fish** | Opinião enviada pela pessoa |

```ts
import * as Sentry from '@sentry/react'

Sentry.init({
  dsn: import.meta.env.VITE_SENTRY_DSN,
  release: import.meta.env.VITE_VERSAO,
  tracesSampleRate: 0.1,
  sendDefaultPii: false,
})
```

- Envie os *source maps* no build e **não** os publique no site.
- Alerta para erro novo ou aumento repentino, não para cada ocorrência.

> **Atenção:** gravação de sessão pode capturar dados pessoais. Oculte campos, explique na política de privacidade e peça consentimento quando necessário (LGPD).

## Nos vídeos: instalar as ferramentas

- **Sentry:** o assistente configura o projeto. Para conferir, o professor põe um botão que lança um erro e vê a ocorrência chegar em segundos. Remova o botão depois.
- **Feedback Fish:** um componente em volta de um botão. A pessoa escolhe o tipo, escreve e pode enviar a captura da tela. Bom no carrinho e no pagamento.

> **Atenção:** o pacote pede outra versão do React e o vídeo instala com `--force`. Isso ignora um aviso de incompatibilidade. Prefira a instalação por script ou uma versão compatível.

## Desafio do módulo (não vale nota)

A Sneakers Store tem bugs escondidos. Encontre, registre no modelo acima e crie testes automatizados que os revelem.

> **Dica:** escreva primeiro o teste que **falha** por causa do bug. Depois da correção, ele impede a volta.

## Para revisar

1. Dê um exemplo de severidade baixa e prioridade alta.
2. O que não pode faltar em um registro?
3. Que cuidado a gravação de sessão exige?
