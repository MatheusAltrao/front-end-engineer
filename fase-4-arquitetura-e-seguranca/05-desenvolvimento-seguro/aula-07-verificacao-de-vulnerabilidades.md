# Aula 7 - Verificando Vulnerabilidades e Melhorando o Código

> Fase 4 · Desenvolvimento Seguro · Prof. Gabriele · 2 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=648014&c=17474)

## Em uma frase

Combine ferramentas que leem o código, atacam a aplicação e verificam dependências, com revisão humana.

| Tipo | Analisa | Encontra | Exemplo |
|---|---|---|---|
| **SAST** | Código parado | Injeção, uso inseguro | SonarQube, CodeQL, Semgrep |
| **DAST** | Aplicação rodando | Cabeçalho, XSS refletido | ZAP, Burp |
| **SCA** | Dependências | Versão com falha conhecida | Dependabot, Snyk, `npm audit` |
| **Segredos** | Histórico do Git | Chaves expostas | Gitleaks |

Nenhuma entende a **regra de negócio**: "um cliente vê o pedido do outro" quase sempre escapa. Escreva testes para isso.

## No pipeline

```yaml
name: Segurança
on:
  pull_request:
  schedule:
    - cron: '0 6 * * 1'
permissions:
  contents: read
  security-events: write
jobs:
  verificar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v3
        with: { languages: javascript-typescript }
      - uses: github/codeql-action/analyze@v3
      - run: npm ci --ignore-scripts
      - run: npm audit --audit-level=high --omit=dev
```

Teste dinâmico em ambiente **seu**:

```bash
docker run --rm -t -v "$PWD:/zap/wrk/:rw" ghcr.io/zaproxy/zaproxy:stable \
  zap-baseline.py -t https://homologacao.exemplo.com -r relatorio.html
```

> **Correções:**
> - De dentro do container, `localhost`, usado no texto, é o próprio container. Use o endereço de homologação ou `host.docker.internal`.
> - O texto cita Dependabot integrado ao GitLab CI. Ele é do **GitHub**; o GitLab tem recurso próprio, ou o Renovate.

## Lista para revisão de código

- [ ] Entrada validada no servidor
- [ ] Permissão conferida **por registro**
- [ ] Consulta com parâmetros
- [ ] Nenhum HTML do usuário sem tratamento
- [ ] Nenhum segredo no código ou no log
- [ ] Erro genérico para o usuário
- [ ] Dependência nova justificada

## Tratar um achado

1. Confirmar se é real.
2. Avaliar o impacto e a exposição, não só a nota.
3. Corrigir a **causa** e procurar o mesmo erro em outros pontos.
4. Criar um teste que falha sem a correção.

Comece bloqueando só o que é grave. Alerta demais faz a equipe ignorar todos.

## Desafio do módulo (não vale nota)

Analisar uma aplicação com três partes e propor soluções:

| Parte | Riscos para investigar | Caminhos |
|---|---|---|
| Login | Injeção, força bruta, sessão | Parâmetros, limite, MFA, cookie seguro |
| Perfil | Ver dados de outra pessoa | Conferir o dono; devolver só o necessário |
| Comentários | XSS armazenado, spam, CSRF | Escape, CSP, limite, `SameSite` |

## Para revisar

1. Que falha as ferramentas não encontram?
2. Qual a diferença entre SAST e DAST?
3. Por que escrever um teste para cada falha corrigida?
