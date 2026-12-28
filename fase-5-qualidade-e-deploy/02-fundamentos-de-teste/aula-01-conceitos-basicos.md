# Aula 1 - Conceitos Básicos de Testes de Software Front-end

> Fase 5 · Fundamentos de Teste para Front-end · Prof. João Carvalho · 4 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=682308&c=17780)

## Em uma frase

Teste dá segurança para mudar o código. Qualidade é responsabilidade de todo o time, não só de QA.

## Por que testar

O exemplo da aula é a **Knight Capital** (2012): um robô de compra e venda de ações foi para produção com defeito e causou perda de cerca de US$ 440 milhões. A lição vai além de "faltou teste": também faltaram processo de deploy, monitoramento e forma rápida de desligar.

## Quem faz o quê

| QA | Desenvolvimento |
|---|---|
| Define a estratégia e os riscos | Escreve testes do que desenvolve |
| Explora fora do caminho feliz | Cuida de lint, tipos e análise estática |
| Acompanha métricas e lacunas | Corrige a causa e cria o teste do bug |

## Caso de teste

A norma ISO/IEC/IEEE 29119-3 define documentos completos. Em times pequenos, critério de aceite na tarefa já resolve.

| Campo | Exemplo |
|---|---|
| Título | Login com senha errada |
| Condição | Usuário cadastrado |
| Passos | Abrir login, preencher, enviar |
| Esperado | Mensagem de erro; e-mail continua preenchido |

## Pirâmide de testes

| Nível | Quantidade | Custo |
|---|---|---|
| Unitário | Muitos | Baixo |
| Integração | Alguns | Médio |
| Ponta a ponta (E2E) | Poucos e essenciais | Alto |
| Manual | Exploração | Mais alto |

**Por onde começar**, segundo o professor:

- **Projeto em produção sem testes:** pelos fluxos completos, como login e compra. Um teste protege muita coisa.
- **Projeto novo:** pela base, junto com o código.

> **Complemento:** em front-end, muitos times preferem o "troféu": mais testes de **integração**, pois testam o componente como a pessoa o usa.

## Leitura indicada (não resumida)

- [O caso Knight Capital](https://www.henricodolfing.com/2019/06/project-failure-case-study-knight-capital)

## Para revisar

1. Por que começar pelo E2E em um sistema que já existe?
2. O que um critério de aceite precisa ter?
3. O que além de testes evitaria o caso da Knight Capital?
