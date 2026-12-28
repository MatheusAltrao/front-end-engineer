# Por que testar, e o que testar

## Em uma frase

Teste dá segurança para mudar o código. Qualidade é responsabilidade de todo o time, não só de QA.

## Por que testar

Um caso famoso é a **Knight Capital** (2012): um robô de compra e venda de ações foi para produção com defeito e causou perda de cerca de US$ 440 milhões. A lição vai além de "faltou teste": também faltaram processo de deploy, monitoramento e forma rápida de desligar.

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

**Por onde começar:**

- **Projeto em produção sem testes:** pelos fluxos completos, como login e compra. Um teste protege muita coisa.
- **Projeto novo:** pela base, junto com o código.

> **Vale saber:** Em front-end, muitos times preferem o "troféu": mais testes de **integração**, pois testam o componente como a pessoa o usa.

## Para revisar

1. Por que começar pelo E2E em um sistema que já existe?
2. O que um critério de aceite precisa ter?
3. O que além de testes evitaria o caso da Knight Capital?

## Para aprofundar

- [Princípios da Testing Library](https://testing-library.com/docs/guiding-principles)
- [Escrevendo testes no Vitest](https://vitest.dev/guide/learn/writing-tests.html)
- [O caso Knight Capital](https://www.henricodolfing.com/2019/06/project-failure-case-study-knight-capital)

---

← [Design tokens na prática](../06-design-system/07-design-tokens.md) · [Índice](../README.md) · [Tipos de teste](02-tipos-de-teste.md) →
